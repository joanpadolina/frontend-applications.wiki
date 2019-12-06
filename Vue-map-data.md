# Map-view

![Imgur](https://i.imgur.com/6PVJaDY.png)

Voor mijn applicatie wilde ik met behulp van een map de juiste data tonen per continent. Ik begonnen met een `svg` in sketch die ik vervolgens importeert in mijn code-editor.
Hierdoor krijg ik alle paths die er zijn en kan ik per groep een functie aan meegeven.

```html
 <g id="Noord-Amerika" v-on:click="targeted">
```
Elk groep krijg zijn unieke id met een vue instance van `on:click`. `targeted` is een functie in methods:

```js
targeted() {
      // event show id when clicked
      const targetContinent = event.target.id;
      console.log(targetContinent);

      // group results with continentLabel
      let groupContinent = _.chain(this.results)
        .groupBy("continentLabel")
        .map((value, key) => ({
          continentLabel: key,
          items: value
        }))
        .value();

        // filter group on event.id
     groupContinent.filter(data => {
        if (targetContinent === data.continentLabel) {
          console.log(data);
          // trow data to continent in data()
          this.continents = data
        }
      });
    }
```

`event.target` is een javascript code waarmee je terughaalt welke, in dit geval de id, element je terug wilt krijgen. Dit kan ook een value zijn van iets zoals een select option.

`group-by` is een nieuwe code die ik geleerd heb wat vrij simpel te begrijpen is. Hiermee zeg je eigenlijk dat alles wat in de `continentLabel` zit, groepeer alles met de zelfde waardes. Hierdoor heb ik 5 groepen teruggekregen van **Afrika, Amerika, Azië, Eurazië en Oceanië**.

`filter`
Om alleen de data terug te krijgen en dit te tonen in de template heb ik de nieuwe data opgeslagen in `continents`. Waardoor ik dit in de template met een `v-for` kan aanroepen.

Waar ik lang heb lopen puzzelen is dat je specifiek kan loopen in de items. Ik eindige vaak met `results in continents` en probeerde daarna elke item aan te roepen. Werkt dus niet.

```js
v-for="result in continents.items"
```

Zo werkt het wel wat wel logisch is achteraf.

