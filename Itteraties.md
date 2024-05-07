## Gewerkte dag 1: 

14/04/24

_Analyseren van opdracht en het opzetten van files, eerste basic code schrijven_

1. Analyse fase
2. Bouw fase
3. Test fase

Op deze eerste dag heb ik voornamelijk onderzoek gedaan naar de nieuwe opdracht die we gaan maken voor OBA. Uiteraard borduur ik verder op mijn eerder gemaakte werk, maar hier hangt wel een staartje aan.


Ik ga de website helemaal opnieuw coderen, met de eerder gegeven stof over progressive enhancement. Ook wil ik onderzoeken hoever het mogelijk is om met ejs een bruikbare template te maken die ook met errors het nog doet. 

[Bron Progressive enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)

### Eerste platte HTML/EJS code

Ik heb geprobeerd na te denken over de core functionalitiy van deze carousel. Uiteindelijk is dit om informatie te vergaren naar de gebruiker. Zonder styling en scripts zou dit eigenlijk gewoon een lijst (`ul`) met linkjes erin moeten zijn.

```ejs
<section>
    <h2>Boeken</h2>
    <ul>
        <% data.forEach(book => { %>
            <% if(book.item_type == "book") { %>
                <li >
                    <div>
                        <a href= "/detail/<%= book.id %>"> <%= book.title %></a>
                    </div>
                </li>  
                <% } %>
                <% }) %> 
            </ul>
</section>
```

_screenshot van geprinte html_

<img width="280" alt="Schermafbeelding 2024-04-14 om 16 53 51" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/724e1173-8093-40e3-bef6-bbd854228035">

### Eerste toevoeging aan de core code

Binnen de carousel moeten er images te zien zijn van de betreffende boeken, ik denk dat het handig is dat deze standaard op display none staat (binnen html) en dan zodra CSS werkt, dat ze pas een display krijgen. Dit omdat de images zonder styling drastisch van grote veranderen, dit is niet werkbaar voor de gebruiker.


_Nieuwe html_

``` html
<section>
    <h2>Boeken</h2>
    <ul>
        <% data.forEach(book => { %>
            <% if(book.item_type == "book") { %>
                <li >
                    <div>
                        <img style="display: none;" src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>" alt="">
                    </div>
                    <div>
                        <a href= "/detail/<%= book.id %>"> <%= book.title %></a>
                    </div>
                </li>  
                <% } %>
                <% }) %> 
            </ul>
</section>

```

### Toevoegen van css classes aan html

Nadat de core functie werkt, is het tijd om aan de slag te gaan met de basis van de styling, hier is de eerste stap om logische namen te bedenken voor de elementen.

```html
<section class="carousel-component">
    <h2>Boeken</h2>
    <ul>
        <% data.forEach(book => { %>
            <% if(book.item_type == "book") { %>
                <li class="card">
                    <div class="card-upper">
                        <img style="display: none;" src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>" alt="">
                    </div>
                    <div class="card-lower">
                        <a href= "/detail/<%= book.id %>"> <%= book.title %></a>
                    </div>
                </li>  
                <% } %>
                <% }) %> 
            </ul>
</section>

```
### Toevoegen van css voor bruikbaarheid

Nu dat de classes staan ben ik begonnen aan het styling gedeelte, pas wanneer css werkt komen de images tevoorschijn. Hierna heb ik een display flex toegevoegd voor het uiterlijk van een carousel. En een overflow scroll voor de juiste werking van de carousel.

Dit is dus echt styling op basis van benodigdheden, en niet wat pleasing is voor de gebruiker. Dit wil ik in de volgende stap helemaal rechtzetten.

```css
.carousel-component{
    & ul{
        display: flex;
        flex: column;
        gap: 16px;
        overflow: scroll;
        scroll-behavior: smooth;
        & .card{

            & .card-upper{
    
                & img{
                    display: block !important;
                    width: 200px;
                }
    
            }
            & .card-lower{
    
            }
        }
    }
}

```

## Gewerkte dag 2: 

15/04/24

_Sprint planning bespreken , ontwerpen van overview pagina/ favorieten button, afbouwen van de carousel component_


1. Analyseren
2. Ontwerpen
3. Bouw fase

### De- Briefing schrijven

