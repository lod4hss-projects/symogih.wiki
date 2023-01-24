
# Table **social_characteristic**

| column_name                   | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes_begin                   | character                   | YES           |                                                                             |            |           |        |
| pk_social_characteristic      | integer                     | NO            | nextval('bhp.social_characteristic_pk_social_characteristic_seq'::regclass) |            |           |        |
| concat_names                  | text                        | YES           |                                                                             |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                             |            |           |        |
| creator                       | integer                     | YES           |                                                                             |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                             |            |           |        |
| end_year                      | integer                     | YES           |                                                                             |            |           |        |
| count_text_property           | integer                     | YES           | 0                                                                           |            |           |        |
| standard_text_property        | text                        | YES           |                                                                             |            |           |        |
| concat_soch                   | character varying           | YES           |                                                                             |            |           |        |
| notes_end                     | character                   | YES           |                                                                             |            |           |        |
| modifier                      | integer                     | YES           |                                                                             |            |           |        |
| concat_standard_name          | character varying           | YES           |                                                                             |            |           |        |
| certainty_begin               | character                   | YES           |                                                                             |            |           |        |
| notes                         | text                        | YES           |                                                                             |            |           |        |
| begin_year                    | integer                     | YES           |                                                                             |            |           |        |
| certainty_end                 | character                   | YES           |                                                                             |            |           |        |
| fk_type_social_characteristic | integer                     | YES           |                                                                             |            |           |        |
