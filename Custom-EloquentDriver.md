Deadbolt comes with a default `ArrayDriver` class that simply sources permissions and roles from the default `deadbolt.php` config file. If you want to store permissions in a database table then you can write your own `EloquentDriver` for Deadbolt.

For this example, we'll implement an `EloquentDriver` class that will source permissions from a `permissions` table and roles from a `roles` table. If you're interested in implementing a fully fledged roles system, take a look at the [Roles]() wiki page which describes a more complete roles implementation.

## Implementing
Our `EloquentDriver` class should implement `DriverInterface` to ensure we cover all the basis. The interface requires that we implement a `permissions(...$roles): array` method and a `roles(): array` method. Both methods must return an array, and the `permissions` method can filter the returned permissions by the names of the specified roles.

```php
<?php

namespace App\Drivers;

use TPG\Deadbolt\Drivers\Contracts\DriverInterface;

class EloquentDriver implements DriverInterface
{
    public function permissions(...$roles): array
    {
    }

    public function roles(): array
    {
    }
}
```