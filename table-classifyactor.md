
# Table **classify_actor**

| column_name        | data_type                   | is_nullable   | column_default                                                | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:--------------------------------------------------------------|:-----------|:----------|:-------|
| creator            | integer                     | YES           |                                                               |            |           |        |
| fk_abstract_object | integer                     | YES           |                                                               |            |           |        |
| creation_time      | timestamp without time zone | YES           |                                                               |            |           |        |
| modification_time  | timestamp without time zone | YES           |                                                               |            |           |        |
| modifier           | integer                     | YES           |                                                               |            |           |        |
| notes              | character varying           | YES           |                                                               |            |           |        |
| begin_year         | integer                     | YES           |                                                               |            |           |        |
| association_reason | character varying           | YES           |                                                               |            |           |        |
| pk_classify_actor  | integer                     | NO            | nextval('bhp.classify_actor_pk_classify_actor_seq'::regclass) |            |           |        |
| fk_actor           | integer                     | YES           |                                                               |            |           |        |
| end_year           | integer                     | YES           |                                                               |            |           |        |
