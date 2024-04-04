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


