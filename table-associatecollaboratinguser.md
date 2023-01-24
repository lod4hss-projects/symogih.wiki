
# Table **associate_collaborating_user**

| column_name                     | data_type         | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------|:------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_associate_collaborating_user | integer           | NO            | nextval('bhp.associate_collaborating_user_pk_associate_collaborating_use_seq'::regclass) |            |           |        |
| notes                           | text              | YES           |                                                                                          |            |           |        |
| description                     | text              | YES           |                                                                                          |            |           |        |
| begin_date                      | character varying | YES           |                                                                                          |            |           |        |
| fk_collaborating_admin_user     | integer           | YES           |                                                                                          |            |           |        |
| end_date                        | character varying | YES           |                                                                                          |            |           |        |
| fk_admin_user                   | integer           | YES           |                                                                                          |            |           |        |
