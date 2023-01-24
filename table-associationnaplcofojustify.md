
# Table **association_napl_cofo_justify**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| fk_information                   | integer                     | NO            |                                                                                          |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_association_napl_cofo         | integer                     | NO            |                                                                                          |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
| association_reason               | text                        | YES           |                                                                                          |            |           |        |
| pk_association_napl_cofo_justify | integer                     | NO            | nextval('bhp.association_napl_cofo_justify_pk_association_napl_cofo_just_seq'::regclass) |            |           |        |
