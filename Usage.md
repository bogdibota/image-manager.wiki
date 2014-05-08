Image manager uses a domain object named `imageManager.Image`, so to use it, just add it to you domain class like this:

```groovy
import imageManager.Image

class MyClass {
    ....
    Image avatar
    ....
}
```

It's as simple as that.

To create an Image, you can use `imageManager.ImageCreationService`, like this:

```groovy
....
def imageCreationService
....
myClass.avatar = imageCreationService.createImage(commonMultipartFile).save()
....
```
You may choose from one of this 3 methods, depending on your needs:
```groovy
Image createImage(BufferedImage bufferedImage, String imageExtension)
Image createImage(byte[] data, String imageFormat)
Image createImage(CommonsMultipartFile file)
```