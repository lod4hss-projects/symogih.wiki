
# Table **abstract_object**

| column_name             | data_type                   | is_nullable   | column_default                                                  | Remarque   | Mapping   | Note   |
|:------------------------|:----------------------------|:--------------|:----------------------------------------------------------------|:-----------|:----------|:-------|
| certainty_begin         | character                   | YES           |                                                                 |            |           |        |
| notes                   | text                        | YES           |                                                                 |            |           |        |
| end_year                | integer                     | YES           |                                                                 |            |           |        |
| begin_year              | integer                     | YES           |                                                                 |            |           |        |
| concat_abob             | character varying           | YES           |                                                                 |            |           |        |
| creator                 | integer                     | YES           |                                                                 |            |           |        |
| standard_text_property  | text                        | YES           |                                                                 |            |           |        |
| concat_standard_name    | character varying           | YES           | NULL::character varying                                         |            |           |        |
| pk_abstract_object      | integer                     | NO            | nextval('bhp.abstract_object_pk_abstract_object_seq'::regclass) |            |           |        |
| creation_time           | timestamp without time zone | YES           |                                                                 |            |           |        |
| modification_time       | timestamp without time zone | YES           |                                                                 |            |           |        |
| notes_begin             | character                   | YES           |                                                                 |            |           |        |
| count_text_property     | integer                     | YES           | 0                                                               |            |           |        |
| notes_end               | character                   | YES           |                                                                 |            |           |        |
| fk_type_abstract_object | integer                     | YES           |                                                                 |            |           |        |
| certainty_end           | character                   | YES           |                                                                 |            |           |        |
| modifier                | integer                     | YES           |                                                                 |            |           |        |
