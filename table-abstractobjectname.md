
# Table **abstract_object_name**

| column_name             | data_type                   | is_nullable   | column_default                                                            | Remarque   | Mapping   | Note   |
|:------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                | integer                     | YES           |                                                                           |            |           |        |
| creator                 | integer                     | YES           |                                                                           |            |           |        |
| name                    | character varying           | YES           |                                                                           |            |           |        |
| fk_abstract_object      | integer                     | NO            |                                                                           |            |           |        |
| end_month               | integer                     | YES           |                                                                           |            |           |        |
| comment_end_year        | character varying           | YES           |                                                                           |            |           |        |
| begin_day               | integer                     | YES           |                                                                           |            |           |        |
| end_year                | integer                     | YES           |                                                                           |            |           |        |
| pk_abstract_object_name | integer                     | NO            | nextval('bhp.abstract_object_name_pk_abstract_object_name_seq'::regclass) |            |           |        |
| comment_begin_year      | character varying           | YES           |                                                                           |            |           |        |
| begin_month             | integer                     | YES           |                                                                           |            |           |        |
| end_day                 | integer                     | YES           |                                                                           |            |           |        |
| lang_iso                | character                   | YES           |                                                                           |            |           |        |
| name_number             | integer                     | YES           |                                                                           |            |           |        |
| modification_time       | timestamp without time zone | YES           |                                                                           |            |           |        |
| concat_aona             | character varying           | YES           |                                                                           |            |           |        |
| notes                   | character varying           | YES           |                                                                           |            |           |        |
| creation_time           | timestamp without time zone | YES           |                                                                           |            |           |        |
| begin_year              | integer                     | YES           |                                                                           |            |           |        |
| is_standard_name        | boolean                     | YES           |                                                                           |            |           |        |
| fk_abob_abob_name_type  | integer                     | YES           |                                                                           |            |           |        |
| name_type               | character varying           | YES           |                                                                           |            |           |        |
