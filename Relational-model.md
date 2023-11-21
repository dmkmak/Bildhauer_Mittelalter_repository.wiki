## Relational model


o_person (pk_person, name, auxiliary name 1, auxiliary name 2, fk_birth, fk_death)
<br>
o_artwork (pk_artwork, name of the artwork, type of the artwork, iconographic programm)
<br>
o_organisation (pk_organisation, name of the organisation, type of the organisation, fk_geographical place) 
<br>
o_geographical place (pk_geographical place, name, longitude, latitude)
<br>

birth (pk_birth, begin_date, end_date, fk_geographical place)
<br>
death (pk_death, begin_date, end_date, fk_geographical place)
<br>

r_was created in (pk_was created in, fk_artwork, fk_geographical place)
<br>
r_was built for (pk_was built for, fk_artwork, fk_organisation)
<br>
r_is artist of (pk_was built for, fk_person, fk_artwork)
<br>
r_is donator of (pk_was built for, fk_person, fk_artwork)
<br>
r_ is member of (pk_is member of, fk_person, fk_organisation)
<br>





