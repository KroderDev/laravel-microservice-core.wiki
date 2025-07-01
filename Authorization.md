# Authorization

The package integrates with Laravel's Gate, enabling Blade directives to check roles and permissions.

```blade
@can('posts.create')
    <!-- user can create posts -->
@endcan

@cannot('permission:posts.delete')
    <!-- no delete rights -->
@endcannot

@canany(['role:admin', 'permission:posts.update'])
    <!-- admin or user with update permission -->
@endcanany
```

Use `hasRole` and `hasPermissionTo` methods on the authenticated user for programmatic checks:

```php
if (auth()->user()->hasRole('admin')) {
    // ...
}
```

## JWT Tokens and the Gateway Guard

Authentication is handled via JWT tokens validated by the [[JWT Authentication middleware|Middleware#JWT-Authentication]] or by the session-based [[Gateway Guard|Frontend-Support]].

Refer to the linked pages for configuration details.