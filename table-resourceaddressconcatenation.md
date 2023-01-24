
# Table **resource_address_concatenation**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_digital_object                 | integer                     | YES           |                                                                                          |            |           |        |
| fk_resource_address               | integer                     | YES           |                                                                                          |            |           |        |
| pk_resource_address_concatenation | integer                     | NO            | nextval('bhp.resource_address_concatenatio_pk_resource_address_concatena_seq'::regclass) |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
