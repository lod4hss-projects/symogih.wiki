
# Table **information_role**

| column_name                                | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:-------------------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| associated_role_notes                      | text                        | YES           |                                                                   |            |           |        |
| modifier                                   | integer                     | YES           |                                                                   |            |           |        |
| associated_object_identification_certainty | smallint                    | YES           | 1                                                                 |            |           |        |
| fk_information                             | integer                     | YES           |                                                                   |            |           |        |
| object_label_according_to_source           | text                        | YES           |                                                                   |            |           |        |
| value_as_in_source                         | text                        | YES           |                                                                   |            |           |        |
| numeric_value                              | numeric                     | YES           |                                                                   |            |           |        |
| concat_information_role                    | character varying           | YES           |                                                                   |            |           |        |
| notes                                      | text                        | YES           |                                                                   |            |           |        |
| fk_qualify_associated_object               | character varying           | YES           |                                                                   |            |           |        |
| fk_abob_value_type                         | integer                     | YES           |                                                                   |            |           |        |
| creator                                    | integer                     | YES           |                                                                   |            |           |        |
| fk_qualify_role                            | integer                     | YES           |                                                                   |            |           |        |
| fk_type_role                               | integer                     | YES           |                                                                   |            |           |        |
| object_label                               | text                        | YES           |                                                                   |            |           |        |
| fk_associated_role                         | integer                     | YES           |                                                                   |            |           |        |
| is_information_subject                     | boolean                     | YES           |                                                                   |            |           |        |
| fk_associated_object                       | character varying           | YES           |                                                                   |            |           |        |
| fk_abob_measurement_unit                   | integer                     | YES           |                                                                   |            |           |        |
| pk_information_role                        | integer                     | NO            | nextval('bhp.information_role_pk_information_role_seq'::regclass) |            |           |        |
| creation_time                              | timestamp without time zone | YES           |                                                                   |            |           |        |
| modification_time                          | timestamp without time zone | YES           |                                                                   |            |           |        |
| object_name_choice                         | integer                     | YES           |                                                                   |            |           |        |
