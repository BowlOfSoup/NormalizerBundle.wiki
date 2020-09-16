Normalizing an object/class will transform properties or methods into an array. It supports nested objects/classes, and will check for Normalize annotations in nested classes too.

### Use statement and alias
Add this statement to the top of the class you want to normalize.

    BowlOfSoup\NormalizerBundle\Annotation as Bos;

### Include class property in normalization
Use the following **annotation** to **include** the class property in the normalization functionality. Can also be used on methods.

    /** 
     * @Bos\Normalize
     */
    private $propertyToBeNormalized

### Annotation options
See Normalize annotations for custom options.