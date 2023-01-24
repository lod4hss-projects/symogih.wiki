
# Table **digital_object_name**

| column_name            | data_type                   | is_nullable   | column_default                                                          | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:------------------------------------------------------------------------|:-----------|:----------|:-------|
| comment_end_year       | character varying           | YES           |                                                                         |            |           |        |
| name                   | character varying           | YES           |                                                                         |            |           |        |
| name_type              | character varying           | YES           |                                                                         |            |           |        |
| begin_year             | integer                     | YES           |                                                                         |            |           |        |
| end_month              | integer                     | YES           |                                                                         |            |           |        |
| is_standard_name       | boolean                     | YES           |                                                                         |            |           |        |
| name_number            | integer                     | YES           |                                                                         |            |           |        |
| comment_begin_year     | character varying           | YES           |                                                                         |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                                                         |            |           |        |
| end_day                | integer                     | YES           |                                                                         |            |           |        |
| fk_digital_object      | integer                     | NO            |                                                                         |            |           |        |
| concat_dona            | character varying           | YES           |                                                                         |            |           |        |
| modifier               | integer                     | YES           |                                                                         |            |           |        |
| creator                | integer                     | YES           |                                                                         |            |           |        |
| end_year               | integer                     | YES           |                                                                         |            |           |        |
| begin_month            | integer                     | YES           |                                                                         |            |           |        |
| pk_digital_object_name | integer                     | NO            | nextval('bhp.digital_object_name_pk_digital_object_name_seq'::regclass) |            |           |        |
| begin_day              | integer                     | YES           |                                                                         |            |           |        |
| notes                  | text                        | YES           |                                                                         |            |           |        |
| modification_time      | timestamp without time zone | YES           |                                                                         |            |           |        |
| lang_iso               | character                   | YES           |                                                                         |            |           |        |
| fk_abob_diob_name_type | integer                     | YES           |                                                                         |            |           |        |
