
# Table **content_role**

| column_name                                | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:-------------------------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| object_label                               | text                        | YES           |                                                           |            |           |        |
| value_as_in_source                         | text                        | YES           |                                                           |            |           |        |
| fk_qualify_associated_object               | character varying           | YES           |                                                           |            |           |        |
| fk_content                                 | integer                     | NO            |                                                           |            |           |        |
| fk_qualify_role                            | character varying           | YES           |                                                           |            |           |        |
| object_label_according_to_source           | text                        | YES           |                                                           |            |           |        |
| creation_time                              | timestamp without time zone | YES           |                                                           |            |           |        |
| is_content_subject                         | boolean                     | YES           |                                                           |            |           |        |
| numeric_value                              | numeric                     | YES           |                                                           |            |           |        |
| modifier                                   | integer                     | YES           |                                                           |            |           |        |
| fk_associated_object                       | character varying           | YES           |                                                           |            |           |        |
| modification_time                          | timestamp without time zone | YES           |                                                           |            |           |        |
| notes                                      | text                        | YES           |                                                           |            |           |        |
| associated_object_identification_certainty | smallint                    | YES           | 1                                                         |            |           |        |
| concat_coro                                | character varying           | YES           |                                                           |            |           |        |
| creator                                    | integer                     | YES           |                                                           |            |           |        |
| pk_content_role                            | integer                     | NO            | nextval('bhp.content_role_pk_content_role_seq'::regclass) |            |           |        |
| fk_abob_value_type                         | integer                     | YES           |                                                           |            |           |        |
| fk_associated_content_role                 | integer                     | YES           |                                                           |            |           |        |
| associated_content_role_notes              | text                        | YES           |                                                           |            |           |        |
| fk_type_role                               | integer                     | YES           |                                                           |            |           |        |
| fk_abob_measurement_unit                   | integer                     | YES           |                                                           |            |           |        |
