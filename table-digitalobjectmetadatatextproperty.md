
# Table **digital_object_metadata_text_property**

| column_name                              | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:-----------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                                    | text                        | YES           |                                                                                          |            |           |        |
| creation_time                            | timestamp without time zone | YES           |                                                                                          |            |           |        |
| property                                 | text                        | YES           |                                                                                          |            |           |        |
| description                              | text                        | YES           |                                                                                          |            |           |        |
| fk_digital_object                        | integer                     | NO            |                                                                                          |            |           |        |
| modifier                                 | integer                     | YES           |                                                                                          |            |           |        |
| pk_digital_object_metadata_text_property | integer                     | NO            | nextval('bhp.digital_object_metadata_text__pk_digital_object_metadata_te_seq'::regclass) |            |           |        |
| concat_mdtp                              | character varying           | YES           |                                                                                          |            |           |        |
| lang_iso_code                            | character                   | YES           |                                                                                          |            |           |        |
| modification_time                        | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_abob_property_type                    | integer                     | YES           |                                                                                          |            |           |        |
| fk_object_property                       | character varying           | YES           |                                                                                          |            |           |        |
| complement                               | text                        | YES           |                                                                                          |            |           |        |
| creator                                  | integer                     | YES           |                                                                                          |            |           |        |
