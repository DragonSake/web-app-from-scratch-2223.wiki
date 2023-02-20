# Maandag 13 februari 2023

## Uitleg opdracht Single Page App

Design en bouw een Single Page Web App gebasseerd op een User Story

***

### Aantekeningen
Promise
Pending, accepted, rejected

Request
Open, onload, onerror, send

Onload callback functie

***

### Gekozen User Story

As a student Digital Design, I want to look at inspiring web design quotes, to get some fresh energy when I'm down while working on crazy deadlines. [FDND Web Design Quotes API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/fdnd-quotes.md)

***

### Moodboard

![Quote moodboard](https://user-images.githubusercontent.com/40611000/218709568-a2c09d62-ed1b-43a3-85ff-13fcd29b8b74.jpg)

### Schetsen

![Schetsen](https://user-images.githubusercontent.com/40611000/220144033-46ce1f8f-1276-4461-bf98-ad0c5845d8ab.PNG)

***

### API

1. https://forum.freecodecamp.org/t/free-api-inspirational-quotes-json-with-code-examples/311373
https://type.fit/api/quotes (gebruikte API)

2. https://quote.api.fdnd.nl/v1/quote (niet meer gebruikt wegens fouten in de tekst)

3. https://quotes.fdnd.nl/api/v1/quotes (niet meer gebruikt wegens CORS)

***

# Dinsdag 21 februari 2023

***

### Aantekeningen college

UI stack
* Blank state
* Loading state
* Partial state
* Error state
* Ideal state

***

### Ideal state

De ideale staat, waar alles werkt naar behoren.

### Empty state

De eerste keer dat een gebruiker op je website komt. (Als je je voorkeuren nog niet hebt doorgegeven.)
* Lege wish list

Wanneer een gebruiker data van een scherm haalt.
* Inbox zero

Wanneer je niets kan aantonen bij een zoekactie/filter/sorteerfunctie.

### Error state

Wanneer er iets fout gaat. Missing data.


### Partial state

Progressie. Verkomen van dat users iets niet meer gebruiken. Keep them hooked.
* Checkboxen deelt ingevuld, een deel niet (nog 2x iets doen, dan krijg je iets).

Wanneer er nog geen data te zien is.
* Een album met previews maar er zitten nog geen foto's in. (Dus dan zie je grijze vlakken.)

### Loading state

Situatie waar de data nog gefetcht moet worden. Of geen internet connectie.

***

### Schetsen

![States](https://user-images.githubusercontent.com/40611000/220144080-e4b767f9-7fc5-4266-8d74-fa7ea998d950.PNG)

# Vrijdag 17 februari 2023

Feedback:
* Kijk naar de juiste manier om quotes te plaatsen. (https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote)
* Var data, var counter = 0; (het is hier beter om let te gebruiken)
* Als je bij de laatste quote bent, kan je niet meer verder.
* Als je bij de eerste quote bent, kan je niet terug.
* Let op px, maak het responsive.

### Hoe ziet het er tot nu toe uit

![W2](https://user-images.githubusercontent.com/40611000/220149880-b54e68e8-a049-43d8-acce-4a8cf34e17a8.PNG)
