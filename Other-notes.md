Please keep in mind that this plugin **caches the images** locally, so they would be accessed faster.
The location can be found here: `imageManager.ImageManagerPluginConstants.TEMPORARY_FILES_LOCATION`. You may change that depending on your needs.

There will be cached file for each image and dimensions you use. These are automatically deleted when the Image object is deleted, but you can also do that by using `imageManager.utils.ImageFilesManagementUtils`:

```groovy
static void deleteTemporaryFiles(Long imageId)
static void deleteAllTemporaryFiles()
```

***

Please do not forget to add the temporary files directory to your **version control** ignore list (if you are using any).