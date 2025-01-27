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




***
