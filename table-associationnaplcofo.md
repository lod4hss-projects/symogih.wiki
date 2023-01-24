
# Table **association_napl_cofo**

| column_name                        | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-----------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                              | text                        | YES           |                                                                             |            |           |        |
| end_date                           | character varying           | YES           |                                                                             |            |           |        |
| is_standard_cofo                   | boolean                     | YES           |                                                                             |            |           |        |
| modification_time                  | timestamp without time zone | YES           |                                                                             |            |           |        |
| association_reason                 | text                        | YES           |                                                                             |            |           |        |
| comment_end_date                   | character varying           | YES           |                                                                             |            |           |        |
| fk_abob_type_association_napl_cofo | integer                     | YES           |                                                                             |            |           |        |
| fk_named_place                     | integer                     | YES           |                                                                             |            |           |        |
| comment_begin_date                 | character varying           | YES           |                                                                             |            |           |        |
| certainty_begin                    | character                   | YES           |                                                                             |            |           |        |
| fk_object                          | character varying           | YES           |                                                                             |            |           |        |
| notes_begin                        | character                   | YES           |                                                                             |            |           |        |
| certainty_end                      | character                   | YES           |                                                                             |            |           |        |
| creator                            | integer                     | YES           |                                                                             |            |           |        |
| begin_date                         | character varying           | YES           |                                                                             |            |           |        |
| modifier                           | integer                     | YES           |                                                                             |            |           |        |
| fk_concrete_form                   | integer                     | NO            |                                                                             |            |           |        |
| creation_time                      | timestamp without time zone | YES           |                                                                             |            |           |        |
| cle_importation_int                | integer                     | YES           |                                                                             |            |           |        |
| cle_importation_var                | character varying           | YES           |                                                                             |            |           |        |
| pk_association_napl_cofo           | integer                     | NO            | nextval('bhp.association_napl_cofo_pk_association_napl_cofo_seq'::regclass) |            |           |        |
| is_standard_napl                   | boolean                     | YES           |                                                                             |            |           |        |
| notes_end                          | character                   | YES           |                                                                             |            |           |        |
