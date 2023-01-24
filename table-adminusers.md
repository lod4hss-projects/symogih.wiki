
# Table **admin_users**

| column_name          | data_type         | is_nullable   | column_default                                    | Remarque   | Mapping   | Note   |
|:---------------------|:------------------|:--------------|:--------------------------------------------------|:-----------|:----------|:-------|
| prenom               | character varying | YES           |                                                   |            |           |        |
| status               | boolean           | NO            | true                                              |            |           |        |
| pk_user              | integer           | NO            | nextval('bhp.admin_users_pk_admin_seq'::regclass) |            |           |        |
| password             | character varying | YES           |                                                   |            |           |        |
| institution          | character varying | YES           |                                                   |            |           |        |
| has_validated_policy | boolean           | NO            | true                                              |            |           |        |
| nom                  | character varying | YES           |                                                   |            |           |        |
| login                | character varying | YES           |                                                   |            |           |        |
| account_type         | character varying | YES           |                                                   |            |           |        |
| email                | character varying | YES           |                                                   |            |           |        |
