## 1. How Eloquent Maps Models to Tables
Eloquent ORM (Object-Relational Mapping) is Laravel's built-in library for interacting with databases. It allows developers to work with database tables as if they were PHP objects.

### Model-to-Table Mapping:
By default, Eloquent assumes the name of the database table matches the plural form of the model name. For example:
- **Model:** `Product`
- **Table:** `products`

If the table name does not follow this convention, you can explicitly define it in the model:

`protected $table = 'custom_table_name';`

### Primary Key:
By default, Eloquent assumes the primary key column is named id. You can specify a different column name like this:

`protected $primaryKey = 'custom_id';`

**Mass Assignment Protection:**
To prevent accidental mass assignment vulnerabilities, Eloquent uses $fillable or $guarded properties:

`protected $fillable = ['name', 'price', 'description'];`````

Timestamps:
Eloquent automatically manages created_at and updated_at columns. To disable this behavior:
php
Копировать
Редактировать
public $timestamps = false;
2. How Resourceful Routing Simplifies CRUD Operations