Normalizing an object/class will transform properties or methods into an array. It supports nested objects/classes, and will check for Normalize annotations in nested classes too.

### Calling the normalizer
The normalizer needs to be injected, but can also be auto-wired.

    <argument type="service" id="bos.normalizer" />
        
Calling the normalizer with a group is optional, but certainly recommended. The result will be an *array*.

    $result = $this->normalizer->normalize($someEntity, 'somegroup');
    $result = $this->normalizer->normalize(array($someEntity, $anotherEntity), 'somegroup');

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
See [Normalize annotations](https://github.com/BowlOfSoup/NormalizerBundle/wiki/Normalize-annotations) for custom options.