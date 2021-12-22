## Default language

Currently English and Dutch are supported languages. You can set the default by changing the line below within `app.php`.

```php
'locale' => 'nl' # options: 'nl|en'
```

## Roles and permissions

### Roles
Per default there are 3 roles available: member, admin and super-admin. 

### Gates
Gates are defined within `AuthServiceProvider.php` and add the ability to check a users role. With this you can show or hide functionality based on a users role.

```blade
@can('member')
  A member can see this, but admin cannot
@endcan
```

### Permissions
You can also have a more fine grained control with permissions, permissions are assigned to roles in `RoleAndPermissionSeeder.php`. We can use the `@can` function to check for permissions as well. The `super-admin` is automatically granted all permissions this is opposed to the example above, in which we check for a specific role.

```blade
@can('create users')
  A user with `create users` permission can see this
@endcan
```
