
# Table **type_role_class**

| column_name          | data_type                   | is_nullable   | column_default                                                  | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:----------------------------------------------------------------|:-----------|:----------|:-------|
| class_type           | character varying           | YES           |                                                                 |            |           |        |
| modifier             | integer                     | YES           |                                                                 |            |           |        |
| modification_time    | timestamp without time zone | YES           |                                                                 |            |           |        |
| concat_standard_name | character varying           | YES           |                                                                 |            |           |        |
| creator              | integer                     | YES           |                                                                 |            |           |        |
| description          | text                        | YES           |                                                                 |            |           |        |
| creation_time        | timestamp without time zone | YES           |                                                                 |            |           |        |
| notes                | text                        | YES           |                                                                 |            |           |        |
| pk_type_role_class   | integer                     | NO            | nextval('bhp.type_role_class_pk_type_role_class_seq'::regclass) |            |           |        |
| concat_trcl          | character varying           | YES           |                                                                 |            |           |        |
