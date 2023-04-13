
# Table **named_place_text_property**

| column_name                  | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                        | text                        | YES           |                                                                                     |Notes complémentaires.            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                                                     | Date de création.           |           |        |
| property_type                | character varying           | YES           |                                                                                     |Type du texte.            |           |Voir Compléments.|
| pk_named_place_text_property | integer                     | NO            | nextval('bhp.named_place_text_property_pk_named_place_text_property_seq'::regclass) |Clé primaire.|           |        |
| lang_iso_code                | character                   | YES           |                                                                                     |Code ISO 639-3 du texte.            |           |        |
| text                         | text                        | YES           |                                                                                     | Contenu de la propriété texte.           |           |        |
| concat_nptp                  | character varying           | YES           |                                                                                     |Identifiant de la propriété texte dans la BHP.            |           |        |
| modifier                     | integer                     | YES           |                                                                                     | Identifiant du dernier modificateur (table admin_users).           |           |        |
| fk_named_place               | integer                     | NO            |                                                                                     |           |  	Clé étrangère de la table named_place.           |        |
| modification_time            | timestamp without time zone | YES           |                                                                                     |Date de la dernière modification.            |           |        |
| creator                      | integer                     | YES           |                                                                                     |Identifiant du créateur (table admin_users).            |           |        |
