
# Table **documentary_unit_text_property**

| column_name                                 | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_documentary_unit_text_property           | integer                     | NO            | nextval('bhp.documentary_unit_text_property_pk_documentary_unit_text_propert'::regclass) |            |           |        |
| creation_time                               | timestamp without time zone | YES           |                                                                                          |            |           |        |
| text                                        | text                        | YES           |                                                                                          |            |           |        |
| fk_abob_type_documentary_unit_text_property | integer                     | YES           |                                                                                          |            |           |        |
| lang_iso_code                               | character                   | YES           |                                                                                          |            |           |        |
| concat_dutp                                 | character varying           | YES           |                                                                                          |            |           |        |
| notes                                       | text                        | YES           |                                                                                          |            |           |        |
| modification_time                           | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modifier                                    | integer                     | YES           |                                                                                          |            |           |        |
| fk_documentary_unit                         | integer                     | NO            |                                                                                          |            |           |        |
| is_standard_property                        | boolean                     | YES           |                                                                                          |            |           |        |
| creator                                     | integer                     | YES           |                                                                                          |            |           |        |
