To use your own serializer or deserializer, create a class that extends `com.github.nmorel.gwtjackson.client.AbstractConfiguration` and define your serializer/deserializer inside the `configure()` method.
Then register your class in your *.gwt.xml file with the property `gwtjackson.configuration.extension` :
```xml
<extend-configuration-property name="gwtjackson.configuration.extension" value="com.MyConfiguration" />
```

For an example, you can look at the class `com.github.nmorel.gwtjackson.rebind.DefaultConfiguration` which it's used internally to register all the default serializers and deserializers.