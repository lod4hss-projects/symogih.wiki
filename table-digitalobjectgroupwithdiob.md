
# Table **digital_object_group_with_diob**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| description                       | text                        | YES           |                                                                                          |            |           |        |
| begin_date                        | character varying           | YES           |                                                                                          |            |           |        |
| end_date                          | character varying           | YES           |                                                                                          |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
| fk_digital_object_child           | integer                     | NO            |                                                                                          |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
| fk_digital_object_parent          | integer                     | NO            |                                                                                          |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_digital_object_group_with_diob | integer                     | NO            | nextval('bhp.digital_object_group_with_dio_pk_digital_object_group_with__seq'::regclass) |            |           |        |
