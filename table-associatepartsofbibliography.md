
# Table **associate_parts_of_bibliography**

| column_name                        | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:-----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                              | text                        | YES           |                                                                                          |            |           |        |
| association_reason                 | text                        | YES           |                                                                                          |            |           |        |
| fk_biblio_child                    | integer                     | NO            |                                                                                          |            |           |        |
| pk_associate_parts_of_bibliography | integer                     | NO            | nextval('bhp.associate_parts_of_bibliograp_pk_associate_parts_of_bibliog_seq'::regclass) |            |           |        |
| modifier                           | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                      | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modification_time                  | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                            | integer                     | YES           |                                                                                          |            |           |        |
| fk_biblio_parent                   | integer                     | YES           |                                                                                          |            |           |        |
