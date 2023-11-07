## Relational model


person (pk_person, name, auxiliary name 1, auxiliary name 2)

birth (begin_date, end_date) is this possible, do I need a primary key here?

death (begin_date, end_date) is this possible, do I need a primary key here?

artwork (pk_name of the artwork, type of the artwork, fk_date of creation)

workshop (pk_workshop, begin_date, end_date)

organisation / institution (pk_organisation / institution, fk_geographical place) 

geographical place (pk_geographical place, name, definition, longitude, latitude)

institution (pk_name of the institution, type of the institution)

When do I organize the geographical place / the dates in a class? And when do I split them and create another class?
