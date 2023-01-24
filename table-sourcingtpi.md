
# Table **sourcing_tpi**

| column_name                  | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| pk_sourcing_tpi              | integer                     | NO            | nextval('bhp.sourcing_tpi_pk_sourcing_tpi_seq'::regclass) |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                           |            |           |        |
| creator                      | integer                     | YES           |                                                           |            |           |        |
| fk_information_text_property | integer                     | NO            |                                                           |            |           |        |
| modifier                     | integer                     | YES           |                                                           |            |           |        |
| fk_sourcing                  | integer                     | NO            |                                                           |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                           |            |           |        |
| notes                        | text                        | YES           |                                                           |            |           |        |
