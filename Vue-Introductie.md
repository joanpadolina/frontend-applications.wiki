# Wat is Vue

Vue is een framework die super lichtgewicht is waardoor je niet veel geheugen nodig gaat hebben om dit te kunnen gebruiken. Met een framework bouw je "snel en gemakkelijk" interfaces voor je gebruikers.
Hoewel het lichtgewicht 100% klopt is het bouwen van een website toch nog een dingetje waar je rekening moet houden. Ik kan wel zien dat wanneer je dit vaker gebruikt de workflow veel sneller gaat zijn.

## Routing

Vue is single-page based. Dat houdt in dat alle updaten en nieuwe pagina's geladen worden op dezelfde website. Het is snel en heeft niet veel geheugen nodig om te onderhouden. Het routen in vue.js gaat iets anders dat ik gewend ben. Vue heeft namelijk easy-fixes dit je kan gebruiken waardoor het een stuk sneller kan gaan.
Voor het routen heb je eigenlijk twee dingen nodig: path en components.

De `components` zijn de pagina die je importeert in de main.js en dit aanroepen per paths die je geeft.

```js
import Vue from 'vue'
import App from './App.vue'
import VueRouter from 'vue-router'
import Data from '@/components/Data'
import Home from '@/components/home'
import Mapview from '@/components/Mapview'
Vue.use(VueRouter);

```

De `path` is wat er verschijnt op de browser link.

```js
const routes = [{
  path: '/data',
  component: Data
},{
  path:'/',
  component:Home
},{
  path:'/map',
  component: Mapview
}
];

const router = new VueRouter({
  routes
})
```
Om deze pagina te renderen roep je in de html, inplaats van de gebruikelijk `<a>` link-tag, de vue `<router-link>` aan en vervolgens de path die je wilt.

```html
<li><router-link to="/">home</router-link></li>
```

Om de data te laten zien heb als laatste de vue `<router-view>` nodig. Dit plaats je in de App.vue (main vue) 

## Components.

Components zijn de pagina's die je inlaad in vue. Dit kan heel kort zijn zoals de nav-bar die je maakt en aanroept. Dit ziet er zo uit:

Dit is de header van mijn pagina.
```html
<template>
  <div class="headercss"> 
  <nav>
    <ul>
      <li><router-link to="/">home</router-link></li>
      <li><router-link to="/map">map-view</router-link></li>
      <li><router-link to="/data">de data</router-link></li>
    </ul>
  </nav>
  </div>
</template>
```

Elk component moet `geexporteerd` worden onder de pagina in de `script-tag`.

```js
export default {
  name: 'Header',
  props:'',
}
```
De `name` is dan wat je later kan toevoegen in de App.vue en roep het vervolgens zo aan in de template: `<Header />`.

