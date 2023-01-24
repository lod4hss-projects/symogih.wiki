
# Table **type_content_associate_type_information**

| column_name                                | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:-------------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_type_content_associate_type_information | integer                     | NO            | nextval('bhp.type_content_associate_type_i_pk_type_content_associate_typ_seq'::regclass) |            |           |        |
| modifier                                   | integer                     | YES           |                                                                                          |            |           |        |
| specification                              | text                        | YES           |                                                                                          |            |           |        |
| notes                                      | text                        | YES           |                                                                                          |            |           |        |
| creator                                    | integer                     | YES           |                                                                                          |            |           |        |
| fk_type_information                        | integer                     | NO            |                                                                                          |            |           |        |
| modification_time                          | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_type_content                            | integer                     | NO            |                                                                                          |            |           |        |
| creation_time                              | timestamp without time zone | YES           |                                                                                          |            |           |        |
