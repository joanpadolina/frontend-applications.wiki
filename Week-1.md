## Maandag
Hoorcollege in het Tropenmuseum in Amsterdam. Voornamelijk inhoudelijk verteld over hoe de musea's in elkaar zit en het doel ervan. De sprekers waren, Cindy, Ivo en Peter. Cindy is de organisator en is tevens onze klant. Ivo kan je terecht om bepaalde programmeer talen vragen te stellen.

## Dinsdag
* Framework

Voor de framework onderzoek heb ik gekozen om Vue te leren omdat dit mij interessant lijkt. Volgens de documentatie is het makkelijk te leren en is alleen gebaseerd op "view".

**Wat is VUE? en Waarom gebruiken we VUE**
1. vitual DOM
1. Styling 
1. renderen van pagina's
1.* veel data die met frontend wordt weergegeven waarbij gebruikers mee een interactie kan vormen. De data van het tropenmuseum.
1. Dynamische data's 

* Webpack
* SparQL
* Document endpoint en koloniale terretoria
* Build tools
* Bundling

### Concept

**Evolution of smoking **

Doelgroep: Rokers
Het doel: Welke redenen hebben mensen van vroeger nodig om te roken.

Roken valt onder verslavende middelen die je kan gebruiken tegen stress of andere redenen. Met mijn concept wil ik de verandering van het roken weergeven. Tegenwoordig bestaat er een E-sigaret en is normaal in 2019. Maar door de tijd heen is het manier van roken natuurlijk veranderd. 


## Woensdag
* SparQL
Voor mijn concept wil ik alle pijpen in verband met rookgerei erbij gehaald. 

````PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?typeLabel ?placeName WHERE {
<https://hdl.handle.net/20.500.11840/termmaster14607>  skos:narrower* ?type . #de termmaster van rookgerei
      ?type skos:prefLabel ?typeLabel . #hier wil ik de naam terug krijgen van het type 
      ?cho edm:object ?type; 
           dc:title ?title .  # hier wil ik de titel van het voorwerp
  ?cho dct:spatial ?place ;
       dc:title ?title . 
  ?place skos:prefLabel ?placeName .
           
}
````

## Donderdag
## Vrijdag