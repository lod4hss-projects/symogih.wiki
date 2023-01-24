
# Table **concrete_form_name**

| column_name           | data_type                   | is_nullable   | column_default                                                        | Remarque   | Mapping   | Note   |
|:----------------------|:----------------------------|:--------------|:----------------------------------------------------------------------|:-----------|:----------|:-------|
| comment_begin_year    | character varying           | YES           |                                                                       |            |           |        |
| description           | text                        | YES           |                                                                       |            |           |        |
| begin_year            | integer                     | YES           |                                                                       |            |           |        |
| concat_cfna           | character varying           | YES           |                                                                       |            |           |        |
| pk_concrete_form_name | integer                     | NO            | nextval('bhp.concrete_form_name_pk_concrete_form_name_seq'::regclass) |            |           |        |
| name                  | character varying           | YES           |                                                                       |            |           |        |
| creation_time         | timestamp without time zone | YES           |                                                                       |            |           |        |
| notes                 | text                        | YES           |                                                                       |            |           |        |
| modification_time     | timestamp without time zone | YES           |                                                                       |            |           |        |
| end_year              | integer                     | YES           |                                                                       |            |           |        |
| comment_end_year      | character varying           | YES           |                                                                       |            |           |        |
| fk_concrete_form      | integer                     | NO            |                                                                       |            |           |        |
| type                  | character varying           | YES           |                                                                       |            |           |        |
| is_standard_name      | boolean                     | YES           |                                                                       |            |           |        |
| lang_iso              | character                   | YES           |                                                                       |            |           |        |
| creator               | integer                     | YES           |                                                                       |            |           |        |
| modifier              | integer                     | YES           |                                                                       |            |           |        |
