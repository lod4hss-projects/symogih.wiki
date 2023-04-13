
# Table **actor_text_property**

| column_name            | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso_code          | character                   | YES           |                                                                   |            Code ISO 639-3 du texte.||        |
| modification_time      | timestamp without time zone | YES           |                                                                   |            Date de dernière modification du texte.|           |Il serait bien de conserver cette donnée.|
| fk_actor               | integer                     | NO            |                                                                   |            Clé étrangère de la table actor.|           |        |
| property_type          | character varying           | YES           |                                                                   |            Type du texte.|           |Voir Compléments.|
| creator                | integer                     | YES           |                                                                   |            Identifiant du créateur (table admin_users).|           |Il serait bien de conserver cette donnée.|
| pk_actor_text_property | integer                     | NO            | nextval('bhp.actor_text_property_pk_text_property_seq'::regclass) |            Clé primaire.|           |        |
| creation_time          | timestamp without time zone | YES           |                                                                   |            Date de la création du texte.|           |Il serait bien de conserver cette donnée.|
| notes                  | text                        | YES           |                                                                   |            Notes complémentaires.|           |        |
| concat_actp            | character varying           | YES           |                                                                   |            Identifiant de la propriété texte dans la BHP.|           |        |
| text                   | text                        | YES           |                                                                   |            Contenu de la propriété texte.|           |        |
| modifier               | integer                     | YES           |                                                                   |            Identifiant du dernier modificateur (table admin_users).|           |Il serait bien de conserver cette donnée.|

## Questions