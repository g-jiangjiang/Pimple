# Pimple 源码深度分析

## 1. offsetGet 方法中闭包的判定逻辑

### 核心判定逻辑

在 `src/Pimple/Container.php` 的 `offsetGet` 方法中，Pimple 采用了一系列条件判断来决定一个闭包是应该作为"服务"执行还是作为"普通变量"直接返回：

```php
public function offsetGet($id)
{
    if (!isset($this->keys[$id])) {
        throw new UnknownIdentifierException($id);
    }

    if (
        isset($this->raw[$id])
        || !\is_object($this->values[$id])
        || isset($this->protected[$this->values[$id]])
        || !\method_exists($this->values[$id], '__invoke')
    ) {
        return $this->values[$id];
    }

    if (isset($this->factories[$this->values[$id]])) {
        return $this->values[$id]($this);
    }

    $raw = $this->values[$id];
    $val = $this->values[$id] = $raw($this);
    $this->raw[$id] = $raw;

    $this->frozen[$id] = true;

    return $val;
}
```

### 关键判定函数

Pimple 使用 `\method_exists($this->values[$id], '__invoke')` 这个 PHP 内置函数来判定一个对象是否可调用（即可作为服务执行）。

### 判定流程详解

1. **首先检查标识符是否存在**：如果 `$id` 未定义，直接抛出 `UnknownIdentifierException` 异常。

2. **直接返回的情况**（满足任一条件）：
   - 该标识符对应的服务已经被解析过（存在于 `$raw` 数组中）
   - 值不是对象
   - 值是对象但被 `protect()` 包装过（存在于 `$protected` 存储中）
   - 值是对象但不具有 `__invoke` 方法（不可调用）

3. **作为服务执行的情况**：
   - 如果是工厂服务（存在于 `$factories` 存储中），每次都执行闭包并返回结果
   - 否则，执行闭包，将结果缓存到 `$values` 中，并标记为已冻结

### protect() 包装后的变化

当一个闭包被 `protect()` 方法包装后：

```php
public function protect($callable)
{
    if (!\is_object($callable) || !\method_exists($callable, '__invoke')) {
        throw new ExpectedInvokableException('Callable is not a Closure or invokable object.');
    }

    $this->protected->attach($callable);

    return $callable;
}
```

核心变化是：闭包被添加到 `$protected` 存储中（使用 `SplObjectStorage`）。当后续通过 `offsetGet` 获取时，`isset($this->protected[$this->values[$id]])` 条件会返回 `true`，导致闭包被直接返回而不是执行。

## 2. ServiceLocator 获取未定义键的调用链路

### 异常抛出位置

当通过 `Pimple\Psr11\ServiceLocator` 获取一个在 `$aliases` 中未定义的键时，异常是在 `ServiceLocator` 内部直接抛出的：

```php
public function get(string $id)
{
    if (!isset($this->aliases[$id])) {
        throw new UnknownIdentifierException($id);
    }

    return $this->container[$this->aliases[$id]];
}
```

### 调用链路分析

1. 客户端代码调用 `$serviceLocator->get('non_existent_id')`
2. `ServiceLocator::get()` 方法检查 `isset($this->aliases['non_existent_id'])`，返回 `false`
3. 直接抛出 `UnknownIdentifierException` 异常
4. **不会**将调用转发给核心 `Container`

### 代码依据

- 异常抛出位置：`Pimple\Psr11\ServiceLocator::get()` 方法第 62 行
- 异常类型：`Pimple\Exception\UnknownIdentifierException`

## 3. extend() 方法中的闭包链条处理

### 核心实现

```php
public function extend($id, $callable)
{
    // 验证逻辑...

    $factory = $this->values[$id];

    $extended = function ($c) use ($callable, $factory) {
        return $callable($factory($c), $c);
    };

    if (isset($this->factories[$factory])) {
        $this->factories->detach($factory);
        $this->factories->attach($extended);
    }

    return $this[$id] = $extended;
}
```

### 闭包链条保护机制

Pimple 在 `extend()` 方法中通过以下方式确保新旧闭包链条不被破坏：

1. **捕获原始工厂闭包**：将当前服务定义（原始闭包）保存到 `$factory` 变量中
2. **创建新的扩展闭包**：通过 PHP 闭包的 `use` 语法，捕获 `$callable`（扩展闭包）和 `$factory`（原始闭包）
3. **维护工厂状态**：如果原始闭包是工厂服务，将新闭包也标记为工厂服务
4. **更新服务定义**：将新创建的闭包设置为服务的新定义

### 引用传递分析

Pimple 在处理 `previous` 闭包时**不涉及引用传递**（&）。它使用的是：

1. **值传递**：`$factory = $this->values[$id];` 是值传递，将闭包对象的引用复制给变量
2. **词法作用域捕获**：通过 `use ($callable, $factory)`，闭包捕获了这些变量的当前值（闭包对象的引用）

这种方式确保了即使在跨文件修改服务定义时，闭包链条也能正确维护，因为每个闭包都持有对前一个闭包的引用。

## 4. 技术要点总结

1. **闭包判定机制**：
   - 使用 `method_exists($object, '__invoke')` 判定对象是否可调用
   - 使用 `SplObjectStorage` 存储被保护的闭包和工厂服务

2. **服务定位器设计**：
   - `ServiceLocator` 作为一个安全层，限制了可访问的服务范围
   - 对未定义的服务在本地直接抛出异常，不转发给核心容器

3. **闭包链条处理**：
   - 利用 PHP 闭包的词法作用域特性实现服务定义的扩展
   - 通过 `use` 语法捕获变量，而非引用传递

4. **性能优化**：
   - 使用 `SplObjectStorage` 提高对象查找性能
   - 对非工厂服务采用单例模式，缓存执行结果

Pimple 的设计充分展示了如何利用 PHP 的闭包特性和对象存储机制，构建一个轻量级但功能强大的依赖注入容器。其核心逻辑简洁明了，却能灵活处理各种服务定义场景。