
# Table **commentary**

| column_name       | data_type                   | is_nullable   | column_default                                        | Remarque   | Mapping   | Note   |
|:------------------|:----------------------------|:--------------|:------------------------------------------------------|:-----------|:----------|:-------|
| creation_time     | timestamp without time zone | YES           |                                                       |            |           |        |
| receiving_user    | integer                     | YES           |                                                       |            |           |        |
| visa              | boolean                     | YES           |                                                       |            |           |        |
| reply             | text                        | YES           |                                                       |            |           |        |
| pk_commentary     | integer                     | NO            | nextval('bhp.commentary_pk_commentary_seq'::regclass) |            |           |        |
| modification_time | timestamp without time zone | YES           |                                                       |            |           |        |
| fk_object         | character varying           | YES           |                                                       |            |           |        |
| commentary        | text                        | YES           |                                                       |            |           |        |
| creator           | integer                     | YES           |                                                       |            |           |        |
| modifier          | integer                     | YES           |                                                       |            |           |        |
