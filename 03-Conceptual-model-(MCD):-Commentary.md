This documentation contains explanations of the conceptual models:

# Object classes

## **Artwork**
Inculdes all thri-dimensional artworks. This is an object class (persistent item).

**Properties**
Name of the Artwork


## **Type of Artwork**
Includes all categories of thri-dimensional artworks. This is an object class (persistent item).

**Properties**
Type of the Artwork, definition (for example: "Ädikula" or "Altarschranke")


## **Iconography**
Iconographic description. This is an object class (persistent item).

**Properties**
Iconographic description (for example: "The scroll of heaven"), definition (for example: "Part of the Last Judgement")


## **Person**
Includes all human beings. This is an object class (persistent item).

**Properties**
Contains all kind of names like "name", "auxiliary names" to identify the specific human being. 


## **Geographical place**
Geographical and physical location of an artwork, this can be through the organisation, through a building or directly. This is an object class (persistent item).

**Properties**
Name, longitude, latitude


# temporal classes 

## **Role**
Refers to the role of involvement in a specific sculptural project. This is a temporal class (temporal entity).
As the person is separated from the role, one and the same person can take on different roles (even in a specific project).

Example: 
Theodoros Metochites > founder (from 1310-1317) > Chora Monastery 

Theodoros Metochites / Theoleptos > monk (from 1330-1332) > Chora Monastery

**Properties**
Includes type of involvement / function name (for example: master builder), profession (for example: stonemason), begin date, end date, note


## **Organisation**
Identifies the belonging of a larger organisational unit. This is a temporal class (temporal entity) (?)
Inculdes all kind of organisations as: workshops, schools, family, church communities.

**Properties**
Name of the instituion/organisation


## **Type of the Organisation**
Explains the type of the organisation. The separation of "Organisation" allows us to work with categories that are repeated regularly.

**Properties**
Type of organisation


## **Birth**
Birth and death are used to determine the period of creation. This is a temporal class (temporal entity). 

**Properties**
Date (in ISO 8601)


## **Death**
Birth and death are used to determine the period of creation. This is a temporal class (temporal entity)

**Properties**
Date (in ISO 8601)

## **Membership**
Explains the relation between person and organisation (family, institution, workshop …).
The addressee of a work of art. The separation of role and addressee makes it possible for one and the same person to be the architect (role) and owner (member of an ecclesiastical institution). This is a temporal class (temporal entity)

# Relationship
## **Built for**
"Built for" can connect a single artwork to multiple (or a single) organisations.
If an artwork is built for multiple organisations, the link is created from a specific artwork to multiple organisations. This is a temporal class (temporal entity)





