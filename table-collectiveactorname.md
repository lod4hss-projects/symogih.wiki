
# Table **collective_actor_name**

| column_name              | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso                 | character                   | YES           |                                                                             |            |           |        |
| begin_year               | integer                     | YES           |                                                                             |            |           |        |
| end_day                  | integer                     | YES           |                                                                             |            |           |        |
| comment_begin_year       | character varying           | YES           |                                                                             |            |           |        |
| begin_month              | integer                     | YES           |                                                                             |            |           |        |
| pk_collective_actor_name | integer                     | NO            | nextval('bhp.collective_actor_name_pk_collective_actor_name_seq'::regclass) |            |           |        |
| creation_time            | timestamp without time zone | YES           |                                                                             |            |           |        |
| end_month                | integer                     | YES           |                                                                             |            |           |        |
| creator                  | integer                     | YES           |                                                                             |            |           |        |
| name                     | character varying           | YES           |                                                                             |            |           |        |
| notes                    | character varying           | YES           |                                                                             |            |           |        |
| modification_time        | timestamp without time zone | YES           |                                                                             |            |           |        |
| is_standard_name         | boolean                     | YES           |                                                                             |            |           |        |
| name_number              | integer                     | YES           |                                                                             |            |           |        |
| concat_cana              | character varying           | YES           |                                                                             |            |           |        |
| name_type                | character varying           | YES           |                                                                             |            |           |        |
| fk_collective_actor      | integer                     | NO            |                                                                             |            |           |        |
| comment_end_year         | character varying           | YES           |                                                                             |            |           |        |
| end_year                 | integer                     | YES           |                                                                             |            |           |        |
| modifier                 | integer                     | YES           |                                                                             |            |           |        |
| begin_day                | integer                     | YES           |                                                                             |            |           |        |
| fk_abob_coac_name_type   | integer                     | YES           |                                                                             |            |           |        |
