If you want to use your own serializers/deserializers instead of the default ones or handle a new type, you can do so by creating a class that extends `com.github.nmorel.gwtjackson.client.AbstractConfiguration`.
Then register your class in your *.gwt.xml file with the property `gwtjackson.configuration.extension` :
```xml
<extend-configuration-property name="gwtjackson.configuration.extension" value="com.MyConfiguration" />
```

Inside the `configure()` method, you can define serializer and/or deserializer for :
  * primitive types :
```java
primitiveType( boolean.class ).serializer( BooleanJsonSerializer.class ).deserializer( BooleanJsonDeserializer.class );
```
  * types :
```java
type( String.class ).serializer( StringJsonSerializer.class ).deserializer( StringJsonDeserializer.class );
```
  * Map's key type :
```java
key( UUID.class ).serializer( UUIDKeySerializer.class ).deserializer( UUIDKeyDeserializer.class );
```

For an example, you can look at the class `com.github.nmorel.gwtjackson.rebind.DefaultConfiguration` which is used internally to register all the default serializers and deserializers.

Since the serializer/deserializer are supposed to be stateless, the generator first looks at public static method with a corresponding return type. If it can't find one, it will look for a public constructor.

```java
public class StringJsonSerializer extends JsonSerializer<String> {

    private static final StringJsonSerializer INSTANCE = new StringJsonSerializer();

    /**
     * @return an instance of {@link StringJsonSerializer}
     */
    public static StringJsonSerializer getInstance() {
        return INSTANCE;
    }

    private StringJsonSerializer() { }

    @Override
    public void doSerialize( JsonWriter writer, @Nonnull String value, JsonSerializationContext ctx ) throws IOException {
        writer.value( value );
    }
}
```

In the case of the type being a generic like `java.util.List`, the generator looks for a static method or a constructor having the same amount of parameters and with all the parameters extending `com.github.nmorel.gwtjackson.client.JsonSerializer`, `com.github.nmorel.gwtjackson.client.JsonDeserializer`, `com.github.nmorel.gwtjackson.client.ser.map.key.KeySerializer` or `com.github.nmorel.gwtjackson.client.deser.map.key.KeyDeserializer`. You can look at `com.github.nmorel.gwtjackson.client.ser.IterableJsonSerializer` or `com.github.nmorel.gwtjackson.client.deser.map.MapJsonDeserializer` for an example. 
