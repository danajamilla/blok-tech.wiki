# Templating 💡

Waarom moeilijk doen, als het ook makkelijk kan? Met een Template Engine is oneindig veel HTML pagina's schrijven verleden tijd. Je kunt hiermee bijvoorbeeld eenmaal een header coderen en deze in elke pagina implanteren. Het is een software waar je templates met een datamodel kunt combineren en zo resultaat documenten kunt produceren. 

<img width="208" alt="image" src="https://user-images.githubusercontent.com/94362031/158064863-dbc82e71-4b72-4f63-9f3c-be698a2b5cdf.png">

## EJS ✨
EJS is een van de vele soorten Template Engines waarmee je HTML pagina's kunt genereren met simpele JavaScript.

## Een aantal voordelen 💡
* Gemakkelijk EJS-fouten debuggen
* Eenvoudige sjabloontags: <% %>
* Snelle compilatie en weergave
* Zowel server-JS als browserondersteuning

Gezien de voordelen heb ik zelf gebruik gemaakt van EJS. Ik heb allereerst een header.ejs aangemaakt, omdat ik mijn header op elke pagina hetzelfde wil. Hierin heb ik in dit geval alleen een logo gezet en een kleur gegeven met css. Ook heb ik een footer.ejs gemaakt, deze moet uiteraard ook op elke pagina hetzelfde. Mijn footer.ejs ziet er als volgt uit:

<img width="847" alt="image" src="https://user-images.githubusercontent.com/94362031/158358157-072fd2ad-1da3-4d03-8a16-a36c0a6d6167.png">

Nadat ik deze twee standaard bestanden heb gemaakt, ben ik begonnen met mijn pagina's. Ik heb 4 pagina's:
* index.js
* matchpagina.ejs
* weather.ejs
* chatpagina.ejs

In deze pagina's heb ik een klein stukje code geplakt die er voor zorgt dat de header.ejs en footer.ejs gekoppeld worden. 
`    <%- include('partials/header.ejs') %>`

Al met al scheelde het gebruik van ejs mij veel tijd op het continu typen van de header en footer in elke pagina. Erg handig dus!

## Bronnen 💧
* https://en.wikipedia.org/wiki/Template_processor
* https://ejs.co/
