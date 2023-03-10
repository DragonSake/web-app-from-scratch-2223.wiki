# Maandag 27 februari - zondag 5 maart 2023

Ik heb geprobeerd om een typewriter toe te voegen

```JS
function prevnext(data) {
    if (counter > 1642){
        counter = 0;
    }else if (counter < 0){
        counter = 1642;
    // }else if (i < txt.length) {
    //     txt = h2;
    //     document.getElementById("typewriter").innerHTML += h2.charAt(i);
    //     i++;
    //     setTimeout(typeWriter, speed);
```

***

Ik heb geprobeerd om een routie toe te voegen

```JS
function handleRoutes() {
 routie({ '': () => {
 fetchData();
},
'details/:author': (author) => {
artData(author);
}})
}

handleRoutes();
```

***

### Activity diagram

![image](https://user-images.githubusercontent.com/40611000/224288144-e2d6dc5e-4475-4087-858c-8dc4adc65e94.png)

***

Ik heb een section toegevoegd met daarin een input om te searchen.

Ik wil nog een list met quotes laten zien in het rechter kolom. (Als een soort see more).

Daaraan wil ik nog een loading state aan toevoegen.

![Webw4](https://user-images.githubusercontent.com/40611000/224272170-430b17ec-cd07-45e4-938f-dcff7d65f898.PNG)
