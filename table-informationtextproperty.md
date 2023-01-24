
# Table **information_text_property**

| column_name                            | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:---------------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_information_text_property           | integer                     | NO            | nextval('bhp.information_text_property_pk_information_text_property_seq'::regclass) |            |           |        |
| fk_information                         | integer                     | NO            |                                                                                     |            |           |        |
| is_standard_property                   | boolean                     | YES           |                                                                                     |            |           |        |
| creator                                | integer                     | YES           |                                                                                     |            |           |        |
| is_label                               | boolean                     | YES           |                                                                                     |            |           |        |
| modifier                               | integer                     | YES           |                                                                                     |            |           |        |
| text                                   | text                        | YES           |                                                                                     |            |           |        |
| creation_time                          | timestamp without time zone | YES           |                                                                                     |            |           |        |
| notes                                  | text                        | YES           |                                                                                     |            |           |        |
| fk_abob_type_information_text_property | integer                     | NO            |                                                                                     |            |           |        |
| modification_time                      | timestamp without time zone | YES           |                                                                                     |            |           |        |
| concat_intp                            | character varying           | YES           |                                                                                     |            |           |        |
| lang_iso_code                          | character                   | YES           |                                                                                     |            |           |        |
