## Relational model


o_person (pk_person, name, auxiliary name 1, auxiliary name 2, fk_is the artist of, fk_is donator of)
o_artwork (pk_artwork, name of the artwork, type of the artwork, iconographic programm, fk_was created in, fk_was built for)
o_organisation (pk_organisation, name of the organisation, type of the organisation, fk_geographical place) 
o_geographical place (pk_geographical place, name, longitude, latitude)

birth (pk_birth, begin_date, end_date, fk_geographical place)
death (pk_death, begin_date, end_date, fk_geographical place)

r_was created in (pk_was created in)
r_was built for (pk_was built for)
r_is artist of
r_is donator of
r_ is member of





