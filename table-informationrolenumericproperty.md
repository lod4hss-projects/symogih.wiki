
# Table **information_role_numeric_property**

| column_name                          | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:-------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                                | text                        | YES           |                                                                                          |            |           |        |
| fk_abob_measurement_unit             | integer                     | YES           |                                                                                          |            |           |        |
| is_standard_property                 | boolean                     | YES           |                                                                                          |            |           |        |
| fk_abob_value_type                   | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                        | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modification_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_information_role_numeric_property | integer                     | NO            | nextval('bhp.information_role_numeric_prop_pk_information_role_numeric_p_seq'::regclass) |            |           |        |
| value_as_in_source                   | text                        | YES           |                                                                                          |            |           |        |
| creator                              | integer                     | YES           |                                                                                          |            |           |        |
| fk_information_role                  | integer                     | NO            |                                                                                          |            |           |        |
| modifier                             | integer                     | YES           |                                                                                          |            |           |        |
| numeric_value                        | numeric                     | YES           |                                                                                          |            |           |        |
