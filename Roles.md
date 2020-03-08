Deadbolt does not support roles in the traditional sense. It does provide a simple permission groups system that just groups permissions together, which is kinda like roles, but not really. If you want to use roles with Deadbolt, then you'll need to do implement it yourself. However, doing so with Deadbolt is actually far simpler than you might think. There are two main Deadbolt features that make this real easy to do: you can manipulate and test the permissions on a group of users at the same time, and Deadbolt doesn't care what model has permissions, as long as there is a `permissions` array available.

> For this to work, you need to be using at least Deadbolt v0.3.

Here's a simple example of how this could be possible:

## The `Role` model
Create a `Role` model along with a migration table:

```
php ./artisan make:model Role -m
```

Update the `create_roles_table` migration so that it includes a `permissions` column. You'll assign permissions to the roles in your application instead of directly to your users.

```php
Schema::create('roles', function (Blueprint $table) {
    $table->bigIncrements('id');
    $table->string('name');
    $table->string('description')->nullable();
    $table->string('permissions')->nullable();
    $table->timestamps();
});
```

You won't need a `permissions` column on your users table as we'll be assigning permissions to the roles we create. Users will then have roles instead of permissions.

you'll also need to create a pivot table:

```php
Schema::create('role_user', function (Blueprint $table) {
    $table->unsignedBigInteger('role_id');
    $table->unsignedBigInteger('user_id');

    $table->foreign('role_id')->references('id')->on('roles');
    $table->foreign('user_id')->references('id')->on('users');
});
```

Now update your `Role` model and add the `users` relationship method:

```php
class Role
{
    public function users()
    {
        return $this->belongsToMany(User::class);
    }
}
```

Do the same on the `User` model, adding the `roles` relationship method:

```php
class User
{
    public function roles()
    {
        return $this->belongsToMany(Role::class);
    }
}
```

Now when you need to add permissions to a role, Deadbolt can be used in the same way. Instead of passing in an instance of your `User` model, you'll passing in a `Role` instance. For example, lets create a `Writer` role:

```php
$role = Role::create([
    'name' => 'writer',
    'description' => 'Writer',
]);

Deadbolt::user($role)->give('articles.create', 'articles.create', 'articles.delete')->save();
```

Now you have a role named `writer` that has three permissions. You can easily assign this role to your users:

```php
$user->roles()->attach($role->id);
```

In your policy class you can test if a user has a permission through the attached roles by using the `users` method to pass in all the roles attached to the user by using the `roles` relationship attribute. You can then use the `anyHave` method to check if any of the attached roles have the required permission. So, as an example, the `create` method on the `ArticlePolicy` could be:

```php
public function create(User $user)
{
    return Deadbolt::users($user->roles)->anyHave('articles.create');
}
```

Note how we're now checking permissions on the collection of roles attached to the user and not the user itself. Deadbolt itself does not manage your roles, only the permissions on the roles. You would need to give or revoke permissions on the roles, and attach roles too uses as you need.
