
# Table **documentary_unit_numeric_property**

| column_name                          | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:-------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_documentary_unit                  | integer                     | NO            |                                                                                          |            |           |        |
| lang_iso_code                        | character                   | YES           |                                                                                          |            |           |        |
| creation_time                        | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_abob_measurement_unit             | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| numeric_value                        | numeric                     | YES           |                                                                                          |            |           |        |
| is_standard_property                 | boolean                     | YES           |                                                                                          |            |           |        |
| modifier                             | integer                     | YES           |                                                                                          |            |           |        |
| pk_documentary_unit_numeric_property | integer                     | NO            | nextval('bhp.documentary_unit_numeric_property_pk_documentary_unit_numeric_p'::regclass) |            |           |        |
| creator                              | integer                     | YES           |                                                                                          |            |           |        |
| value_as_in_documentary_unit         | text                        | YES           |                                                                                          |            |           |        |
| notes                                | text                        | YES           |                                                                                          |            |           |        |
| fk_abob_value_type                   | integer                     | NO            |                                                                                          |            |           |        |
