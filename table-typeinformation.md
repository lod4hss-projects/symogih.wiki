
# Table **type_information**

| column_name                      | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| concat_standard_name             | character varying           | YES           |                                                                   |            |           |        |
| count_text_property              | text                        | YES           |                                                                   |            |           |        |
| concat_tyin                      | character varying           | YES           |                                                                   |            |           |        |
| begin_year                       | character varying           | YES           |                                                                   |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                   |            |           |        |
| fk_abob_type_knowledge_unit_type | integer                     | YES           |                                                                   |            |           |        |
| pk_type_information              | integer                     | NO            | nextval('bhp.type_information_pk_type_information_seq'::regclass) |            |           |        |
| notes                            | text                        | YES           |                                                                   |            |           |        |
| creator                          | integer                     | YES           |                                                                   |            |           |        |
| is_validated                     | boolean                     | YES           |                                                                   |            |           |        |
| is_usable_for_everybody          | boolean                     | YES           | true                                                              |            |           |        |
| end_year                         | character varying           | YES           |                                                                   |            |           |        |
| is_visible_for_everybody         | boolean                     | YES           |                                                                   |            |           |        |
| complement                       | text                        | YES           |                                                                   |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                   |            |           |        |
| description                      | text                        | YES           |                                                                   |            |           |        |
| end_date_use                     | character varying           | YES           |                                                                   |            |           |        |
| notes_end                        | character                   | YES           |                                                                   |            |           |        |
| standard_text_property           | text                        | YES           |                                                                   |            |           |        |
| notes_begin                      | character                   | YES           |                                                                   |            |           |        |
| modifier                         | integer                     | YES           |                                                                   |            |           |        |
