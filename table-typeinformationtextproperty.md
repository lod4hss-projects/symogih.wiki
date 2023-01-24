
# Table **type_information_text_property**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_type_information               | integer                     | NO            |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| concat_titp                       | character varying           | YES           |                                                                                          |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| property_type                     | character varying           | YES           |                                                                                          |            |           |        |
| lang_iso_code                     | character                   | YES           |                                                                                          |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| pk_type_information_text_property | integer                     | NO            | nextval('bhp.type_information_text_propert_pk_type_information_text_prop_seq'::regclass) |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
| text                              | text                        | YES           |                                                                                          |            |           |        |
