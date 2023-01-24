
# Table **concrete_form_text_property**

| column_name                    | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso_code                  | character                   | YES           |                                                                                         |            |           |        |
| property_type                  | character varying           | YES           |                                                                                         |            |           |        |
| modifier                       | integer                     | YES           |                                                                                         |            |           |        |
| pk_concrete_form_text_property | integer                     | NO            | nextval('bhp.concrete_form_text_property_pk_concrete_form_text_property_seq'::regclass) |            |           |        |
| text                           | text                        | YES           |                                                                                         |            |           |        |
| creator                        | integer                     | YES           |                                                                                         |            |           |        |
| fk_concrete_form               | integer                     | NO            |                                                                                         |            |           |        |
| modification_time              | timestamp without time zone | YES           |                                                                                         |            |           |        |
| creation_time                  | timestamp without time zone | YES           |                                                                                         |            |           |        |
| concat_cftp                    | character varying           | YES           |                                                                                         |            |           |        |
| notes                          | text                        | YES           |                                                                                         |            |           |        |
