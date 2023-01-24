
# Table **type_content_associate_abstract_object**

| column_name                               | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| specification                             | text                        | YES           |                                                                                          |            |           |        |
| pk_type_content_associate_abstract_object | integer                     | NO            | nextval('bhp.type_content_associate_abstra_pk_type_content_associate_abs_seq'::regclass) |            |           |        |
| fk_abob                                   | integer                     | YES           |                                                                                          |            |           |        |
| modifier                                  | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                             | timestamp without time zone | YES           |                                                                                          |            |           |        |
| notes                                     | text                        | YES           |                                                                                          |            |           |        |
| fk_type_content                           | integer                     | NO            |                                                                                          |            |           |        |
| modification_time                         | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                                   | integer                     | YES           |                                                                                          |            |           |        |
