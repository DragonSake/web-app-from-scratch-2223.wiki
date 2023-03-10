# Maandag 6 maart 2023

Ik heb de search gestyled, loading/error state toegevoegd en de array met quotes gefilterd.

Dit returned nu een nieuwe array met quotes die maar 99 karakters hebben.

![l](https://user-images.githubusercontent.com/40611000/224281415-a1722970-1e22-425f-b7f8-4764c16f3fb6.PNG)

```JS
export async function fetchData (){
    const url = "https://type.fit/api/quotes/"

    await fetch(url)

    .then(response => {
        if (!response.ok) {
          throw new Error('404 API NOT FOUND');
        }
        return response.json();
    })

    .then(val => {
        showLoading();
        // setTimeout(function() {
        // }, 200);
        let data = val.filter(quote => quote.text.length < 100);
        data = fixNullAuthor(data);

        prevnext(data);
        lijstje(data);

        hideLoading();
    })

    .catch(error => {
        console.log(error)
        blockquote.textContent = '404 QUOTE NOT FOUND';
        const h2 = document.querySelector('h2')
        h2.textContent = 'NO OTHER QUOTES FOUND';
        hideLoading();
    // is er iets mis met de data ja of nee
        });
}      
```

```JS
function showLoading() {
    document.getElementById("loading").style.display = "block";
  }
```

```JS
function hideLoading() {
    document.getElementById("loading").style.display = "none";
  }
```

***

Daarnaast heb ik gefixt dat alle authors met de naam null worden vervangen door onbekend.

```JS
function fixNullAuthor(onbekend){
    return onbekend.map(val => {
        if (val.author == null){
            val.author = 'Onbekend';
        }
        return val;
    })
}
```

***

Met deze functie zet ik door middel van een loop, 5 quotes onder elkaar. 

```JS
function lijstje(data){
    const section = document.querySelector('#quoten')

for (let i = 1; i < 6; i++) {
    var counter = Math.floor(Math.random() * data.length - 1);
    const quote = data[counter].text
    const naam = data[counter].author

    const li = document.createElement('li');
    li.innerHTML = `
        <h2>${quote}</h2>
        <p>~${naam}</p>
    `;
    section.appendChild(li);
  }
}
```

***

### Hoe ziet het er nu uit?

![Webw5](https://user-images.githubusercontent.com/40611000/224275146-19f5494b-ad0f-4e8e-8621-42406bd54646.PNG)

***

Bron loading image:

https://www.google.com/search?q=loading+gif&tbm=isch&ved=2ahUKEwiv_5rdtcn9AhVf7rsIHUIjCVoQ2-cCegQIABAA&oq=loading+gif&gs_lcp=CgNpbWcQAzIFCAAQgAQyBQgAEIAEMgUIABCABDIFCAAQgAQyBQgAEIAEMgUIABCABDIFCAAQgAQyBAgAEB4yBAgAEB4yBAgAEB46BAgjECc6BAgAEENQmQRYxQdg1whoAHAAeACAAWGIAcYCkgEBNZgBAKABAaoBC2d3cy13aXotaW1nwAEB&sclient=img&ei=ZPgGZK-9C9_c7_UPwsak0AU&bih=691&biw=1463#imgrc=L6frLyk-WNG0ZM