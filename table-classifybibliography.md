
# Table **classify_bibliography**

| column_name              | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_abstract_object       | integer                     | YES           |                                                                             |            |           |        |
| creation_time            | timestamp without time zone | YES           |                                                                             |            |           |        |
| pk_classify_bibliography | integer                     | NO            | nextval('bhp.classify_bibliography_pk_classify_bibliography_seq'::regclass) |            |           |        |
| creator                  | integer                     | YES           |                                                                             |            |           |        |
| end_date                 | character varying           | YES           |                                                                             |            |           |        |
| fk_bibliography          | integer                     | NO            |                                                                             |            |           |        |
| begin_date               | character varying           | YES           |                                                                             |            |           |        |
| association_reason       | text                        | YES           |                                                                             |            |           |        |
| modifier                 | integer                     | YES           |                                                                             |            |           |        |
| modification_time        | timestamp without time zone | YES           |                                                                             |            |           |        |
| notes                    | text                        | YES           |                                                                             |            |           |        |
