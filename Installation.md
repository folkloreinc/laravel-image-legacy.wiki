## Laravel 5

#### Dependencies:

* [Laravel 5.x](https://github.com/laravel/laravel)
* [Imagine 0.6.x](https://github.com/avalanche123/Imagine)

#### Server Requirements:

* [gd](http://php.net/manual/en/book.image.php) or [Imagick](http://php.net/manual/fr/book.imagick.php) or [Gmagick](http://www.php.net/manual/fr/book.gmagick.php)
* [exif](http://php.net/manual/en/book.exif.php) - Required to get image format.

#### Installation:

**1-** Require the package via Composer in your `composer.json`.
```json
{
	"require": {
		"folklore/image": "0.2.*"
	}
}
```

**2-** Run Composer to install or update the new requirement.

```bash
$ composer install
```

or

```bash
$ composer update
```

**3-** Add the service provider to your `app/config/app.php` file
```php
'Folklore\Image\ImageServiceProvider',
```

**4-** Add the facade to your `app/config/app.php` file
```php
'Image' => 'Folklore\Image\Facades\Image',
```

**5-** Publish the configuration file and public files

```bash
$ php artisan vendor:publish --provider="Folklore\Image\ImageServiceProvider"
```

**6-** Review the configuration file

```
app/config/image.php
```

## Laravel 4

#### Dependencies:

* [Laravel 4.x](https://github.com/laravel/laravel)
* [Imagine 0.5.x](https://github.com/avalanche123/Imagine)

#### Server Requirements:

* [gd](http://php.net/manual/en/book.image.php) or [Imagick](http://php.net/manual/fr/book.imagick.php) or [Gmagick](http://www.php.net/manual/fr/book.gmagick.php)
* [exif](http://php.net/manual/en/book.exif.php) - Required to get image format.

#### Installation:

**1-** Require the package via Composer in your `composer.json`.
```json
{
	"require": {
		"folklore/image": "dev-master"
	}
}
```

**2-** Run Composer to install or update the new requirement.

```bash
$ composer install
```

or

```bash
$ composer update
```

**3-** Add the service provider to your `app/config/app.php` file
```php
'Folklore\Image\ImageServiceProvider',
```

**4-** Add the facade to your `app/config/app.php` file
```php
'Image' => 'Folklore\Image\Facades\Image',
```

**5-** Publish the configuration file

```bash
$ php artisan config:publish folklore/laravel-image
```

**6-** Review the configuration file

```
app/config/image.php
```

