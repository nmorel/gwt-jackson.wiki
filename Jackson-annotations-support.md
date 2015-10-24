Here is the list of Jackson annotations currently supported :
* [@JsonAutoDetect](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonAutoDetect.html)
* [@JsonIgnore](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonIgnore.html)
* [@JsonIgnoreProperties](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonIgnoreProperties.html)
* [@JsonIgnoreType](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonIgnoreType.html)
* [@JsonPropertyOrder](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonPropertyOrder.html)
* [@JsonProperty](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonProperty.html)
* [@JsonManagedReference](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonManagedReference.html) and [@JsonBackReference](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonBackReference.html)
* _[@JsonTypeInfo](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonTypeInfo.html), [@JsonSubTypes](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonSubTypes.html) and [@JsonTypeName](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonTypeName.html)_ : JsonTypeInfo.As.EXTERNAL_PROPERTY and JsonTypeInfo.Id.CUSTOM are not supported
* [@JsonCreator](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonCreator.html)
* [@JsonIdentityInfo](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonIdentityInfo.html) and [@JsonIdentityReference](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonIdentityReference.html)
* _[@JsonFormat](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonFormat.html)_ : only supported on date and only shape, pattern and timezone (offset/Z only) properties
* [@JsonValue](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonValue.html)
* [@JsonAnyGetter](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonAnyGetter.html) and [@JsonAnySetter](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonAnySetter.html)
* _[@JsonUnwrapped](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonUnwrapped.html)_ : only supported on serialization
* [@JsonInclude](http://fasterxml.github.io/jackson-annotations/javadoc/2.2.0/com/fasterxml/jackson/annotation/JsonInclude.html)

Some annotations of Jackson databind are also supported. To use them, add the dependency to your classpath since it is not included by default.
* _[JsonDeserialize](http://fasterxml.github.io/jackson-databind/javadoc/2.2.0/com/fasterxml/jackson/databind/annotation/JsonDeserialize.html)_ : as, keyAs and contentAs are supported on properties (not class or constructor parameter)