To use your own serializer or deserializer, create a class that extends `AbstractConfiguration` and define your serializer/deserializer inside the `configure()` method. The class must be in the classpath of the GWT compiler so it can be found by the generator (it means you don't have to put it inside the packages of your GWT module).
Then register your class in your *.gwt.xml file with the property `gwtjackson.configuration.extension` :
```xml
<set-property name="gwtjackson.configuration.extension" value="com.MyConfiguration" />
```