# Pimple 源码深度分析

## 一、offsetGet 方法中闭包的判定逻辑

### 核心判定逻辑

在 `src/Pimple/Container.php` 的 `offsetGet` 方法中，Pimple 通过以下逻辑判定闭包是作为"服务"执行还是作为"普通变量"直接返回：

```php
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
```

### 判定方法

1. **使用的 PHP 内置函数**：`method_exists`
   - 用于检查闭包是否具有 `__invoke` 方法，以确定它是否可调用

2. **判定流程**：
   - 首先检查是否满足以下条件之一：
     - 已存在缓存的原始闭包 (`$this->raw[$id]`)
     - 值不是对象 (`!is_object($this->values[$id])`)
     - 闭包被标记为受保护 (`isset($this->protected[$this->values[$id]])`)
     - 闭包不可调用 (`!method_exists($this->values[$id], '__invoke')`)
   - 如果满足上述任一条件，直接返回闭包本身作为普通变量
   - 否则，检查闭包是否被标记为工厂 (`isset($this->factories[$this->values[$id]])`)
   - 如果是工厂，执行闭包并返回结果（每次调用都执行）
   - 如果不是工厂，执行闭包，缓存结果，并将服务标记为冻结

### protect() 包装后的变化

当闭包被 `protect()` 方法包装后：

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

1. **变化**：闭包被添加到 `$this->protected` 集合中
2. **影响**：在 `offsetGet` 方法中，由于 `isset($this->protected[$this->values[$id]])` 条件为真，闭包会被当作普通变量直接返回，而不是作为服务执行

## 二、ServiceLocator 获取未定义键的异常处理

### 调用链路分析

当通过 `Pimple\Psr11\ServiceLocator` 获取一个在 `$aliases` 中未定义的键时：

```php
public function get(string $id)
{
    if (!isset($this->aliases[$id])) {
        throw new UnknownIdentifierException($id);
    }

    return $this->container[$this->aliases[$id]];
}
```

### 异常抛出位置

- **异常抛出点**：`ServiceLocator` 内部直接抛出
- **具体位置**：`src/Pimple/Psr11/ServiceLocator.php` 第 62 行
- **异常类型**：`Pimple\Exception\UnknownIdentifierException`

### 结论

当请求的键不在 `$aliases` 中时，`ServiceLocator` 会立即抛出异常，而不是将请求转发给核心 `Container`。只有当键在 `$aliases` 中存在时，才会通过 `$this->container[$this->aliases[$id]]` 从核心容器获取服务。

## 三、extend() 方法的闭包链条处理

### 核心实现

在 `src/Pimple/Container.php` 的 `extend` 方法中：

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

1. **保存原始工厂**：`$factory = $this->values[$id]` 保存原始闭包
2. **创建新闭包**：通过 `use` 关键字捕获 `$callable` 和 `$factory`，创建新的闭包
3. **执行顺序**：新闭包执行时，先调用原始工厂 `$factory($c)`，再将结果传递给扩展闭包 `$callable($result, $c)`
4. **工厂标记转移**：如果原始闭包是工厂，将工厂标记从原始闭包转移到新闭包

### 引用传递分析

- **是否使用引用传递**：否
- **实现方式**：通过闭包的 `use` 机制捕获变量，而非引用传递
- **优点**：确保闭包链条的完整性，避免变量作用域问题

## 四、总结

Pimple 通过以下机制实现其核心功能：

1. **服务与变量的区分**：使用 `method_exists` 检查闭包是否可调用，并通过 `$protected` 集合标记需要保护的闭包
2. **异常处理**：`ServiceLocator` 对未定义键的请求直接抛出异常，不转发给核心容器
3. **服务扩展**：通过闭包的 `use` 机制保存原始工厂，确保扩展过程中闭包链条的完整性

这些设计使得 Pimple 成为一个轻量级但功能强大的依赖注入容器，能够灵活处理各种服务定义和扩展场景。