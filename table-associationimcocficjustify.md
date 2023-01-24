
# Table **association_imco_cfic_justify**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_information                   | integer                     | NO            |                                                                                          |            |           |        |
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| pk_association_imco_cfic_justify | integer                     | NO            | nextval('bhp.association_imco_cfic_justify_pk_association_imco_cfic_just_seq'::regclass) |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
| association_reason               | text                        | YES           |                                                                                          |            |           |        |
| fk_association_imco_cofo         | integer                     | NO            |                                                                                          |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
