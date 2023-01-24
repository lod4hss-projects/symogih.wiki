
# Table **digital_object_metadata_numeric_property**

| column_name                                 | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                                       | text                        | YES           |                                                                                          |            |           |        |
| concat_mdnp                                 | character varying           | YES           |                                                                                          |            |           |        |
| complement                                  | text                        | YES           |                                                                                          |            |           |        |
| creator                                     | integer                     | YES           |                                                                                          |            |           |        |
| fk_abob_property_type                       | integer                     | YES           |                                                                                          |            |           |        |
| fk_object_property                          | character varying           | YES           |                                                                                          |            |           |        |
| pk_digital_object_metadata_numeric_property | integer                     | NO            | nextval('bhp.digital_object_metadata_numer_pk_digital_object_metadata_nu_seq'::regclass) |            |           |        |
| numeric_value                               | numeric                     | YES           |                                                                                          |            |           |        |
| fk_abob_measurement_unit                    | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                           | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modifier                                    | integer                     | YES           |                                                                                          |            |           |        |
| description                                 | text                        | YES           |                                                                                          |            |           |        |
| creation_time                               | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_digital_object                           | integer                     | NO            |                                                                                          |            |           |        |
