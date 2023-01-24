
# Table **concrete_form_imco**

| column_name                | data_type                   | is_nullable   | column_default                                                        | Remarque   | Mapping   | Note   |
|:---------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_time          | timestamp without time zone | YES           |                                                                       |            |           |        |
| cle_importation_var        | character varying           | YES           |                                                                       |            |           |        |
| modifier                   | integer                     | YES           |                                                                       |            |           |        |
| notes_begin                | character                   | YES           |                                                                       |            |           |        |
| end_date                   | character varying           | YES           |                                                                       |            |           |        |
| certainty_begin            | character                   | YES           |                                                                       |            |           |        |
| notes                      | text                        | YES           |                                                                       |            |           |        |
| comment_begin_date         | character varying           | YES           |                                                                       |            |           |        |
| cle_importation_int        | integer                     | YES           |                                                                       |            |           |        |
| begin_date                 | character varying           | YES           |                                                                       |            |           |        |
| creation_time              | timestamp without time zone | YES           |                                                                       |            |           |        |
| concat_cfic                | character varying           | YES           |                                                                       |            |           |        |
| concat_standard_name       | character varying           | YES           |                                                                       |            |           |        |
| comment_end_date           | character varying           | YES           |                                                                       |            |           |        |
| pk_concrete_form_imco      | integer                     | NO            | nextval('bhp.concrete_form_imco_pk_concrete_form_imco_seq'::regclass) |            |           |        |
| notes_end                  | character                   | YES           |                                                                       |            |           |        |
| fk_type_concrete_form_imco | integer                     | YES           |                                                                       |            |           |        |
| certainty_end              | character                   | YES           |                                                                       |            |           |        |
| description                | text                        | YES           |                                                                       |            |           |        |
| creator                    | integer                     | YES           |                                                                       |            |           |        |
