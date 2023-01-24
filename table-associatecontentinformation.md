
# Table **associate_content_information**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_information                   | integer                     | NO            |                                                                                          |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_associate_content_information | integer                     | NO            | nextval('bhp.associate_content_information_pk_associate_content_informat_seq'::regclass) |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_content                       | integer                     | NO            |                                                                                          |            |           |        |
