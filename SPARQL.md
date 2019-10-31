# Introductie

Alle voorwerpen die het tropenmuseum heeft zijn opgeslagen in een database. Dit data base is een veilig omgeving waar alles opgeslagen wordt met betreft info, datums, en locaties. 
Maar wat heeft SparQL hier mee te maken?

**SPARQL Protocol And RDF Query Language)**(wikipedia)

Een complexe manier van googlen in de database.
Wat het verder betekende is voor mij nogsteeds onduidelijk maar HEY! ik heb data kunnen ophalen met mijn SparQL Queries.

De opzet van een SparQL queries is vrijwel duidelijk. Allereerst, PREFIXES!
Wat er ook gebeurt. Plaats de prefix boven op de querie van jouw SparQl.

_(De betekenis achter de prefix is nogsteeds een mysterie, wel weet ik toevallig, als de ene niet lukt probeer het andere!)_

```PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
```

## De Data ophalen met de juiste informatie.

Omdat ik het simpel wilde houden had ik van de collectie Rookgerei nodig. Dit is opgehaald door het volgende:

```
SELECT ?cho ?title ?typeLabel ?placeName WHERE {
<https://hdl.handle.net/20.500.11840/termmaster14607>  skos:narrower* ?type . #de termmaster van rookgerei
      ?type skos:prefLabel ?typeLabel . #hier wil ik de naam terug krijgen van het type 
      ?cho edm:object ?type; 
           dc:title ?title .  # hier wil ik de titel van het voorwerp
  ?cho dct:spatial ?place ;
       dc:title ?title . 
  ?place skos:prefLabel ?placeName .
           
}
```

**Welk informatie was voor mij belangrijk?**
* Titel (hoewel dit behoorlijk saai uitkwam aangezien bijna alle rookpijp of pijpen heet)
* Type en Label
* De afkomst van het voorwerp

## Korte Reflect

SparQl heb ik maar snel gedaan en niet meer omgekeken. Ik heb de spullen die ik nodig had en heb het al snel daar gelaten. Ik wilde mij focussen op Vue en de mogelijkheden van de Framework. 
