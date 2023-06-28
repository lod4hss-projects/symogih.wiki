## Valeurs des colonnes communes à plusieurs entités

### notes_begin et notes_end
1. Jusqu'à (inclus)
1. Exact
1. Autour de
1. À partir de (inclus)

### certainty_begin, certainty_end et certainty_date
1. certain
1. reconstituée
1. postulée

### property_type
Liste fermée :
- notice : correspond à la définition de l'objet.
- notice_web : correspond à la définition de l'objet avec l'autorisation de la publier sur le site web. Il a été décidé que toutes les définitions étaient publiables, notice et notice_web sont donc équivalentes.
- complément : notes complémentaires. Elles n'ont pas valeur de définition mais viennent la compléter.

## Compléments sur les dates

### Type de date
- Dans la BHP, les dates peuvent être typées : 
  - La plus simple, une date unique :
    - Date unique : information_date.fk_abob_type_information_date = 246 -> P82 at some time within
  - Si la date unique n'est pas exactement connue, l'utilisateur a pu préciser un intervalle :
    - Date unique (à partir de, inclus) : information_date.fk_abob_type_information_date = 1125 -> P82a begin of the begin
    - Date unique (jusqu'à, inclus) : information_date.fk_abob_type_information_date = 1126 -> P82b end of the end
  - Si on connaît une période intermédiaire sûre :
    - Période intermédiaire (à partir de, inclus) : information_date.fk_abob_type_information_date = 1289 -> P81a end of the begin
    - Période intermédiaire (jusqu'à, inclus) : information_date.fk_abob_type_information_date = 1290 -> P81b begin of the end
- Autres types (en cours)

### Indication de fiabilité
- Dans la BHP, il est possible aussi de préciser la fiabilité de la date, ce qui n'est pas possible dans GV. Si elle est exacte, aucun problème. Si elle est postulée ou reconstituée, il faut garder la trace de cette précision en ajoutant un commentaire dans l'événement. Cf. https://github.com/geovistory/symogih/wiki/Compl%C3%A9ments
  - TeEn geov:P19 has comment geov:C20 Comment avec pour valeur "Date reconstituée" (certainty_date = 2) ou "Date postulée" (certainty_date = 3).
  - Pour indiquer qu'il ne s'agit pas d'un commentaire sur l'entité temporelle mais bien sur la date de cette entité, ajouter un type "Commentaire sur la date" (id GV 7953586) comme valeur pour P22 has comment type.

### Compléments et notes

- Dans la BHP, il est possible d'ajouter des compléments ou des notes sur les dates des entités temporelles, ce qui n'est pas possible dans GV. Il faut pouvoir cependant conserver cette information en ajoutant un commentaire dans l'événement. Ces données se trouvent dans les colonnes information_date.complement, information_date.notes et information_date.date_hour_label.
  - cas 1 : information_date.complement et information_date.date_hour_label
    - TeEn geov:P19 has comment geov:C20 Comment geov:P22 has comment type "Compléments sur la date" (id GV 8065621).
  - cas 2 : information_date.notes
    - TeEn geov:P19 has comment geov:C20 Comment geov:P22 has comment type "Notes sur la date" (id GV 8065632).