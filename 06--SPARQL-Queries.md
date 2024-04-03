This search query returns various results, it also leads to the list https://dbpedia.org/page/List_of_sculptors
This dynamic list of sculptors is as comprehensive as possible and includes sculptors of all genders and from all eras. In addition to the name, the entries also contain information on year of birth, year of death and origin.

PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?subjects

WHERE {

?subjects <http://purl.org/dc/terms/subject> dbr:Category:Sculptors

}
