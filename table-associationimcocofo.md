
# Table **association_imco_cofo**

| column_name                        | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-----------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| cle_importation_int                | integer                     | YES           |                                                                             |            |           |        |
| fk_concrete_form_imco              | integer                     | NO            |                                                                             |            |           |        |
| notes_begin                        | character                   | YES           |                                                                             |            |           |        |
| pk_association_imco_cofo           | integer                     | NO            | nextval('bhp.association_imco_cofo_pk_association_imco_cofo_seq'::regclass) |            |           |        |
| comment_begin_date                 | character varying           | YES           |                                                                             |            |           |        |
| creation_time                      | timestamp without time zone | YES           |                                                                             |            |           |        |
| fk_abob_type_association_imco_cofo | character                   | YES           |                                                                             |            |           |        |
| begin_date                         | character varying           | YES           |                                                                             |            |           |        |
| modification_time                  | timestamp without time zone | YES           |                                                                             |            |           |        |
| certainty_end                      | character                   | YES           |                                                                             |            |           |        |
| is_standard_imco                   | boolean                     | YES           |                                                                             |            |           |        |
| comment_end_date                   | character varying           | YES           |                                                                             |            |           |        |
| creator                            | integer                     | YES           |                                                                             |            |           |        |
| notes                              | text                        | YES           |                                                                             |            |           |        |
| cle_importation_var                | character varying           | YES           |                                                                             |            |           |        |
| fk_immovable_construction          | integer                     | NO            |                                                                             |            |           |        |
| notes_end                          | character                   | YES           |                                                                             |            |           |        |
| is_standard_cofo                   | boolean                     | YES           |                                                                             |            |           |        |
| certainty_begin                    | character                   | YES           |                                                                             |            |           |        |
| end_date                           | character varying           | YES           |                                                                             |            |           |        |
| modifier                           | integer                     | YES           |                                                                             |            |           |        |
| association_reason                 | text                        | YES           |                                                                             |            |           |        |
