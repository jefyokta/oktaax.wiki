# Oktaax v3 Beta

### Support laravel application

```php
<?php

$app = new class extends Oktaax {
 use Laravelable;
}

$app->registerLaravel(new Laravel('path/to/laravel/project'));

$app->listen(80,'127.0.0.1')


```


### Http Server

```php

$app = oktaax();

$app->get("/",funtion($req,$res){
return $res->end("Hello World");
})

```