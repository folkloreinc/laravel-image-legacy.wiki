### Methods

| Method | Description |
| ------ | ----------- |
| **url(** `$url`, `$width`, `$height`, `$params` **)**<br/>**url(** `$url`, `$params` **)** | Generate an URL with image parameters.<br><br>**Arguments**<br>`$url` : The url of the original image.<br>`$width` : The width of the image. (Optional)<br/>`$height` : The height of the image. (Optional)<br/>`$params` : An array of [image parameters](Image-filters). (Optional)<br><br>**Return value**<br>`string` : An URL containing all the parameters |
| **make(** `$path`, `$params` **)** | Create an Image instance and apply the parameters<br/><br/>**Return value**<br/>`Imagine\Image\ImageInterface` : An Image instance from the Image library |
| **serve(** `$url`, `$config` **)** | Create an Image instance and apply the parameters |
| **parse(** `$url` **)** | Parse an URL and get the original path of the image and the parameters<br><br>`$url` : The url of an image containing parameters. |