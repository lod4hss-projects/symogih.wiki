
# Table **material_object_name**

| column_name             | data_type                   | is_nullable   | column_default                                                            | Remarque   | Mapping   | Note   |
|:------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------|:-----------|:----------|:-------|
| name_type               | character varying           | YES           |                                                                           |            |           |        |
| name                    | text                        | YES           |                                                                           |            |           |        |
| begin_year              | integer                     | YES           |                                                                           |            |           |        |
| pk_material_object_name | integer                     | NO            | nextval('bhp.material_object_name_pk_material_object_name_seq'::regclass) |            |           |        |
| comment_begin_year      | character varying           | YES           |                                                                           |            |           |        |
| modification_time       | timestamp without time zone | YES           |                                                                           |            |           |        |
| fk_material_object      | integer                     | NO            |                                                                           |            |           |        |
| creation_time           | timestamp without time zone | YES           |                                                                           |            |           |        |
| notes                   | text                        | YES           |                                                                           |            |           |        |
| creator                 | integer                     | YES           |                                                                           |            |           |        |
| concat_mona             | character varying           | YES           |                                                                           |            |           |        |
| modifier                | integer                     | YES           |                                                                           |            |           |        |
| name_number             | integer                     | YES           |                                                                           |            |           |        |
| lang_iso                | character                   | YES           |                                                                           |            |           |        |
| comment_end_year        | character varying           | YES           |                                                                           |            |           |        |
| concat_name_location    | text                        | YES           |                                                                           |            |           |        |
| end_year                | integer                     | YES           |                                                                           |            |           |        |
| is_standard_name        | boolean                     | YES           |                                                                           |            |           |        |
