
# Table **doc_with_info_association_imco**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_doc_with_info_association_imco | integer                     | NO            | nextval('bhp.doc_with_info_association_imc_pk_doc_with_info_association__seq'::regclass) |            |           |        |
| fk_information                    | integer                     | NO            |                                                                                          |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
| fk_association_imco               | integer                     | NO            |                                                                                          |            |           |        |
