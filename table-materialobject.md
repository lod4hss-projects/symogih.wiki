
# Table **material_object**

| column_name                   | data_type                   | is_nullable   | column_default                                                  | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------|:-----------|:----------|:-------|
| end_month                     | integer                     | YES           |                                                                 |            |           |        |
| creator                       | integer                     | YES           |                                                                 |            |           |        |
| fk_type_material_object       | integer                     | YES           |                                                                 |            |           |        |
| end_date_display              | character varying           | YES           |                                                                 |            |           |        |
| end_day                       | integer                     | YES           |                                                                 |            |           |        |
| comment_begin_date            | character varying           | YES           |                                                                 |            |           |        |
| notes                         | text                        | YES           |                                                                 |            |           |        |
| concat_maob                   | character varying           | YES           |                                                                 |            |           |        |
| begin_year                    | integer                     | YES           |                                                                 |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                 |            |           |        |
| end_date_w3c                  | character varying           | YES           |                                                                 |            |           |        |
| comment_end_date              | character varying           | YES           |                                                                 |            |           |        |
| standard_text_property        | text                        | YES           |                                                                 |            |           |        |
| begin_date_margin             | integer                     | YES           |                                                                 |            |           |        |
| end_date_margin               | integer                     | YES           |                                                                 |            |           |        |
| modifier                      | integer                     | YES           |                                                                 |            |           |        |
| concat_standard_name          | text                        | YES           |                                                                 |            |           |        |
| concat_standard_name_location | text                        | YES           |                                                                 |            |           |        |
| notes_end                     | character                   | YES           |                                                                 |            |           |        |
| pk_material_object            | integer                     | NO            | nextval('bhp.material_object_pk_material_object_seq'::regclass) |            |           |        |
| begin_date_display            | character varying           | YES           |                                                                 |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                 |            |           |        |
| begin_date_w3c                | character varying           | YES           |                                                                 |            |           |        |
| notes_begin                   | character                   | YES           |                                                                 |            |           |        |
| end_year                      | integer                     | YES           |                                                                 |            |           |        |
| count_text_property           | integer                     | YES           | 0                                                               |            |           |        |
| certainty_begin               | character                   | YES           |                                                                 |            |           |        |
| begin_month                   | integer                     | YES           |                                                                 |            |           |        |
| certainty_end                 | character                   | YES           |                                                                 |            |           |        |
| begin_day                     | integer                     | YES           |                                                                 |            |           |        |
