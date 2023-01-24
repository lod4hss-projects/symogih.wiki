
# Table **information_role_text_property**

| column_name                                 | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_information_role_text_property           | integer                     | NO            | nextval('bhp.information_role_text_propert_pk_information_role_text_prop_seq'::regclass) |            |           |        |
| is_label                                    | boolean                     | YES           |                                                                                          |            |           |        |
| modification_time                           | timestamp without time zone | YES           |                                                                                          |            |           |        |
| text                                        | text                        | YES           |                                                                                          |            |           |        |
| notes                                       | text                        | YES           |                                                                                          |            |           |        |
| creator                                     | integer                     | YES           |                                                                                          |            |           |        |
| lang_iso_code                               | character                   | YES           |                                                                                          |            |           |        |
| creation_time                               | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_information_role                         | integer                     | NO            |                                                                                          |            |           |        |
| fk_abob_type_information_role_text_property | integer                     | YES           |                                                                                          |            |           |        |
| modifier                                    | integer                     | YES           |                                                                                          |            |           |        |
| concat_irtp                                 | character varying           | YES           |                                                                                          |            |           |        |
| is_standard_property                        | boolean                     | YES           |                                                                                          |            |           |        |
