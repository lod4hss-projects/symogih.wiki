
# Table **resource_address**

| column_name                   | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| complement                    | text                        | YES           |                                                                   |            |           |        |
| concat_resource_address       | text                        | YES           |                                                                   |            |           |        |
| uri_second_part               | text                        | YES           |                                                                   |            |           |        |
| uri                           | text                        | YES           |                                                                   |            |           |        |
| notes                         | text                        | YES           |                                                                   |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                   |            |           |        |
| is_uri_for_concatenation      | boolean                     | YES           |                                                                   |            |           |        |
| begin_date                    | character varying           | YES           |                                                                   |            |           |        |
| database_name                 | character varying           | YES           |                                                                   |            |           |        |
| end_date                      | character varying           | YES           |                                                                   |            |           |        |
| schema_name                   | character varying           | YES           |                                                                   |            |           |        |
| dates_comment                 | text                        | YES           |                                                                   |            |           |        |
| server_ip                     | character varying           | YES           |                                                                   |            |           |        |
| fk_abob_type_resource_address | integer                     | YES           |                                                                   |            |           |        |
| creator                       | integer                     | YES           |                                                                   |            |           |        |
| description                   | text                        | YES           |                                                                   |            |           |        |
| modifier                      | integer                     | YES           |                                                                   |            |           |        |
| id_in_table                   | integer                     | YES           |                                                                   |            |           |        |
| table_name                    | character varying           | YES           |                                                                   |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                   |            |           |        |
| concat_read                   | character varying           | YES           |                                                                   |            |           |        |
| pk_resource_address           | integer                     | NO            | nextval('bhp.resource_address_pk_resource_address_seq'::regclass) |            |           |        |
