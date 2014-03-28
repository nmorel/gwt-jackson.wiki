## Default support
Supported types are :
* Primitive type (e.g. int)
* Boxed primitive type (e.g. Integer)
* Other value types: Enums, BigInteger, BigDecimal, java.util.Date, java.sql.Date, java.sql.Time, java.sql.Timestamp, java.lang.String, java.util.UUID
* Arrays and 2D Arrays
* Iterable and Collection supported by GWT (e.g. List, LinkedHashSet...)
* Map : key's support is currently limited to value types (e.g. Integer or String)
* Any POJO containing mix of supported types

Inheritance and Generics are also supported.

## Extensions
### Guava
* Optional
* FluentIterable serialization
* Immutable collections and map
* BiMap
* Multiset
* Multimap

