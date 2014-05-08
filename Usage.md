Image manager uses a domain object named `imageManager.Image`, so in order use it, just add it to you domain class like this:

```groovy
import imageManager.Image

class MyClass {
    ....
    Image avatar
    ....
}
```

It's as simple as that.

***

To **create** an Image, you can use `imageManager.ImageCreationService`, like this:

```groovy
....
def imageCreationService
....
    myClass.avatar = imageCreationService.createImage(commonsMultipartFile ).save()
    myClass.save()
....
```
You may choose from one of this 3 methods, depending on your needs:
```groovy
Image createImage(BufferedImage bufferedImage, String imageExtension)
Image createImage(byte[] data, String imageFormat)
Image createImage(CommonsMultipartFile file)
```

***

To **display** an Image, you can use `imageManager.rendering.ImageRenderingTagLib`, like this:

```gsp
<image:display imageId="$imageId" class="some-class"/>
<image:display imageId="$imageId" class="some-class" width="600"/>
<image:display imageId="$imageId" class="some-class" height="400"/>
<image:display imageId="$imageId" class="some-class" width="600" height="400"/>
<image:display imageId="$imageId" class="some-class" width="600" height="400" backgroundColor="0xFF0000"/>
<image:display imageId="$imageId" class="some-class" scale="0.75"/>
```

***

For more **advanced users**, we offer `imageManager.ImageRetrievalService` with ALL these methods you can use:
```groovy
String getFullSizeImagePath(Image image)
BufferedImage getFullSizeImage(Image image)

String getScaledImagePath(Image image, int width, int height)
BufferedImage getScaledImage(Image image, int width, int height)

String getScaledImagePath(Image image, int width, int height, Color backgroundColor)
BufferedImage getScaledImage(Image image, int width, int height, Color backgroundColor)

String getScaledImagePath(Image image, float scale)
BufferedImage getScaledImage(Image image, float scale)

String getFixedWidthImagePath(Image image, int newWidth)
BufferedImage getFixedWidthImage(Image image, int newWidth)

String getFixedHeightImagePath(Image image, int newHeight)
BufferedImage getFixedHeightImage(Image image, int newHeight)
```