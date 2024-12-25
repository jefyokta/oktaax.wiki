### Oktaax v3 Beta

### support laravel applications

```php
<?php

$app = new class extends Oktaax {
 use Laravelable;
}

$app->registerLaravel( 
                      (new Laravel)->withDomain("mydomain.com")->withDirectory("path/to/my/laravel-project"),
                      (new Laravel)->withDomain("mydomain2.com")->withDirectory("path/to/my/laravel-project2")
);

$app->listen(80,'127.0.0.1')