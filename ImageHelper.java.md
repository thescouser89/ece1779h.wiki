Since we do a lot of processing with images, Kevin proposed we integrate things better. The ImageHelper class will be used to transform images from the original image, do the image transformations, upload it to S3, and save the S3 keys to the database. Phew!

## Usage
```java
ImageHelper help = new ImageHelper(3, "SanFrancisco.jpg");
help.uploadImagesToS3AndSaveToDatabase();
```

```java
// To retrieve a particular image based on its key
InputStream s = ImageHelper.getImage("TheBlackKeys");
```
Note: You will have to set your AWS credentials in `ImageUploader.java`.

## TODO

- [x] Get the original, and transformed images from S3
- [x] Add a query helper method to retrieve all database entries in Images for a particular user
- [x] Add a deleteAll helper method to delete all the contents in the tables, and S3