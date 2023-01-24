
# Table **documentary_unit_name**

| column_name              | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| comment_begin_year       | character varying           | YES           |                                                                             |            |           |        |
| notes                    | character varying           | YES           |                                                                             |            |           |        |
| name                     | character varying           | YES           |                                                                             |            |           |        |
| name_number              | integer                     | YES           |                                                                             |            |           |        |
| concat_duna              | character varying           | YES           |                                                                             |            |           |        |
| modification_time        | timestamp without time zone | YES           |                                                                             |            |           |        |
| modifier                 | integer                     | YES           |                                                                             |            |           |        |
| comment_end_year         | character varying           | YES           |                                                                             |            |           |        |
| pk_documentary_unit_name | integer                     | NO            | nextval('bhp.documentary_unit_name_pk_documentary_unit_name_seq'::regclass) |            |           |        |
| fk_documentary_unit      | integer                     | NO            |                                                                             |            |           |        |
| is_standard_name         | boolean                     | YES           |                                                                             |            |           |        |
| begin_year               | integer                     | YES           |                                                                             |            |           |        |
| end_year                 | integer                     | YES           |                                                                             |            |           |        |
| creation_time            | timestamp without time zone | YES           |                                                                             |            |           |        |
| lang_iso                 | character                   | YES           |                                                                             |            |           |        |
| creator                  | integer                     | YES           |                                                                             |            |           |        |
