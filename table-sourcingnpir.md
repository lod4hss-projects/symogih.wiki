
# Table **sourcing_npir**

| column_name                          | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:-------------------------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                             | integer                     | YES           |                                                             |            |           |        |
| pk_sourcing_npir                     | integer                     | NO            | nextval('bhp.sourcing_npir_pk_sourcing_npir_seq'::regclass) |            |           |        |
| fk_information_role_numeric_property | integer                     | NO            |                                                             |            |           |        |
| modification_time                    | timestamp without time zone | YES           |                                                             |            |           |        |
| notes                                | text                        | YES           |                                                             |            |           |        |
| creator                              | integer                     | YES           |                                                             |            |           |        |
| fk_sourcing                          | integer                     | NO            |                                                             |            |           |        |
| creation_time                        | timestamp without time zone | YES           |                                                             |            |           |        |
