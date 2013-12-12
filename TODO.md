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
