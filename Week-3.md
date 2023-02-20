# Maandag 20 februari 2023

### Aantekeningen

### Routes

### Modules

Ik heb de functie in een ander Javascript bestand gezet en die func.js genoemd. Vervolgens had ik die in head van het HTML bestand gezet, maar dat was niet nodig dus ik heb die eruit gehaald.

![image](https://user-images.githubusercontent.com/40611000/220131078-1055bb47-59d7-405c-a621-4f2901e4c08b.png)

***

Eerst had ik alleen de import regel, maar dat werkte niet. Daarna heb ik het kunnen fixen door sommige data te exporteren.

![image](https://user-images.githubusercontent.com/40611000/220130955-493330ef-5498-4910-a9d2-9ea0808ef173.png)

![image](https://user-images.githubusercontent.com/40611000/220131202-6762d3ea-6626-4761-8026-a557c53b3c03.png)

***

### Issues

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
