### Methods

| Method | Return value | Description |
| ------ | ------------ | ----------- |
| `url( $url, $width, $height, $params )`<br/>`url( $url, $params )` | `string` | Generate an URL with image parameters.<br><br>`$url` : The url of the original image.<br>`$width` : The width of the image. (Optional)<br/>`$height` : The height of the image. (Optional)<br/>`$params` : An array of [image parameters](Image-filters). (Optional) |
| `make( $path, $params )` | `Imagine\Image\ImageInterface` | Create an Image instance and apply the parameters |
| `serve( $path, $config )` | `Imagine\Image\ImageInterface` | Create an Image instance and apply the parameters |
| `parse( $path )` | `array(`<br/>`'path' => 'The path to the original image',`<br/>`'params' => 'Image parameters'`<br/>`)` | Parse an URL and get the original path of the image and the parameters |