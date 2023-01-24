
# Table **classify_documentation**

| column_name               | data_type                   | is_nullable   | column_default                                                                | Remarque   | Mapping   | Note   |
|:--------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_classify_documentation | integer                     | NO            | nextval('bhp.classify_documentation_pk_classify_documentation_seq'::regclass) |            |           |        |
| modifier                  | integer                     | YES           |                                                                               |            |           |        |
| begin_year                | integer                     | YES           |                                                                               |            |           |        |
| end_year                  | integer                     | YES           |                                                                               |            |           |        |
| notes                     | text                        | YES           |                                                                               |            |           |        |
| association_reason        | text                        | YES           |                                                                               |            |           |        |
| creator                   | integer                     | YES           |                                                                               |            |           |        |
| fk_documentation          | integer                     | NO            |                                                                               |            |           |        |
| modification_time         | timestamp without time zone | YES           |                                                                               |            |           |        |
| creation_time             | timestamp without time zone | YES           |                                                                               |            |           |        |
| fk_abstract_object        | integer                     | NO            |                                                                               |            |           |        |
