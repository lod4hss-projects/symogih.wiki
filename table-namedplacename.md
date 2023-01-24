
# Table **named_place_name**

| column_name            | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| concat_plna            | character varying           | YES           |                                                                   |            |           |        |
| fk_abob_napl_name_type | integer                     | YES           |                                                                   |            |           |        |
| begin_day              | integer                     | YES           |                                                                   |            |           |        |
| begin_month            | integer                     | YES           |                                                                   |            |           |        |
| name_type              | character varying           | YES           |                                                                   |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                                                   |            |           |        |
| is_standard_name       | boolean                     | YES           |                                                                   |            |           |        |
| modifier               | integer                     | YES           |                                                                   |            |           |        |
| comment_begin_year     | character varying           | YES           |                                                                   |            |           |        |
| modification_time      | timestamp without time zone | YES           |                                                                   |            |           |        |
| creator                | integer                     | YES           |                                                                   |            |           |        |
| comment_end_year       | character varying           | YES           |                                                                   |            |           |        |
| end_month              | integer                     | YES           |                                                                   |            |           |        |
| notes                  | text                        | YES           |                                                                   |            |           |        |
| complement_address     | character varying           | YES           |                                                                   |            |           |        |
| fk_named_place         | integer                     | YES           |                                                                   |            |           |        |
| pk_named_place_name    | integer                     | NO            | nextval('bhp.named_place_name_pk_named_place_name_seq'::regclass) |            |           |        |
| begin_year             | integer                     | YES           |                                                                   |            |           |        |
| name                   | character varying           | YES           |                                                                   |            |           |        |
| end_day                | integer                     | YES           |                                                                   |            |           |        |
| number                 | integer                     | YES           |                                                                   |            |           |        |
| end_year               | integer                     | YES           |                                                                   |            |           |        |
| lang_iso               | character                   | YES           |                                                                   |            |           |        |
| complement_number      | character varying           | YES           |                                                                   |            |           |        |
