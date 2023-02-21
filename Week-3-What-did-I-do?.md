# Maandag 20 februari 2023

### Modules

Ik heb de functie in een ander Javascript bestand gezet en die func.js genoemd. Vervolgens had ik die in head van het HTML bestand gezet, maar dat was niet nodig dus ik heb die eruit gehaald.

```HTML
<script type="module" src="./scripts/func.js"></script>
```

***

Eerst had ik alleen de import regel, maar dat werkte niet. Daarna heb ik het kunnen fixen door sommige data te exporteren.

```JS
import { prevnext } from "./func.js";

export let data;
export let counter = 0;
    
export const h2 = document.querySelector('blockquote')
export const p = document.querySelector('figcaption')
```

```JS
import {data} from './js.js'
import {counter} from './js.js'
import {h2} from './js.js'
import {p} from './js.js'
```

***

### Toevoegingen en issues

Ik heb een achtergrond toegevoegd.

```CSS
body{
  background-image: url('../images/bg.png');
  background-repeat: no-repeat;
  background-size: cover;
  height: 90vh;
  overflow: hidden;
}
```

***

Ik heb de h2 en p veranderd naar blockquote en figcaption

```HTML
<h2></h2>
<p></p>

<blockquote></blockquote>
<figcaption></figcaption>
```

***
Vervolgens heb ik de button met de random quote werkend gemaakt met deze code:

```JS
random.addEventListener("click", function() {
    counter = Math.floor(Math.random() * 1642);
    prevnext(data);
});
```

***

Daarnaast heb ik toegevoegd dat bij een auteur die geen naam heeft, Onbekend komt te staan.

Dat heb ik gedaan met de volgende code:

```JS
if (data[counter].author == null){
        p.textContent =  `~ ${'Onbekend'} `;
    }
```

***

Als je bij de laatste quote bent, kan je niet meer verder.

Als je bij de eerste quote bent, kan je niet terug.

Dit heb ik gefixt met deze code:

```JS
function prevnext(data) {
    if (counter > 1642){
        counter = 0;
    }else if (counter < 0){
        counter = 1642;
    }

    const quote = data[counter].text
    const naam = data[counter].author

    h2.textContent = `${quote} `;
    p.textContent =  `~ ${naam} `;
}
```

***

### Hoe ver ben ik nu?

![W3](https://user-images.githubusercontent.com/40611000/220303104-d3b31623-1093-40a0-b9a8-66dc5a2ebade.PNG)

# Dinsdag 21 februari 2023