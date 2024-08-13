
```
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?subjects

WHERE {

?subjects <http://purl.org/dc/terms/subject> dbr:Category:Sculptors

}
```
This search query returns four results, it leads to three individual sculptors, but also to the list https://dbpedia.org/page/List_of_sculptors.
This dynamic list of sculptors is as comprehensive as possible and contains sculptors of all genders and from all eras. In addition to the name, the entries also contain information on the year of birth, year of death and origin.

***
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
dbr:List_of_sculptors ?p ?o1.
?o1 a dbo:Person;
  dbp:birthDate ?birthDate.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( (?birthYear >= 200
            && ?birthYear < 2000 ) ) 
      }

```
Count the birth dates of the sculptors

***
```

PREFIX dbr: <http://dbpedia.org/resource/>

PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT ?p ?o 

WHERE { 

dbr:List_of_sculptors ?p ?o 

}
```

Search for all objects that are linked to the list of sculptors (PREFIX):

This search query returns various results, it also leads to the list https://dbpedia.org/page/List_of_sculptors
This dynamic list of sculptors is as comprehensive as possible and includes sculptors of all genders and from all eras. In addition to the name, the entries also contain information on year of birth, year of death and origin.

***

Selection of a single specific person
```

SELECT *

WHERE {

        ?artist rdfs:label "Niclas Gerhaert van Leyden"@en

}
```

***
```

Selection of a group of persons who are active in the "Sculpture" field.

SELECT *

WHERE {

        ?artist dbp:field "Sculpture" @en
 
}
```

***

Counts all entries for profession "Sculptor*".
```

PREFIX dbr: <http://dbpedia.org/resource/>

PREFIX dbo: <http://dbpedia.org/ontology/>

PREFIX dbp: <http://dbpedia.org/property/>

SELECT (COUNT(*) as ?effectif)

WHERE { ?thing_1 dbo:Profession dbr:Sculptor .

}
```

***

Lists all entries for occupation "Sculptor*
```

PREFIX dbr: <http://dbpedia.org/resource/>

PREFIX dbo: <http://dbpedia.org/ontology/>

PREFIX dbp: <http://dbpedia.org/property/>

SELECT *

WHERE { ?thing_1 dbo:occupation dbr:Sculptor .

      }
```

***

Selection of a group of people who are active in the "Sculpture" field. Query the names and works.
```

SELECT *

WHERE

     { ?artist dbp:field "Sculpture" @en ;

        dbp:name ?name ; 

        dbp:works ?works . 

     }
```
