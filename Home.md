### Oktaax v3 Beta

### support laravel application

```php
<?php

$app = new class extends Oktaax {
 use Laravelable;
}

$app->registerLaravel(new Laravel('path/to/laravel/project'));

$app->listen(80,'127.0.0.1')