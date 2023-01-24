
# Table **doc_with_info_association_napl**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_association_napl               | integer                     | NO            |                                                                                          |            |           |        |
| fk_information                    | integer                     | NO            |                                                                                          |            |           |        |
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
| pk_doc_with_info_association_napl | integer                     | NO            | nextval('bhp.doc_with_info_association_nap_pk_doc_with_info_association__seq'::regclass) |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
