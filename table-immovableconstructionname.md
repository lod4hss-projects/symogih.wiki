
# Table **immovable_construction_name**

| column_name                    | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso                       | character                   | YES           |                                                                                         |            |           |        |
| comment_begin_year             | character varying           | YES           |                                                                                         |            |           |        |
| modifier                       | integer                     | YES           |                                                                                         |            |           |        |
| end_month                      | integer                     | YES           |                                                                                         |            |           |        |
| comment_end_year               | character varying           | YES           |                                                                                         |            |           |        |
| name                           | character varying           | YES           |                                                                                         |            |           |        |
| name_type                      | character varying           | YES           |                                                                                         |            |           |        |
| creator                        | integer                     | YES           |                                                                                         |            |           |        |
| is_standard_name               | boolean                     | YES           |                                                                                         |            |           |        |
| begin_day                      | integer                     | YES           |                                                                                         |            |           |        |
| notes                          | text                        | YES           |                                                                                         |            |           |        |
| concat_icna                    | character varying           | YES           |                                                                                         |            |           |        |
| begin_month                    | integer                     | YES           |                                                                                         |            |           |        |
| modification_time              | timestamp without time zone | YES           |                                                                                         |            |           |        |
| fk_abob_imco_name_type         | integer                     | YES           |                                                                                         |            |           |        |
| fk_immovable_construction      | integer                     | NO            |                                                                                         |            |           |        |
| creation_time                  | timestamp without time zone | YES           |                                                                                         |            |           |        |
| end_day                        | integer                     | YES           |                                                                                         |            |           |        |
| pk_immovable_construction_name | integer                     | NO            | nextval('bhp.immovable_construction_name_pk_immovable_construction_name_seq'::regclass) |            |           |        |
| begin_year                     | integer                     | YES           |                                                                                         |            |           |        |
| end_year                       | integer                     | YES           |                                                                                         |            |           |        |
