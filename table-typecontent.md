
# Table **type_content**

| column_name                      | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| description                      | text                        | YES           |                                                           |            |           |        |
| begin_year                       | integer                     | YES           |                                                           |            |           |        |
| creator                          | integer                     | YES           |                                                           |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                           |            |           |        |
| is_visible_for_everybody         | boolean                     | YES           |                                                           |            |           |        |
| notes                            | text                        | YES           |                                                           |            |           |        |
| end_year_comment                 | character varying           | YES           |                                                           |            |           |        |
| begin_year_comment               | character varying           | YES           |                                                           |            |           |        |
| end_date_use                     | character varying           | YES           |                                                           |            |           |        |
| complement                       | text                        | YES           |                                                           |            |           |        |
| modifier                         | integer                     | YES           |                                                           |            |           |        |
| concat_tyco                      | character varying           | YES           |                                                           |            |           |        |
| fk_abob_type_knowledge_unit_type | integer                     | YES           |                                                           |            |           |        |
| pk_type_content                  | integer                     | NO            | nextval('bhp.type_content_pk_type_content_seq'::regclass) |            |           |        |
| end_year                         | integer                     | YES           |                                                           |            |           |        |
| concat_standard_name             | text                        | YES           |                                                           |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                           |            |           |        |
