
# Table **abstract_object_text_property**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| text                             | text                        | YES           |                                                                                          |            |           |        |
| pk_abstract_object_text_property | integer                     | NO            | nextval('bhp.abstract_object_text_property_pk_abstract_object_text_prope_seq'::regclass) |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| fk_abstract_object               | integer                     | NO            |                                                                                          |            |           |        |
| concat_aotp                      | character varying           | YES           |                                                                                          |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
| property_type                    | character varying           | YES           |                                                                                          |            |           |        |
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| lang_iso_code                    | character                   | YES           |                                                                                          |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
