
# Table **classify_asso_napl_cofo**

| column_name                | data_type                   | is_nullable   | column_default                                                                  | Remarque   | Mapping   | Note   |
|:---------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                   | integer                     | YES           |                                                                                 |            |           |        |
| modification_time          | timestamp without time zone | YES           |                                                                                 |            |           |        |
| fk_abstract_object         | integer                     | NO            |                                                                                 |            |           |        |
| notes                      | text                        | YES           |                                                                                 |            |           |        |
| pk_classify_asso_napl_cofo | integer                     | NO            | nextval('bhp.classify_asso_napl_cofo_pk_classify_asso_napl_cofo_seq'::regclass) |            |           |        |
| fk_association_napl_cofo   | integer                     | NO            |                                                                                 |            |           |        |
| creator                    | integer                     | YES           |                                                                                 |            |           |        |
| creation_time              | timestamp without time zone | YES           |                                                                                 |            |           |        |
