
# Table **actor_text_property**

| column_name            | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso_code          | character                   | YES           |                                                                   |            |           |        |
| modification_time      | timestamp without time zone | YES           |                                                                   |            |           |        |
| fk_actor               | integer                     | NO            |                                                                   |            |           |        |
| property_type          | character varying           | YES           |                                                                   |            |           |        |
| creator                | integer                     | YES           |                                                                   |            |           |        |
| pk_actor_text_property | integer                     | NO            | nextval('bhp.actor_text_property_pk_text_property_seq'::regclass) |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                                                   |            |           |        |
| notes                  | text                        | YES           |                                                                   |            |           |        |
| concat_actp            | character varying           | YES           |                                                                   |            |           |        |
| text                   | text                        | YES           |                                                                   |            |           |        |
| modifier               | integer                     | YES           |                                                                   |            |           |        |
