### Methods

| Method | Description |
| ------ | ----------- |
| Image::**url(** `$url`, `$width`, `$height`, `$params` **)**<br/>Image::**url(** `$url`, `$params` **)** | Generate an URL with image parameters.<br><br>**Arguments**<br>`$url` : The url of the original image.<br>`$width` : The width of the image. If `null` priority is on `$height`<br/>`$height` : The height of the image. If `null` priority is on `$width`.<br>If both `$width` and `$height` are `null` the image is not resized.<br/>`$params` : An array of [image parameters](Image-filters). (Optional)<br><br>**Return value**<br>`(string)` An URL containing all the parameters |
| Image::**make(** `$path`, `$params` **)** | Create an Image instance and apply the parameters<br/><br/>**Return value**<br/>`(Imagine\Image\ImageInterface)` An Image instance from the Image library |
| Image::**serve(** `$url`, `$config` **)** | Create an Image instance and apply the parameters |
| Image::**parse(** `$url` **)** | Parse an URL and get the original path of the image and the parameters<br><br>`$url` : The url of an image containing parameters. |