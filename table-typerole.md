
# Table **type_role**

| column_name          | data_type                   | is_nullable   | column_default                                      | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:----------------------------------------------------|:-----------|:----------|:-------|
| concat_standard_name | character varying           | YES           |                                                     |            |           |        |
| notes                | text                        | YES           |                                                     |            |           |        |
| creation_time        | timestamp without time zone | YES           |                                                     |            |           |        |
| concat_tyro          | character varying           | YES           |                                                     |            |           |        |
| creator              | integer                     | YES           |                                                     |            |           |        |
| modification_time    | timestamp without time zone | YES           |                                                     |            |           |        |
| description          | text                        | YES           |                                                     |            |           |        |
| modifier             | integer                     | YES           |                                                     |            |           |        |
| pk_type_role         | integer                     | NO            | nextval('bhp.type_role_pk_type_role_seq'::regclass) |            |           |        |
