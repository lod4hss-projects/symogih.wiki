
# Table **named_place_text_property**

| column_name                  | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                        | text                        | YES           |                                                                                     |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                                                     |            |           |        |
| property_type                | character varying           | YES           |                                                                                     |            |           |        |
| pk_named_place_text_property | integer                     | NO            | nextval('bhp.named_place_text_property_pk_named_place_text_property_seq'::regclass) |            |           |        |
| lang_iso_code                | character                   | YES           |                                                                                     |            |           |        |
| text                         | text                        | YES           |                                                                                     |            |           |        |
| concat_nptp                  | character varying           | YES           |                                                                                     |            |           |        |
| modifier                     | integer                     | YES           |                                                                                     |            |           |        |
| fk_named_place               | integer                     | NO            |                                                                                     |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                                                     |            |           |        |
| creator                      | integer                     | YES           |                                                                                     |            |           |        |
