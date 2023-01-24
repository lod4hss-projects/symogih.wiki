
# Table **classify_asso_imco_cofo**

| column_name                | data_type                   | is_nullable   | column_default                                                                  | Remarque   | Mapping   | Note   |
|:---------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creator                    | integer                     | YES           |                                                                                 |            |           |        |
| fk_abstract_object         | integer                     | NO            |                                                                                 |            |           |        |
| notes                      | text                        | YES           |                                                                                 |            |           |        |
| fk_association_imco_cofo   | integer                     | NO            |                                                                                 |            |           |        |
| creation_time              | timestamp without time zone | YES           |                                                                                 |            |           |        |
| modification_time          | timestamp without time zone | YES           |                                                                                 |            |           |        |
| pk_classify_asso_imco_cofo | integer                     | NO            | nextval('bhp.classify_asso_imco_cofo_pk_classify_asso_imco_cofo_seq'::regclass) |            |           |        |
| modifier                   | integer                     | YES           |                                                                                 |            |           |        |
