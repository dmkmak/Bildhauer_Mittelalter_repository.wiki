## Relational model


o_person (pk_person, name, auxiliary name 1, auxiliary name 2)
o_artwork (pk_artwork, name of the artwork, type of the artwork, fk_date of creation, fk_geographical place)
o_organisation (pk_organisation, fk_geographical place) 
o_geographical place (pk_geographical place, name, definition, longitude, latitude)

birth (pk_birth, begin_date, end_date, fk_geographical place) _Is this possible, do I need a primary key here?_
death (pk_death, begin_date, end_date, fk_geographical place) _Is this possible, do I need a primary key here?_

r_





