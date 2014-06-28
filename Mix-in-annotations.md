Since 0.6.0, you can now use [mix-in annotations](http://wiki.fasterxml.com/JacksonMixInAnnotations).
To do so, you have 2 options : global and mapper specific.

### Global configuration
Define your custom configuration in a class extending `com.github.nmorel.gwtjackson.client.AbstractConfiguration`. You can follow instructions on [this page](https://github.com/nmorel/gwt-jackson/wiki/Custom-serializers-and-deserializers). 
Once settled, just call the method `addMixInAnnotations` to register your mix-in annotations.

```java
public class MixInConfiguration extends AbstractConfiguration {

    @Override
    protected void configure() {
        addMixInAnnotations( EmptyBean.class, MixInForSimple.class );
    }
}
```


### Mapper specific
If you need to define a mix-in annotation for a particular `ObjectMapper`, use the annotation `com.github.nmorel.gwtjackson.client.annotation.JsonMixIns`.

```java
@JsonMixIns({@JsonMixIn(target = Beano.class, mixIn = BeanoMixinSub.class)})
public interface BeanoMapper extends ObjectMapper<Beano> {}
```