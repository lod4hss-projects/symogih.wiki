
# Table **content_role_numeric_property**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_content_role                  | integer                     | NO            |                                                                                          |            |           |        |
| fk_abob_measurement_unit         | integer                     | YES           |                                                                                          |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| numeric_value                    | numeric                     | YES           |                                                                                          |            |           |        |
| lang_iso_code                    | character                   | YES           |                                                                                          |            |           |        |
| value_as_in_document             | text                        | YES           |                                                                                          |            |           |        |
| fk_abob_value_type               | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
| pk_content_role_numeric_property | integer                     | NO            | nextval('bhp.content_role_numeric_property_pk_content_role_numeric_prope_seq'::regclass) |            |           |        |
