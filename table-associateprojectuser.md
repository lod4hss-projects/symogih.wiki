
# Table **associate_project_user**

| column_name               | data_type         | is_nullable   | column_default                                                                | Remarque   | Mapping   | Note   |
|:--------------------------|:------------------|:--------------|:------------------------------------------------------------------------------|:-----------|:----------|:-------|
| begin_date                | character varying | YES           |                                                                               |            |           |        |
| fk_coac_project           | integer           | YES           |                                                                               |            |           |        |
| pk_associate_project_user | integer           | NO            | nextval('bhp.associate_project_user_pk_associate_project_user_seq'::regclass) |            |           |        |
| fk_admin_user             | integer           | YES           |                                                                               |            |           |        |
| notes                     | text              | YES           |                                                                               |            |           |        |
| description               | text              | YES           |                                                                               |            |           |        |
| end_date                  | character varying | YES           |                                                                               |            |           |        |
