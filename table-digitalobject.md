
# Table **digital_object**

| column_name                         | data_type                   | is_nullable   | column_default                                                | Remarque   | Mapping   | Note   |
|:------------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------|:-----------|:----------|:-------|
| notes                               | text                        | YES           |                                                               |            |           |        |
| file_name                           | text                        | YES           |                                                               |            |           |        |
| associate_master_notes              | text                        | YES           |                                                               |            |           |        |
| standard_date                       | character varying           | YES           |                                                               |            |           |        |
| modification_time                   | timestamp without time zone | YES           |                                                               |            |           |        |
| fk_associate_master                 | integer                     | YES           |                                                               |            |           |        |
| fk_abob_type_digital_object         | integer                     | YES           |                                                               |            |           |        |
| concat_object_names                 | text                        | YES           |                                                               |            |           |        |
| creation_time                       | timestamp without time zone | YES           |                                                               |            |           |        |
| pk_digital_object                   | integer                     | NO            | nextval('bhp.digital_object_pk_digital_object_seq'::regclass) |            |           |        |
| internal_stored_text                | text                        | YES           |                                                               |            |           |        |
| count_text_property                 | integer                     | YES           | 0                                                             |            |           |        |
| creator                             | integer                     | YES           |                                                               |            |           |        |
| concat_standard_name                | character varying           | YES           |                                                               |            |           |        |
| standard_date_type                  | character varying           | YES           |                                                               |            |           |        |
| standard_text_property              | text                        | YES           |                                                               |            |           |        |
| associate_master_association_reason | text                        | YES           |                                                               |            |           |        |
| concat_diob                         | character varying           | YES           |                                                               |            |           |        |
| modifier                            | integer                     | YES           |                                                               |            |           |        |
| concat_classes                      | text                        | YES           |                                                               |            |           |        |
