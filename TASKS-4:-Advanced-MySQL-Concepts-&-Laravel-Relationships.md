## **1. Objective**
The goal of this task was to implement a `categories` table and establish a "one-to-many" relationship between `categories` and `products`.

---

## **2. Steps Completed**

### **2.1 Creating the `categories` Table**
- Created a migration with the command:  
  ```bash
  php artisan make:migration create_categories_table --create=categories
```
- Added the following structure to the up method of the migration:

```php
Schema::create('categories', function (Blueprint $table) {
    $table->id(); // Primary key
    $table->string('name'); // Category name
    $table->timestamps(); // created_at and updated_at columns
});
```
- Executed the migration:

`php artisan migrate`

### **Screenshots:**

**1. Migration file `create_categories_table`.**

English: This screenshot shows the migration file that creates the `categories `table.

Russian: Этот скриншот показывает файл миграции, создающий таблицу `categories`.

***

**2. Database `categories `table (phpMyAdmin).**

English: Screenshot of the `categories` table in the database after migration.

Russian: Скриншот таблицы `categories `в базе данных после миграции.


***

***

## 2.2 Adding Foreign Key to products Table

- Created a migration:

`php artisan make:migration add_category_id_to_products_table --table=products`

- Added a foreign key in the `up` method:

```php
Schema::table('products', function (Blueprint $table) {
    $table->foreignId('category_id')->nullable()->constrained('categories')->onDelete('cascade');
});
```
- Executed the migration:

`php artisan migrate`

### Screenshots:

**3. Migration file add_category_id_to_products_table.**

English: This screenshot shows the migration file that adds the category_id foreign key to the products table.

Russian: Этот скриншот показывает файл миграции, добавляющий внешний ключ category_id в таблицу products.

**4. Database products table with category_id (phpMyAdmin).**

English: Screenshot of the products table with the added category_id column.

Russian: Скриншот таблицы products с добавленным столбцом category_id.


***

***
## 2.3 Defining Relationships in Models
- In the `Product.php` model, added the `category` method:
```php
public function category()
{
    return $this->belongsTo(Category::class);
}
```
- In the `Category.php` model, added the `products` method:
```php
public function products()
{
    return $this->hasMany(Product::class);
}
```

### Screenshots:

**5. Product.php with category method.**

English: This screenshot shows the category method in the Product model, representing the belongsTo relationship.

Russian: Этот скриншот показывает метод category в модели Product, представляющий связь belongsTo.

**Category.php with products method.**

English: This screenshot shows the products method in the Category model, representing the hasMany relationship.

Russian: Этот скриншот показывает метод products в модели Category, представляющий связь hasMany.





***

***
