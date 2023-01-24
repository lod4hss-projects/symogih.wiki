
# Table **associate_project**

| column_name          | data_type                   | is_nullable   | column_default                                                      | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:--------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_time    | timestamp without time zone | YES           |                                                                     |            |           |        |
| pk_associate_project | integer                     | NO            | nextval('bhp.associate_project_pk_associate_project_seq'::regclass) |            |           |        |
| is_validated         | boolean                     | YES           |                                                                     |            |           |        |
| creator              | integer                     | YES           |                                                                     |            |           |        |
| modifier             | integer                     | YES           |                                                                     |            |           |        |
| end_year             | integer                     | YES           |                                                                     |            |           |        |
| notes                | text                        | YES           |                                                                     |            |           |        |
| object_label         | text                        | YES           |                                                                     |            |           |        |
| is_to_be_published   | boolean                     | YES           |                                                                     |            |           |        |
| complements          | text                        | YES           |                                                                     |            |           |        |
| creation_time        | timestamp without time zone | YES           |                                                                     |            |           |        |
| fk_object            | character varying           | YES           |                                                                     |            |           |        |
| fk_collective_actor  | integer                     | YES           |                                                                     |            |           |        |
| fk_abstract_object   | integer                     | YES           |                                                                     |            |           |        |
| begin_year           | integer                     | YES           |                                                                     |            |           |        |
