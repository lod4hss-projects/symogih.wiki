
# Table **information_numeric_property**

| column_name                     | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                           | text                        | YES           |                                                                                          |            |           |        |
| modification_time               | timestamp without time zone | YES           |                                                                                          |            |           |        |
| is_standard_property            | boolean                     | YES           |                                                                                          |            |           |        |
| creation_time                   | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_information_numeric_property | integer                     | NO            | nextval('bhp.information_numeric_property_pk_information_numeric_propert_seq'::regclass) |            |           |        |
| modifier                        | integer                     | YES           |                                                                                          |            |           |        |
| creator                         | integer                     | YES           |                                                                                          |            |           |        |
| numeric_value                   | numeric                     | YES           |                                                                                          |            |           |        |
| fk_abob_value_type              | integer                     | YES           |                                                                                          |            |           |        |
| fk_information                  | integer                     | NO            |                                                                                          |            |           |        |
| value_as_in_source              | text                        | YES           |                                                                                          |            |           |        |
| fk_abob_measurement_unit        | integer                     | YES           |                                                                                          |            |           |        |
