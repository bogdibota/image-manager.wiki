Image manager uses a domain object named `com.dvk.imageManager.Image`, so in order use it, just add it to you domain class like this:

```groovy
import com.dvk.imageManager.Image

class MyClass {
    ....
    Image avatar
    ....
}
```

It's as simple as that.

***

To **create** an Image, you can use `com.dvk.imageManager.ImageCreationService`, like this:

```groovy
....
def imageCreationService
....
    myClass.avatar = imageCreationService.createImage(commonsMultipartFile).save()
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

To **display** an Image, you can use `com.dvk.imageManager.rendering.ImageRenderingTagLib`, like this:

```gsp
<dvkImage:display imageId="${imageId}" class="some-class"/>
<dvkImage:display imageId="${imageId}" class="some-class" width="600"/>
<dvkImage:display imageId="${imageId}" class="some-class" height="400"/>
<dvkImage:display imageId="${imageId}" class="some-class" width="600" height="400"/>
<dvkImage:display imageId="${imageId}" class="some-class" width="600" height="400" backgroundColor="0xFF0000"/>
<dvkImage:display imageId="${imageId}" class="some-class" scale="0.75"/>
```

OR

```html
<img src="${dvkImage.getImageTempFile(imageId: imageId)}"/>
<img src="${dvkImage.getImageTempFile(imageId: imageId, width: 600}"/>
<img src="${dvkImage.getImageTempFile(imageId: imageId, height: 400)}"/>
<img src="${dvkImage.getImageTempFile(imageId: imageId, width: 600, height: 400)}"/>
<img src="${dvkImage.getImageTempFile(imageId: imageId, width: 600, height: 400, backgroundColor: '0xFF0000')}"/>
<img src="${dvkImage.getImageTempFile(imageId: imageId, scale: 0.75)}"/>
```
***

For more **advanced users**, we offer `com.dvk.imageManager.ImageRetrievalService` with ALL these methods you can use:
```groovy
String getFullSizeImageFileName(Image image)
BufferedImage getFullSizeImage(Image image)

String getScaledImageFileName(Image image, int width, int height)
BufferedImage getScaledImage(Image image, int width, int height)

String getScaledImageFileName(Image image, int width, int height, Color backgroundColor)
BufferedImage getScaledImage(Image image, int width, int height, Color backgroundColor)

String getScaledImagePath(Image image, float scale)
BufferedImage getScaledImage(Image image, float scale)

String getFixedWidthImageFileName(Image image, int newWidth)
BufferedImage getFixedWidthImage(Image image, int newWidth)

String getFixedHeightImageFileName(Image image, int newHeight)
BufferedImage getFixedHeightImage(Image image, int newHeight)
```