
# Table **sourcing_tpir**

| column_name                       | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| notes                             | text                        | YES           |                                                             |            |           |        |
| pk_sourcing_tpir                  | integer                     | NO            | nextval('bhp.sourcing_tpir_pk_sourcing_tpir_seq'::regclass) |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                             |            |           |        |
| fk_sourcing                       | integer                     | NO            |                                                             |            |           |        |
| creator                           | integer                     | YES           |                                                             |            |           |        |
| fk_information_role_text_property | integer                     | NO            |                                                             |            |           |        |
| modifier                          | integer                     | YES           |                                                             |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                             |            |           |        |
