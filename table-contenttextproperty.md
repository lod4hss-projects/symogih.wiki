
# Table **content_text_property**

| column_name                        | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-----------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                              | text                        | YES           |                                                                             |            |           |        |
| creation_time                      | timestamp without time zone | YES           |                                                                             |            |           |        |
| modifier                           | integer                     | YES           |                                                                             |            |           |        |
| text                               | text                        | YES           |                                                                             |            |           |        |
| creator                            | integer                     | YES           |                                                                             |            |           |        |
| is_label                           | boolean                     | YES           |                                                                             |            |           |        |
| modification_time                  | timestamp without time zone | YES           |                                                                             |            |           |        |
| fk_abob_type_content_text_property | integer                     | NO            |                                                                             |            |           |        |
| concat_cotp                        | character varying           | YES           |                                                                             |            |           |        |
| pk_content_text_property           | integer                     | NO            | nextval('bhp.content_text_property_pk_content_text_property_seq'::regclass) |            |           |        |
| lang_iso_code                      | character                   | YES           |                                                                             |            |           |        |
| fk_content                         | integer                     | NO            |                                                                             |            |           |        |