[Link naar De-briefing](https://github.com/TomDeeterink1/user-experience-enhanced-website/wiki/De%E2%80%90briefing)

### User story schrijven
[Link naar user story](https://github.com/TomDeeterink1/user-experience-enhanced-website/wiki/User-story)

### Ontwerp van favorieten button

_buttons en states_

<img width="400" alt="Schermafbeelding 2024-04-15 om 15 41 02" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/8f01c237-3c30-426b-a1e9-f26692302a8f">

[Link naar design file](https://www.figma.com/file/w0NcRtMuuRksebFBGmnJp0/desings-sprint-10-OBA?type=design&node-id=0%3A1&mode=design&t=EmGR524W6EPC2Mqw-1)



### Ontwerp van overview pagina
<img width="490" alt="Schermafbeelding 2024-04-15 om 15 50 28" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/5a3299d9-f914-4c36-a188-676680d3eaa2">

Hoewel dit design niet compleet is (de helft is nog mock up, maar dit moet in een latere versie meer tot zijn recht komen

[Link naar design file](https://www.figma.com/file/w0NcRtMuuRksebFBGmnJp0/desings-sprint-10-OBA?type=design&node-id=0%3A1&mode=design&t=EmGR524W6EPC2Mqw-1)


### Volledige css code carousel

Ik heb vandaag ook de carousel zo veel mogelijk af gemaakt, ik heb uitbundige css geschreven en een javascript functie toegevoegd.
Ook heb ik een paar conventies die ik aanhou:

* Ik gebruik niet altijd variablen in kleur en spacings, dit omdat niet overal variablen ondersteund worden.
* Ik gebruik engelse classnames
* Ik gebruik css nesting, ik weet de nadelen hier van. Maar door progressive enhancement is er altijd nog een werkende basis functie.

[Link naar code carousel](https://github.com/TomDeeterink1/user-experience-enhanced-website/blob/main/public/styles/carousel.css)


## Gewerkte dag 3: 

17/04/24

_Bouwen van de detail page, met client js post functie_

2. Bouw fase

Vandaag ben ik vooral aan de slag gegaan met de detail page, deze is nogsteeds hetzelfde als in de vorige sprint. Al heb ik er wel kleine aanpassingen aan gedaan. Hier moet de meeste content ook gewoon goed ingeladen worden zodra js/css niet meer werkt.

Het grootste en meest belangrijke onderdeel dat ik vandaag gemaakt heb is de client js post functie, zo kan een gebruiker altijd nog posten zonder de server. Ook veranderd deze functie wat belangrijke dingen in de button, zodat de gebruiker feedback krijgt.

_hieronder volgt mijn code snippet (deze is nog niet compleet)_

```js
<script>

    const form = document.getElementById("myForm");
    const submitButton = document.getElementById("submitButton");
    form.addEventListener("submit", async function(event) {
        event.preventDefault();
        submitButton.textContent = "Toegevoegd aan lijst ⇲"
        submitButton.style.backgroundColor= "#fff"
        submitButton.style.color= "#FF0000"

        const formData = new FormData(form);
        const itemId = formData.get("carousel");

       
            // Send POST request to server
            const response = await fetch(`/details/${itemId}`, {
                method: 'POST',
                body: formData
                
            });

    });

</script>

```

### clients side schets/breakdown

<img width="400" alt="breakdown" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/343cc23f-7f13-4c5d-9eea-cad8a1f0811d">


### Sitemap
<img width="400" alt="sitemap" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/838bd64d-b3f4-444f-8ed2-e4662c28af5c">


### Links naar design fase sprint 9

[Uml sitemaps](https://github.com/TomDeeterink1/the-web-is-for-everyone-interactive-functionality/wiki/2.-Ontwerpen)


## Gewerkte dag 4: 

22/04/24

_Try out van GSAP_

3. Bouw fase
5. test fase

Vandaag ben ik een deep dive gaan doen in GSAP, en heb hiermee getest en alvast wat animaties gemaakt. Ik vindt het een eenvoudige manier van werken, zeker omdat de animaties natuurlijk al voorgebouwd zijn. Of het ook direct sneller is voor de gebruiker, durf ik niet te zeggen. Wat gebeurd er met de animaties wanneer JS uitstaat? Dit is iets waar ik me wel dingen bij af vroeg.

Wel was het zeker leuk om even te proberen, en ik zal het dit project ook gaan gebruiken om de library verder te onderzoeken.

_eerste GSAP code_
```js
//    carousel animation
   gsap.from('.card', {duration: 1.06, x: '100vw', ease: "sine.out"});

// detail page animation
const timeline = gsap.timeline()
    timeline.from('.detail--text-image' , { duration: 1.06, x: '-110vw'})
    timeline.from('.fav-carousel' , {duration:0.9 , x:'-50vw' ,ease: "sine.out" })

```
## Gewerkte dag 5: 

24/04/24

_Test met lighthouse : image testing_

### Lighthouse test

5. test fase

**Initiële test:**

<img width="250" alt="Schermafbeelding 2024-04-24 om 10 20 35" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/65bcab2d-f47d-406d-a169-7de48726f87a">

<img width="250" alt="Schermafbeelding 2024-04-24 om 10 23 09" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/d21f530f-425c-41b0-8dd2-9b4614697694">

In de eerste test krijg ik gelijk een score van 100, terwijl er een hoop kb's te besparen zijn met next gen formats.

**Aanpassingen:** 

_before_

```html
<img style="display: none;" src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>" alt="<%= book.title %>">

```

_after_

```html
<picture>
     <source srcset="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>&format=webp" type="image/webp">
     <img style="display: none;" src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>" alt="<%= book.title %>">
</picture>

```


**Test na aanpassing:**

<img width="300" alt="Schermafbeelding 2024-04-24 om 10 41 23" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/d1ffb291-8b8f-4f9b-840f-ecfec3620fda">

De images worden nu ingeladen als WEBP images, dit scheelt zon 5000kb.


***


### Overview page

_Inbouwen van overview page_

3. bouw fase

Ook heb ik de overview-page in de site gezet, met een interessante server code:

```js
// Maak een GET route voor de family overview
app.get('/account-overview/', function (request, response) {
  fetchJson(`https://fdnd-agency.directus.app/items/oba_profile`)
        .then((items) => {
            response.render('account-overview', { items: items.data ,  selectedItem: items.data , favorieten: favorieten});
        })
  
})

// POST route 
app.post('/account-overview/', function (request, response) {
  const itemId = request.body.carousel; // De ID van de geselecteerde persoon ophalen vanuit het formulier
  fetchJson(`https://fdnd-agency.directus.app/items/oba_profile/${itemId}`)
      .then((item) => {
          fetchJson(`https://fdnd-agency.directus.app/items/oba_profile`) // Fetch alle items opnieuw
          .then((items) => {
              response.render('account-overview', { 
                  items: items.data,
                  selectedItem: item.data, // De geselecteerde persoon data doorsturen naar de sjabloon
                  favorieten: favorieten
              });
          })
      })
});

```

## Gewerkte dag 6: 

29/04/24

_client side scripting_

Op deze dag heb ik ervoor gezorgt dat mijn client side post werkt, verder heb ik nog kleine aanpassingen gedaan aan de website zelf.

```js
<script>
    const form = document.getElementById("myForm");
    const submitButton = document.getElementById("submitButton");
    const favCarousel = document.getElementById("fav-carousel");

    form.addEventListener("submit", async function(event) {
        event.preventDefault();
        submitButton.textContent = "Toegevoegd aan lijst ⇲";
        submitButton.style.backgroundColor = "#fff";
        submitButton.style.color = "#FF0000";

        const formData = new FormData(form);
        const itemId = formData.get("carousel");

        try {
            
            const currentdata = window.location.pathname.split('/').pop();

            const response = await fetch(`https://fdnd-agency.directus.app/items/oba_item/` + currentdata )

            const itemData =  await response.json();

           const newItemHTML = `
                <li id="clientcard" class="card">
                    <div class="card-upper">
                        <img src="https://fdnd-agency.directus.app/assets/<%= itemData.afbeelding %>" alt="">
                    </div>
                    <div class="card-lower">
                        <a href="<%= itemData.Id %>"> <%= itemData.title %> </a>
                    </div>
                </li>
            `;

            console.log(newItemHTML)

            favCarousel.innerHTML += newItemHTML


        } catch (error) {
            console.error('There was a problem with the fetch operation:', error);
        }
    });
</script>


```

## Gewerkte dag 7: 
6/05/24

_Intergreren van website, en testen_

4. Intergratie fase
5. test fase

### Browser test

### Device test

### Lighthouse test
