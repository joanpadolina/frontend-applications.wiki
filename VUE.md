![vues](https://github.com/joanpadolina/frontend-applications/blob/master/wiki-image/vuesvg.png)
# Introductie

Vue.js is een "progressive javascript framework" die het maken van website met dynamische data een stuk makkelijker maakt. Doordat het programma "open source" is kan iedereen er gebruik van maken en is het tevens ook het meest lichtste framework die er is.

## Eerste ontmoeting

Voor het installeren van Vue door middel van de VUE website de "HelloWorld" geïnstalleerd die eigenlijk een opzet maakt voor jouw om te gebruiken. Dit is vooral handig als je niet alles pakketen van vue 1-voor-1 wilt downloaden. Voordat ik de vue cli heb geïnstalleerd keek ik hoe je het handmatig kon downloaden. Ik ben er snel achter gekomen dat er heel wat bij komt kijken daarom heb ik ervoor gekozen om de CLI versie te downloaden met de "HelloWorld" voorbeeld. 

De voorbeeld opzet vind ik vrij duidelijk met het laten zien waar bepaalde componenten geimporteerd worden. Omdat het vrij basic is was het voor mij niet duidelijk hoe de routing via VUE werkt. 

```javascript 
import Vue from 'vue'
import Content from './components/Content.vue'

export default {
  components: {
    Content,
    Header
  }
```
## Exports 

Het belangrijkste wat je moet weten van Vue is dat je niet zomaar code in de script kan plaatsten en hopen dat dit werkt. Voor Vue heb je de volgende nodig:

````javascript
export defaults(){
}
data(){
}
mounted() {
}
methods(){
}
created(){
}

````

Binnen in de brackets plaats je de code die je wilt gebruiken. Hoewel het nog niet helemaal duidelijk is waar je het bepaalde code plaatst weet ik wel dat als je het buiten de brackets plaats de code niet dat draaien.  
Met dit begrip heb ik vooral moeite mee omdat, ik code moet ordenen in zijn categorie. De reden hiervoor is te weinig javascript skills om te begrijpen hoe je code van elkaar afhoud en aan kan roepen.

## Documentatie
Er is veel gedocumenteerd waardoor je goed op weg geholpen wordt. Als de taal een beetje begrijpt en weet waar je stukjes codes het beste kan plaatsen is het wel te overzien. Maar zolang je engels en javascript een twijfel geval is wordt het al gauw tricky. Maar je hebt wel een ruim aanbod aan packages en je hoeft bijna zelf niks te coderen.

## Reflectie

De afgelopen weken heb ik voor het eerst een kennismaking gemaakt met het framework en de manier van werken ervan. Ik dacht dat door het Block Tech van afgelopen jaar, makkelijker zou zijn om het te begrijpen hoe het systeem werkt. Ik ben snel achtergekomen dat, omdat ik gewerkt heb met een andere templating tool View, ik wel begreep hoe je bepaalde data kan renderen. Nadeel van VUE is de manier van denken weer anders is dan ik gewend ben. Je merkt al gauw wanneer je javascript kennis niet voldoende is voor dit vak. Het was voornamelijk moeilijk navigeren en het plaatsen van code. Hierdoor ben ik meer tutorials gaan kijken en proberen zelf codes in te voeren die ik ken. En dat wordt niet altijd gepakt zoals een console.log. Wat ook eng was is het gebruik van andersman code zoals die van Laurens om data van de Sparql queries te krijgen en te renderen. Hierdoor ontstaat er een niveau verschil tussen begrip en zelf de code schrijven. 

![bad](https://github.com/joanpadolina/frontend-applications/blob/master/wiki-image/nee.png)
Allereerst, Vue is de eerste Framework waar ik mee heb gewerkt en had dus geen verwachting hoe alles zou gaan. Hoewel ik behoorlijk eng vond aangezien mijn Javascript niet helemaal up-to-date was. Maar was ik voornamelijk had met Vue is weten wat ik er mee kan doen. Ik voelde mij vrij in de programma en had het gevoel dat ik alles kon maken. De SparQL inladen en converteren naar JSON volgens Laurens zijn code heeft bij mij al op de tweede dag van frameworks gewerkt en dacht "zo de rest moet niet moeilijk zijn".

**Nou wat had ik het mis!**

Ik wist gewoon niet meer waar ik moest beginnen met VUE. Ik heb de documentatie gelezen en proberen te begrijpen. Ik heb me verdiept in de video uitleg van verschillenden mensen maar ik begreep er te weinig van. Het was echt de raarste weken omdat, ik het gevoel had veel gedaan te hebben maar toch te weinig. Zo liep ik al snel tegen mijn eigen concept aan. 
Na het proberen en bekijken van verschillende tutorials voelt het niet alsof ik wat heb geleerd van VUE. En om eerlijk te zijn heb ik geen idee of ik daadwerkelijk wat heb gedaan. Het is zo raar aangezien ik eigenlijk non-stop mee bezig ben geweest en zelf na lestijden nog heb zitten kijken en proberen. Wellicht denk ik er te moeilijk over na en ben ik mezelf aan het straffen omdat ik mijn einddoel niet heb gehaald of weinig van heb kunnen doen. 

**Voor de volgende keer**

![aa](https://media.giphy.com/media/lNubxCPAPvSUw/giphy.gif)

Ik wil hiervan leren en de volgende keer beter mijn best doen ik begrijpen en lezen van documenten. Werken aan mijn engels in een Pre omdat ik toch het gevoel heb dat door het engels ik minder begrijp dan ik denk. Alle documenten zijn in het engels en moet dit beter begrijpen.

Als tweede verbeterpunt wil ik werken aan mijn Javascript en weer back to Basic. Vanila js is al een paar keer opgenoemd en hierdoor vind ik het toch belangrijk om beter begrip te hebben op frameworks en andere toepassingen. Ik merkte ook dat ik bepaalde dingen niet heb kunnen doen zoals, stijlen, localstorage gebruiken en zelf routen.. Dit vind ik zelf echt jammer en had gehoopt dit te kunnen doen voor de deadline.  

Derde niet opgeven, blijven volhouden. Niet mezelf vergelijken met andere die al voorruit zijn. Mij tijd nemen om echt de Documenten te lezen. Dit is echt een groot struikelblok bij mij. Ik wil te snel erdoor heen gaan en ik merkte met Vue dat het echt niet mogelijk is. Ik ben niet iemand die snel afgeleid is en ik heb ook alle aandacht gehad op mijn framework deze twee weken. Dus wat er tussenin de weken is gebeurd is een raadsel voor mij. 



![god](https://github.com/joanpadolina/frontend-applications/blob/master/wiki-image/goed.png)

**Even wat positiefs**

De eerste paar dagen van Vue was goed, okay en zelf wow zo makkelijk. Ik heb ik no time data in geladen en kunnen uploaden naar mijn statische HTML. Tegen het einde van de week kwam ik erachter hoe je componenten aanmaak en hoe dit kon plaatsen in je pagina. Ik wist niet helemaal hoe je dit in de praktijk zou gebruiken en had het gevoel dat ik gewoon losse divjes aan het maken ben met Vue componenten. 
Maar toch fijn om kennis te mogen maken op de verschillende manieren hoe je data's op een template kan plaatsen. 


## Na de aanvulling

Voor mijn aanvulling heb ik bepaalde elementen niet kunnen krijgen door tijd te kort en vooral door zelf uitpuzzelen hoe het te werk ging. Wat ik wel heb kunnen doen is mijn tijd nemen om de documentaties door te nemen en vooral veel kunnen experimenteren. Ik heb veel foutjes en lang kunnen zitten op problemen en dit zelf verholpen.

Waar ik trots op ben is dat ik uiteindelijk mijn doel heb behaald door de map actief te maken en data's heb kunnen halen met een query code. Dit houd is dat ik de data heb kunnen bewerken tijdens de interacties. Ik heb dit met behulp van d3 kunnen regelen met het filteren van de data. Dus ik ben blij dat ik mijn oude website heb kunnen updaten naar een veel mooier en meer betekenisvolle website. 