# Introductie

Vue.js is een "progressive javascript framework" die het maken van website met dynamische data een stuk makkelijker maakt. Doordat het programma "open source" is kan iedereen er gebruik van maken en is het tevens ook het meest lichtste framework die er is.

## eerste ontmoeting 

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
## e x p o r t s 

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
