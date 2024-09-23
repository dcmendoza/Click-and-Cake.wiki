# 📝 Programming Style Guide

## 1. Variable and Function Names
- **Variables**: Use **snake_case** (lowercase with underscores). Example: `total_price`, `user_cart`.
- **Classes**: Use **CamelCase** for class names. Example: `OrderHistory`, `UserProfile`.
- **Functions**: Use **snake_case** with descriptive names. Example: `get_order_total()`, `process_payment()`.
- **Language**: Use **English** for all the code you implement.

## 2. Indentation and Spacing
- Use **tab** for indentation, the tab size should be 4.
- **Blank lines** between function and class definitions.
- Use **spaces around operators**. Example: `total = price + tax`.

## 3. Comments and Documentation
- **Clear comments** in English, explaining **why**, not **how**.
- **Docstrings** for important classes and functions to describe their purpose. Example:
    ```python
    def calculate_total(order):
        """
        Calculates the total for an order by summing all items.
        """
    ```

## 4. Function Length
- Keep functions **small and specific**. A function should do **one thing** only.
- If a function has more than 20-30 lines, consider breaking it down into smaller functions.

## 5. Error Handling
- Use **try/except** blocks for error handling, but catch **specific exceptions**.
- Provide useful error messages and avoid catching all exceptions with `except:`.

## 6. DRY and ETC Principles
- **DRY (Don't Repeat Yourself)**: Avoid code duplication. Centralize common logic in reusable functions.
- **ETC (Easier to Change)**: Write modular code that is easy to modify and doesn't require drastic changes when new features are introduced.
