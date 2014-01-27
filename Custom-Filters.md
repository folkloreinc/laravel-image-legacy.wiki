You can create custom filters to group multiple manipulations in a single filter. Filters can be defined in the `app/start/global.php` file to ensure they are defined before any route is being executed.

```php
Image::filter('thumbnail',function($image)
{
	$thumbnail = $image->thumbnail(new Imagine\Image\Box(100,100));
	$thumbnail->effects()->grayscale();
	return $thumbnail;
});
```

This filter can be used by passing his name in the URL

    /uploads/photo-image(thumbnail).jpg

Or by using the method to generate an URL

```php
Image::url('/uploads/photo.jpg',array('thumbnail'));
```
