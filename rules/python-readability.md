# Python 代码可读性与逻辑分段

编写或修改 Python 函数与方法时，遵循 PEP 8 与 Clean Code 的垂直区隔习惯，提升代码可读性：

1. **按逻辑意图分段**：在函数内部不同的逻辑步骤之间（例如参数校验、数据准备、核心处理、返回结果）用 **1 个空行** 隔开，避免一整块密不透风的代码墙。
2. **保持克制**：同一逻辑步骤内紧密相关的语句紧挨着写，不要每两行就随意插空行；函数内部严禁出现连续 2 个及以上空行。
3. **过长则拆函数**：若单个函数内自然分出超过 4~5 个逻辑段落，或明显承担多个职责，优先拆分为命名清晰的辅助函数，不靠空行硬撑。
4. **交由格式化工具的部分**：顶层函数/类之间的 2 个空行、import 分组等机械格式交给 `ruff format` 处理，不在本规则中重复约束。

示例：

```python
def calculate_discount_price(price: int, coupon_code: str | None) -> int:
    if price <= 0:
        raise ValueError("price 必须大于 0")

    discount_rate = _lookup_discount_rate(coupon_code) if coupon_code else 1.0
    final_price = round(price * discount_rate)

    return max(final_price, 1)
```
