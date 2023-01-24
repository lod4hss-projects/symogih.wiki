
# Table **user_group**

| column_name           | data_type         | is_nullable   | column_default                                        | Remarque   | Mapping   | Note   |
|:----------------------|:------------------|:--------------|:------------------------------------------------------|:-----------|:----------|:-------|
| fk_coac_project       | integer           | YES           |                                                       |            |           |        |
| group_name            | character varying | YES           |                                                       |            |           |        |
| pk_user_group         | integer           | NO            | nextval('bhp.user_group_pk_user_group_seq'::regclass) |            |           |        |
| fk_user               | integer           | YES           |                                                       |            |           |        |
| has_update_privileges | boolean           | YES           | false                                                 |            |           |        |
