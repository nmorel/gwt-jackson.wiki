En général, voir si on parse bien les annotations présentes sur les paramètres des @JsonCreator, comme @JsonIdentityInfo. 

### JsonFilter
Comme la valeur de cette annotation est juste un id de type String, on peut ajouter une interface spécifique avec une méthode serialize donnant le JsonWriter, le JsonSerializationContext, le bean, le nom de la propriété et le BeanPropertySerializer.

On pourra permettre d'associer des filtres via la configuration globale.

### JacksonInject
Il suffirait d'ajouter un nouveau deserializer qui irait chercher dans une Map<String, Object> contenu dans le contexte la valeur à injecter puis caster vers le bon type.
Pareil que pour les filtres, on pourrait en déclarer dans la configuration.

### JsonAnyGetter/JsonAnySetter/JsonCreator (delegation)
Annotations plus ou moins liées, il faut être capable de serializer/deserializer une Map<String, Object>.

### JsonFormat
Trouver un moyen de fournir les attributs aux différents serializers. 
Pas de support pour la locale, pas de moyen simple de la changer.
Pour la timezone, on a les infos dans TimeZoneConstants mais c'est galère à récupérer. Il faudrait charger les constantes à la compilation et au lieu de fournir le string contenant 'Europe/Paris', on donnerait la constante TimezoneConstants dont le champ id vaut 'Europe/Paris'.

**Attention, il est possible d'ajouter l'annotation sur un type. Ce qui par exemple que toutes les dates du bean doivent utiliser le pattern défini sur letype (sauf si l'annotation est présent aussi sur la propriété)**

### JsonGetter/JsonSetter
Pas urgent. On peut utiliser JsonProperty à la place.

### JsonIgnore
Oublier de le gérer sur les constructeurs. Et voir aussi si on gère les cas tordus comme un JsonIgnore sur un getter et un JsonProperty sur le setter.

### JsonInclude
Trouver un moyen de dire au serializer fils de ne pas créer de nouvel objet mais d'écrire les propriétés directement.

### JsonUnwrapped
Doit être faisable. En théorie, on pourrait récupérer le BeanJsonMapperInfo correspondant au type à unwrapper et utiliser la map de properties. 

### JsonValue
Il faudra probablement créer une sorte de délégation avec un serializer qui prend le bean en entrée et utilise un unique serializer pour serializer le résultat du getter annoté avec JsonValue.

### JsonView
Il va falloir trouver un exemple car c'est un peu flou avec juste la javadoc.
