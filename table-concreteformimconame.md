
# Table **concrete_form_imco_name**

| column_name                | data_type                   | is_nullable   | column_default                                                                  | Remarque   | Mapping   | Note   |
|:---------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creator                    | integer                     | YES           |                                                                                 |            |           |        |
| pk_concrete_form_imco_name | integer                     | NO            | nextval('bhp.concrete_form_imco_name_pk_concrete_form_imco_name_seq'::regclass) |            |           |        |
| begin_year                 | integer                     | YES           |                                                                                 |            |           |        |
| creation_time              | timestamp without time zone | YES           |                                                                                 |            |           |        |
| type                       | character varying           | YES           |                                                                                 |            |           |        |
| notes                      | text                        | YES           |                                                                                 |            |           |        |
| is_standard_name           | boolean                     | YES           |                                                                                 |            |           |        |
| fk_concrete_form_imco      | integer                     | NO            |                                                                                 |            |           |        |
| lang_iso                   | character                   | YES           |                                                                                 |            |           |        |
| comment_begin_year         | character varying           | YES           |                                                                                 |            |           |        |
| name                       | character varying           | YES           |                                                                                 |            |           |        |
| modifier                   | integer                     | YES           |                                                                                 |            |           |        |
| concat_cfin                | character varying           | YES           |                                                                                 |            |           |        |
| end_year                   | integer                     | YES           |                                                                                 |            |           |        |
| modification_time          | timestamp without time zone | YES           |                                                                                 |            |           |        |
| comment_end_year           | character varying           | YES           |                                                                                 |            |           |        |
