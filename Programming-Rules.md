# ⚙️ Programming Rules

## 1. Controllers (Views)
- **Route Association**: Every route must be associated with a specific view in `urls.py`. Example:
    ```python
    path('products/', views.list_products, name='list_products')
    ```
- **Minimal Business Logic**: Views should contain minimal business logic, delegating most of it to models or external functions.
- **Template Usage**: Views that generate HTML content must use templates, never render directly from the view.
- **Form Validation**: Always use **Django Forms** to handle form data, avoiding manual validation.

## 2. Models
- **Descriptive Names**: Model names must be clear and representative (in singular form). Example: `User`, `Cake`, `Order`.
- **Inheritance**: All models must inherit from `models.Model`.
- **Model Methods**: Place logic related to data inside the model. Example:
    ```python
    class Order(models.Model):
        def calculate_total(self):
            return sum(item.price for item in self.items.all())
    ```
- **Fields with Choices**: Use `choices` for fields that represent a status or category. Example:
    ```python
    STATUS_CHOICES = [
        ('P', 'Pending'),
        ('C', 'Completed'),
        ('S', 'Shipped'),
    ]
    ```

## 3. Templates
- **Template Inheritance**: All templates should extend from `base.html` or a common base template.
    ```html
    {% extends "base.html" %}
    ```
- **Semantic HTML**: Use semantic HTML tags like `<section>`, `<header>`, `<footer>` to improve accessibility and SEO.
- **No Complex Logic in Templates**: Do not place complex logic in templates. Calculate data in views and pass it as context.
- **Consistent Styles**: Use consistent CSS classes and avoid redundant styles.

## 4. Routes (URLs)
- **Named Routes**: Every route should have a unique `name` for easy reference in templates and views. Example:
    ```python
    path('order/<int:id>/', views.order_detail, name='order_detail')
    ```
- **Modular Routes**: If the project grows, split routes into modules (separate `urls.py` files for functionalities like users, products, etc.).

## 5. Forms
- **Use of Django Forms**: Always use **Django Forms** for form handling and validation. This improves security and error management.
- **Validation**: All custom validation logic must be implemented inside the form, not in the view.
