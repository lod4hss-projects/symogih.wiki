
# Table **named_place_name**

| column_name            | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| concat_plna            | character varying           | YES           |                                                                   | Identifiant du nom dans la BHP.           |           |        |
| fk_abob_napl_name_type | integer                     | YES           |                                                                   | Type du nom.           |           |        |
| begin_day              | integer                     | YES           |                                                                   |            Jour du début d'utilisation du nom.|           |        |
| begin_month            | integer                     | YES           |                                                                   |            Mois du début d'utilisation du nom.|           |        |
| name_type              | character varying           | YES           |                                                                   |            Type de nom obsolète.|           |        |
| creation_time          | timestamp without time zone | YES           |                                                                   |            Date de création.|           |        |
| is_standard_name       | boolean                     | YES           |                                                                   |            Identification du nom standard (un par langue max).|           |        |
| modifier               | integer                     | YES           |                                                                   |            Identifiant du dernier modificateur (table admin_users).|           |        |
| comment_begin_year     | character varying           | YES           |                                                                   |            Commentaire sur la date de début d'utilisation du nom.|           |        |
| modification_time      | timestamp without time zone | YES           |                                                                   |            Date de dernière modification.|           |        |
| creator                | integer                     | YES           |                                                                   |            Identifiant du créateur (table admin_users).|           |        |
| comment_end_year       | character varying           | YES           |                                                                   |            Commentaire sur la date de fin d'utilisation du nom.|           |        |
| end_month              | integer                     | YES           |                                                                   |            Mois de fin d'utilisation du nom.|           |        |
| notes                  | text                        | YES           |                                                                   |            Notes complémentaires.|           |        |
| complement_address     | character varying           | YES           |                                                                   |            Aucun lieu n'utilise ce champ.|Ne pas importer.|        |
| fk_named_place         | integer                     | YES           |                                                                   |            Clé étrangère de la table named_place.|           |        |
| pk_named_place_name    | integer                     | NO            | nextval('bhp.named_place_name_pk_named_place_name_seq'::regclass) |            Clé primaire.|           |        |
| begin_year             | integer                     | YES           |                                                                   |            Année de début d'utilisation du nom.|           |        |
| name                   | character varying           | YES           |                                                                   |            Nom.|           |        |
| end_day                | integer                     | YES           |                                                                   |            Jour de fin d'utilisation du nom.|           |        |
| number                 | integer                     | YES           |                                                                   |            Numéro (pour une adresse).|           |        |
| end_year               | integer                     | YES           |                                                                   |            Année de fin d'utilisation du nom.|           |        |
| lang_iso               | character                   | YES           |                                                                   |            Code ISO 639-3 de la langue du nom.|           |        |
| complement_number      | character varying           | YES           |                                                                   |            Complément du numéro (pour une adresse).|           |        |
