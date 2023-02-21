
# Table **actor_name**

| column_name        | data_type                   | is_nullable   | column_default                                        | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------|:-----------|:----------|:-------|
| modification_time  | timestamp without time zone | YES           |                                                       |Date de dernière modification du nom.|           |Il serait bien de conserver cette donnée.|
| comment_begin_year | character varying           | YES           |                                                       |Commentaire sur la date de début d'utilisation du nom.|           |        |
| lang_iso           | character                   | YES           |                                                       |Code ISO 639-3 de la langue du nom.|           |        |
| comment_end_year   | character varying           | YES           |                                                       |Commentaire sur la date de fin d'utilisation du nom.|           |        |
| apposition         | character varying           | YES           |                                                       |Apposition du nom : François d'Assise -> Assise|           |        |
| begin_day          | integer                     | YES           |                                                       |Jour du début d'utilisation du nom.|           |        |
| name_type          | character varying           | YES           |                                                       |Ancien type du nom.|           |Ne pas importer.|
| first_name         | character varying           | YES           |                                                       |Prénom.|           |        |
| name               | character varying           | YES           |                                                       |Nom de famille.|           |        |
| creation_time      | timestamp without time zone | YES           |                                                       |Date de création.|           |Il serait bien de conserver cette valeur.|
| concat_acna        | character varying           | YES           |                                                       |Identifiant du nom dans la BHP.|           ||
| name_number        | integer                     | YES           |                                                       |Voir Questions.|           |        |
| ordinal_text       | character varying           | YES           |                                                       |Valeur en chiffres romains.|           |        |
| end_year           | integer                     | YES           |                                                       |Année de fin d'utilisation du nom.|           |        |
| particle           | character varying           | YES           |                                                       |Particule : François d'Assise -> d'|           |        |
| begin_year         | integer                     | YES           |                                                       |Année de début d'utilisation du nom.|           |        |
| pk_actor_name      | integer                     | NO            | nextval('bhp.actor_name_pk_actor_name_seq'::regclass) |Clé primaire du nom dans la table.|           |        |
| fk_abob_name_type  | integer                     | YES           |                                                       |Type du nom.|           ||
| creator            | integer                     | YES           |                                                       |Identifiant du créateur (table admin_users).|           |        |
| ordinal_num        | integer                     | YES           |                                                       |Valeur numérique du chiffre romain.|           |        |
| preposition        | character varying           | YES           |                                                       |Dans le cas d'un nom noble (de, von...).|           |        |
| end_day            | integer                     | YES           |                                                       |Jour de fin d'utilisation du nom.|           |        |
| end_month          | integer                     | YES           |                                                       |Mois de fin d'utilisation du nom.|           |        |
| concat_name        | character varying           | YES           |                                                       |Concaténation du nom.|           |Cette valeur pourrait être utilisée pour l'importation, sauf si l'on choisit un ordre différent.|
| notes              | text                        | YES           |                                                       |Notes complémentaires.|           |        |
| fk_actor           | integer                     | NO            |                                                       |Clé étrangère de la table actor.|           |        |
| modifier           | integer                     | YES           |                                                       |Identifiant du dernier modificateur (table admin_users).|           |        |
| title              | character varying           | YES           |                                                       |Titre (noblesse...).|           |        |
| is_standard_name   | boolean                     | YES           |                                                       |Identification du nom standard (un par langue max).|           |        |
| begin_month        | integer                     | YES           |                                                       |Mois du début de l'utilisation du nom.|           |        |


## Questions
- A quoi correspond la colonne 'name_number'? Les valeurs présentent sont ['', 1, 2, 3, 4, 5, 6, 7, 11, 111]
  - J'ai demandé aussi à Djamel, nous n'arrivons plus à savoir à quoi servait cette colonne. A priori, elle devait servir pour une fonctionnalité désuète de la BHP.
- Que représente la colonne 'is_standard_name'? (Plus de 91% de True)
  - Nom standard de l'acteur (un standard max par langue), équivalent au favori dans la Toolbox.
- Que représente la colonne 'ordinal_text'? (Moins de 0.3% renseignés).
  - Sert à indiquer la valeur en chiffres romains d'un nom. Exemple "X" dans "Charles X".
- Similaire pour 'ordinal_number'? (Moins de 0.1% renseignés)
  - Idem mais valeur numérique. Exemple "10" dans "Charles 10". Cette valeur aurait dû être renseignée à chaque fois qu'une valeur en chiffres romains était entrée mais cela n'a quasiment jamais été fait.