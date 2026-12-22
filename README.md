<div align="center">
  <img src=".github/readme/banner.png" alt="Foenix PHP Framework" width="100%">
</div>

# Foenix 1.1.1

> **Postponed** · Development is on hold. The original source remains available for study.

I built Foenix in 2022 to explore how a PHP framework handles a request, from matching a route to rendering a view. It targets PHP 7.4 and draws on Laravel’s design.

## Trace the home page

Start with this declaration in [routes/web.php](routes/web.php).

```php
Route::get('', 'HomeController@index', 'home.index');
```

1. Follow the registration in [the web router](system/Router/Web/Route.php).
2. Open [the dispatcher](system/Router/Routing.php) and look for the step that resolves a controller and method.
3. Compare the route with [HomeController](app/Http/Controllers/HomeController.php). Which part would you change to point the same URL at another method?

## Explore the framework

- [Routes](routes) show how incoming requests map to application code.
- [Framework internals](system) include a query builder, an ORM with soft deletes and a template engine.
- [Application code](app) shows how these pieces fit together.

This is a historical learning project. Its dependencies and runtime reflect the original development environment.
