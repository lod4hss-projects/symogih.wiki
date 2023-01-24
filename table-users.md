
# Table **users**

| column_name   | data_type         | is_nullable   | column_default                             | Remarque   | Mapping   | Note   |
|:--------------|:------------------|:--------------|:-------------------------------------------|:-----------|:----------|:-------|
| email         | character varying | YES           |                                            |            |           |        |
| prenom        | character varying | YES           |                                            |            |           |        |
| login         | character varying | YES           |                                            |            |           |        |
| nom           | character varying | YES           |                                            |            |           |        |
| password      | character varying | YES           |                                            |            |           |        |
| pk_user       | integer           | NO            | nextval('bhp.users_pk_user_seq'::regclass) |            |           |        |
