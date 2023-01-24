
# Table **classify_abstract_object**

| column_name                 | data_type                   | is_nullable   | column_default                                                                    | Remarque   | Mapping   | Note   |
|:----------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creator                     | integer                     | YES           |                                                                                   |            |           |        |
| notes                       | character varying           | YES           |                                                                                   |            |           |        |
| end_year                    | integer                     | YES           |                                                                                   |            |           |        |
| fk_abstract_object1         | integer                     | NO            |                                                                                   |            |           |        |
| fk_abstract_object2         | integer                     | NO            |                                                                                   |            |           |        |
| begin_year                  | integer                     | YES           |                                                                                   |            |           |        |
| modifier                    | integer                     | YES           |                                                                                   |            |           |        |
| association_reason          | character varying           | YES           |                                                                                   |            |           |        |
| pk_classify_abstract_object | integer                     | NO            | nextval('bhp.classify_abstract_object_pk_classify_abstract_object_seq'::regclass) |            |           |        |
| creation_time               | timestamp with time zone    | YES           |                                                                                   |            |           |        |
| modification_time           | timestamp without time zone | YES           |                                                                                   |            |           |        |
