### SQLite database reproducing the logical model. About ten rows of data per table produced manually, to illustrate data production and test whether the database structure (and therefore the conceptualization adopted) corresponds to the needs of the research.

### One or two SQL views storing one or two significant SQL queries

**SELECT** artwork_name AS Name

**FROM** o_artwork oa 

**WHERE** artwork_name LIKE "%Madonna%" ;


***



**SELECT** *

**FROM** o_artwork oa

**WHERE** (artwork_name LIKE "%Madonna%") AND (fk_iconography LIKE "%Mutter%") ;

***

SELECT artwork_name, fk_iconography 

FROM o_Artwork oa 

ORDER BY artwork_name ;


***
SELECT person_name, profession

FROM o_Person op, r_Role rr  

WHERE profession LIKE 'Sculptor';

***
Abfrage der Namen. Es werden alle Felder der entsprechenden Abfrage angezeigt, auch die leeren: 
SELECT person_name
FROM o_Person op 
;

***
Abfrage der Namen und Hilfsnamen. Es werden alle Felder der entsprechenden Abfrage angezeigt, auch die leeren: 
SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
;

***
Abfrage der Namen und Hilfsnamen. Suche nach allen Hilfsnamen 1, die mit Meister beginnen. Es werden alle Felder der entsprechenden Abfrage angezeigt: 
SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
WHERE auxiliary_name_1 LIKE "Meister%"
;

***
Abfrage der Namen und Hilfsnamen. Suche nach allen Hilfsnamen 1, welche die Silbe "Ma" beinhalten. Es werden alle Felder der entsprechenden Abfrage angezeigt: 

SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
WHERE auxiliary_name_1 LIKE "%Ma%"
;

***
Abfrage der Namen und Hilfsnamen. Suche nach allen Namen, welche die Silbe "Ma" beinhalten. Es werden alle Felder der entsprechenden Abfrage angezeigt: 
SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
WHERE (auxiliary_name_1  LIKE "%Ma%") OR (person_name LIKE "%Ma%") OR (auxiliary_name_2 LIKE "%Ma%")
;

***
Abfrage der Namen und Hilfsnamen. Suche nach allen Namen, welche in "person_name" nicht leer sind.
SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
WHERE NOT (person_name ISNULL)

***
Abfrage der Namen und Hilfsnamen. Suche nach allen Namen, welche in "person_name" nicht leer sind. Sortierung von Z nach A.
SELECT person_name, auxiliary_name_1, auxiliary_name_2  
FROM o_Person op 
WHERE NOT (person_name ISNULL)
ORDER BY person_name DESC ;

***
Abfrage der Namen der Kunstwerke und Kunstwerk-Definitionen. Suche nach allen Kunstwerken, welche die Definition "Altar" beinhalten. Verschiedene Kunstwerke werden mehrfach genannt, da sie in der Datenbank mehrfach aufgeführt sind (Stichwort: Ikonographie)
SELECT artwork_name, artwork_definition 
FROM o_Artwork oa JOIN o_Artwork_Type oat 
ON (pk_artwork_type = fk_type_artwork) 
WHERE artwork_definition = "Altar"
;

***
Fehlversuch oben genannte Abfrage einzugrenzen
SELECT artwork_name, artwork_definition, icon_defintion  
FROM   o_Artwork oa JOIN o_Artwork_Type oat JOIN o_Iconography oi 
ON (pk_artwork_type = fk_type_artwork) ON (pk_iconography = fk_iconography) 
WHERE icon_defintion = "Madonna" ;




