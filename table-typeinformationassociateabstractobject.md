
# Table **type_information_associate_abstract_object**

| column_name                                   | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_type_information_associate_abstract_object | integer                     | NO            | nextval('bhp.type_information_associate_ab_pk_type_information_associate_seq'::regclass) |            |           |        |
| modification_time                             | timestamp without time zone | YES           |                                                                                          |            |           |        |
| notes                                         | text                        | YES           |                                                                                          |            |           |        |
| fk_type_information                           | integer                     | NO            |                                                                                          |            |           |        |
| creator                                       | integer                     | YES           |                                                                                          |            |           |        |
| fk_abob                                       | integer                     | YES           |                                                                                          |            |           |        |
| specification                                 | text                        | YES           |                                                                                          |            |           |        |
| modifier                                      | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
