
# Table **users_manual**

| column_name     | data_type         | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:----------------|:------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| url             | character varying | YES           |                                                           |            |           |        |
| code            | character varying | YES           |                                                           |            |           |        |
| notes           | text              | YES           |                                                           |            |           |        |
| pk_users_manual | integer           | NO            | nextval('bhp.users_manual_pk_users_manual_seq'::regclass) |            |           |        |
