
# Table **classify_collective_actor**

| column_name                  | data_type                   | is_nullable   | column_default                                                           | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:-------------------------------------------------------------------------|:-----------|:----------|:-------|
| association_reason           | character varying           | YES           |                                                                          |            |           |        |
| end_year                     | integer                     | YES           |                                                                          |            |           |        |
| begin_year                   | integer                     | YES           |                                                                          |            |           |        |
| modifier                     | integer                     | YES           |                                                                          |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                                          |            |           |        |
| creator                      | integer                     | YES           |                                                                          |            |           |        |
| fk_collective_actor          | integer                     | YES           |                                                                          |            |           |        |
| pk_classify_collective_actor | integer                     | NO            | nextval('bhp.classify_collective_actor_pk_classify_actor_seq'::regclass) |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                                          |            |           |        |
| notes                        | character varying           | YES           |                                                                          |            |           |        |
| fk_abstract_object           | integer                     | YES           |                                                                          |            |           |        |
