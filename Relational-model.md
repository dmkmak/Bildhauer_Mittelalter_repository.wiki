## Relational model


person (pk_person, name, auxiliary name 1, auxiliary name 2, fk_artwork, fk_workshop, fk_institution_organisation)

birth (begin_date, end_date, fk_geographical place) _Is this possible, do I need a primary key here?_

death (begin_date, end_date, fk_geographical place) _Is this possible, do I need a primary key here?_

artwork (pk_name of the artwork, type of the artwork, fk_date of creation, fk_geographical place)

workshop (pk_workshop, begin_date, end_date)

organisation / institution (pk_organisation / institution, fk_geographical place) 

geographical place (pk_geographical place, name, definition, longitude, latitude)

institution (pk_name of the institution, type of the institution)

_When do I organize the geographical place / the dates in a class? And when do I split them and create another class?_
