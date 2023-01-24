
# Table **classify_bibl_with_collection**

| column_name                      | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| association_reason               | text                        | YES           |                                                                                          |            |           |        |
| begin_date                       | character varying           | YES           |                                                                                          |            |           |        |
| fk_bibliography                  | integer                     | NO            |                                                                                          |            |           |        |
| pk_classify_bibl_with_collection | integer                     | NO            | nextval('bhp.classify_bibl_with_collection_pk_classify_bibl_with_collect_seq'::regclass) |            |           |        |
| creator                          | integer                     | YES           |                                                                                          |            |           |        |
| modifier                         | integer                     | YES           |                                                                                          |            |           |        |
| end_date                         | character varying           | YES           |                                                                                          |            |           |        |
| fk_bibl_collection               | integer                     | YES           |                                                                                          |            |           |        |
| notes                            | text                        | YES           |                                                                                          |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                          |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                          |            |           |        |
