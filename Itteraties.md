## Gewerkte dag 1: 

_Analyseren van opdracht en het opzetten van files_

1. Analyse fase
2. Bouw fase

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

<img width="491" alt="Schermafbeelding 2024-04-14 om 16 53 51" src="https://github.com/TomDeeterink1/user-experience-enhanced-website/assets/144009665/724e1173-8093-40e3-bef6-bbd854228035">
