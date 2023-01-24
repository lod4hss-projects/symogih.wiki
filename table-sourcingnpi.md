
# Table **sourcing_npi**

| column_name                     | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:--------------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| creation_time                   | timestamp without time zone | YES           |                                                           |            |           |        |
| fk_sourcing                     | integer                     | NO            |                                                           |            |           |        |
| creator                         | integer                     | YES           |                                                           |            |           |        |
| modification_time               | timestamp without time zone | YES           |                                                           |            |           |        |
| notes                           | text                        | YES           |                                                           |            |           |        |
| modifier                        | integer                     | YES           |                                                           |            |           |        |
| pk_sourcing_npi                 | integer                     | NO            | nextval('bhp.sourcing_npi_pk_sourcing_npi_seq'::regclass) |            |           |        |
| fk_information_numeric_property | integer                     | NO            |                                                           |            |           |        |
