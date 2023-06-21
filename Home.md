## Analyseren

### Bedrijf
De Correspondent is een van de snelstgroeiende journalistieke platforms van Nederland. Met meer dan 70.000 leden staat De Correspondent voor een nieuw soort journalistiek die niet meegaat in mediahypes, maar diepgravende verhalen maakt die helpen de wereld beter te begrijpen.

Correspondenten voorzien het nieuws van context en gaan voorbij aan de waan van de dag. Zij schrijven, met hulp van de expertise van leden, over de grote thema’s van deze tijd. Van klimaatverandering tot de toekomst van de zorg en van migratie tot modern verzet.

### Briefing
Samen met Duneya, Ivar en Stefan was ik naar de opdrachtgever gegaan. Daar werden we vriendelijk ontvangen door Peter. We gingen zitten in de zonnekamer. Omda de zon fel op de ruimte schijnt was het heel warm dus de naam was ook heel toepasselijk die dag. 

We hebben de kans gekregen om een aantal vragen te stellen over de opdracht en het product dat we moeten maken. Daarna hebben we ellemaal een [debriefing ](https://github.com/Knetters/proof-of-concept/wiki/debriefing)gemaakt en één daarvan opgestuurd.

![image](https://github.com/Knetters/proof-of-concept/assets/60781257/e6956793-7ba2-4932-ae53-0bf2e5ff0b53)

Hier is te zien dat we elkaars debriefing bekeken hadden. We besloten de debriefing van Stefan op te sturen. Dit was de reactie van Peter.

```
Hey team,

Dank voor de debrief. Deze komt overeen met wat we gister middag besproken hebben.
Ik neem aan dat jullie via Krijn inmiddels toegang hebben tot De Correspondent. Zo niet, laat me dat dan weten.

Groeten,

Peter
```
### Brainstormen

## Ontwerpen
### Week 1
In Figma ben ik op dag één gelijk al gaan ontwerpen. Van Pintrest heb ik was inspiratie materiaal gevonden en doordat we de huidige app van de Correspondent al konden gebruiken heb ik ook veel informatie kunnen toevoegen in mijn ontwerp.

Zo heb ik het ontworpen. Ik ben nog niet helemaal zeker over de progressbar onder de speelbare podcasts.

![figma](https://github.com/Knetters/proof-of-concept/assets/60781257/49fc5f88-0e6d-49e4-a606-4a8cb8a0a68f)

### Week 2
![IMG_6533](https://github.com/Knetters/proof-of-concept/assets/60781257/aaae2e41-dd61-4ae2-a75f-213489ca7ac6)

![IMG_6534](https://github.com/Knetters/proof-of-concept/assets/60781257/6d97ed58-e81f-4d9e-8593-ad01312e8c65)

## Bouwen
### Week 1
In de eerste week wilde ik een skelet staande hebben. Nadat ik wat figma ontwerpen gemaakt heb ben ik met de html, css en javascript begonnen. In de plaats van afbeeldingen voor de podcasts heb ik een background-color gemaakt. Met een duidelijk aangegeven hoogte en breedte zorgt dit ook nog eens voor betere preformance omdat de pagina niet verspringt wanneer de afbeeldingen inladen.

Ik heb aan de serverkant wat nieuws geprobeerd. Ik wilde mijn title van de website met elke pagina veranderen. Omdat mijn head in een partial stond moest ik dit vanuit de server en ejs veranderen.
```javascript
// Create a route for the index page
app.get('/', (request, response) => {
  const message = "De Correspondent - Podcasts";

  // Fetch the data from the url
  fetchJson(collectionsJson).then((data) => {
		response.render("index", {...data, message});
	});
});

// EJS
<title><%= message %></title>
```
Vanuit de server stuur ik een veriable "message" mee. Dit wordt door EJS weer opgepakt en zo kan je via elke route een ander bericht meegeven. Dit kan je dus ook voor headings, logo enz doen.

Ook iets nieuws voor mij is de darkmode optie. De applicatie leest vanuit de systeeminstellingen van je apparaat af of je dark of lightmode gebruikt. Doormiddel van deze javascript code heb ik dit mogenlijk gemaakt:
```javascript
// Dark and light mode logic
const prefersDarkMode = window.matchMedia('(prefers-color-scheme: dark)');

function toggleDarkMode(e) {
  const html = document.querySelector('html');
  if (e.matches) {
    html.classList.add('dark-mode');
    html.classList.remove('light-mode');
  } else {
    html.classList.add('light-mode');
    html.classList.remove('dark-mode');
  }
}

toggleDarkMode(prefersDarkMode);
prefersDarkMode.addListener(toggleDarkMode);

// Add event listener to the back button
document.querySelector('.back-button').addEventListener('click', function() {
  // Go back to the previous page
  window.history.back();
});
```

#### Data
Ik heb de data ingeladen via de aangeleverde JSON bestanden. De data werkt nog niet volledig omdat we te maken hebben met meerdere relaties binnen meerdere JSON bestanden. Ik kan echter wel alle titels inladen en doormiddel van een slug kan ik de juiste "detail" pagina voor een podcast in EJS genereren. 

Zo haal ik de data op:
```javascript
const collectionsJson = "https://raw.githubusercontent.com/Knetters/proof-of-concept/main/public/dataFiles/collections.json"

// Fetch the data from the url
fetchJson(collectionsJson).then((data) => {
  response.render("index", {...data, message});
});
```
En doormiddel van `<a id="<%= collection.attributes.slug %>" href="/collection/<%= collection.attributes.slug %>" class="horizontal-flex-item">` kan ik aan de serverkand de url zo generen met de juiste data:
```javascript
// Create a route for the collection page
app.get('/collection/:slug', (request, response) => {
  const slug = request.params.slug;

  // Fetch the data from the URL
  fetchJson(collectionsJson).then((data) => {
    // Access the 'data' property of the object
    const collections = data.data;

    // Find the item with the corresponding slug
    const item = collections.find(collection => collection.attributes.slug === slug);

    const message = "De Correspondent - Collection name";
    if (item) {
      response.render('collection', { ...data, item, message });
    }
  });
});
```

Ik heb met mijn groepje gedeeld hoe dit werkt
![image](https://github.com/Knetters/proof-of-concept/assets/60781257/cd227172-c3cf-4bdd-9fb2-55bef2835ca8)

### Week 2
Ik ben bezig geweest met het inladen van de images en het verbinden met de data. Ik wilde graag de juiste afleveringen uit de juiste collectie inladen doormiddel van een slug en een id. 

Hier is te zien hoe de collection page (wat al een detail van de index page is) wordt ingeladen en hoe de data verstuurd wordt.
```javascript
// Create a route for the collection page
app.get('/collection/:slug', (request, response) => {
  const slug = request.params.slug;

  fetchJson(collectionsJson).then((data) => {
    const collections = data.data;
    const item = collections.find(collection => collection.attributes.slug === slug);

    if (item) {
      const itemId = item.id;
      const itemJsonUrl = `https://raw.githubusercontent.com/Knetters/proof-of-concept/main/public/dataFiles/collection/${itemId}.json`;

      fetchJson(itemJsonUrl).then((itemData) => {
        // Fetch main visuals and image files
        var mainVisuals = {};
        var imageFiles = {};

        data.included.forEach(element => {
          if (element.type === 'MainVisual') {
            mainVisuals[element.id] = element.relationships.image.data.id;
          } else if (element.type === 'ImageFile') {
            imageFiles[element.id] = element.attributes.sourceSet;
          }
        });

        const message = "De Correspondent - " + item.attributes.title;
        response.render('collection', { ...data, item, itemData, message, mainVisuals, imageFiles });
      });
    }
  });
});
```
De afbeeldingen worden op deze manier ingeleverd.
```javascript
<img class="recommended-podcast-image-cover" srcset="/public/<%= imageFiles[mainVisuals[item.relationships.mainVisual.data.id]] %>" alt="">
```

Ik wilde graag een willekeurige collectie als uitgelichte collectie gebruiken. Elke keer als de pagina herstart moet er een andere collectie verschijnen. Ik genereer een willekeurig nummer en dat koppel ik aan een variable. Dit variable stuur ik mee in de data en zo wordt er elke keer een willekeurig item aangegeven. 

```javascript
<% var randomNumber = Math.floor(Math.random() * 20); %>

  <% if (data && data.length) { %>
    <!-- Horizontal podcast item for the first element -->
    <div class="recommended-podcast-container bottom-margin">
      <a id="<%= data[randomNumber].attributes.slug %>" href="/collection/<%= data[randomNumber].attributes.slug %>">
        <div class="recommended-podcast">
          <img class="recommended-podcast-image-cover" srcset="/public/<%= imageFiles[mainVisuals[data[randomNumber].relationships.mainVisual.data.id]] %>" alt="">
        </div>
        <p class="recommended-podcast-title"><%= data[randomNumber].attributes.title %></p>
        <p class="auteur">Naam auteur</p>
      </a>
    </div>
  <% } else { %>
    <p class="error">Error loading podcasts</p>
<% } %>
```

### Week 3
Ik wilde de laatste week gebruiken voor de laatste detail pagina. Ik wilde een draaiende muziekplaat maken voor de podcast die afgespeeld werdt. Ik heb dit in het begin in een losse pagina gemaakt maar later heb ik dit in de collectie pagina neergezet zodat ik beter uitkom met de data die ik mee stuur. Met JavaScript verberg ik de muziekplaat en haal ik hem tevoorschijn wanneer de gebruiker op een sound klikt.

Met simpele JavaScript zorg ik er voor dat alles werkt.
```javascript
const soundPopUp = document.getElementById("sound-pop-up");
const soundList = document.getElementById("sound-list");
const windowBack = document.getElementById("windowBack");

if (soundList) {
  const podcastTitles = document.querySelectorAll(".playable-podcast-title");
  podcastTitles.forEach((title) => {
    title.addEventListener("click", soundDetails);
  });

  function soundDetails() {
    soundPopUp.classList.toggle("move-down");
    soundList.classList.toggle("move-left");
    window.location.href = "#sound";

    windowBack.innerHTML = `<button onclick="revert()" id="back-button" class="back-button"><i class="fa fa-chevron-left" aria-hidden="true"></i></button>Terug naar collectie`;
  }
}
```

Ik laat de muziekplaat draaien doormiddel van een combinatie van JavaScript en CSS. Hier is te zien hoe dat werkt. Ik toggle een CSS class met een onlick funcite.
```javascript
const selectedPodcast = document.getElementById("selected-podcast");
const needle = document.getElementById("needle");
const buttonContent = document.getElementById("button-content");

let isPlaying1 = false;

if(selectedPodcast){
  document.getElementById("white-play-button").addEventListener("click", rotateToggle);

  function rotateToggle() {
    selectedPodcast.classList.toggle("rotate");
    needle.classList.toggle("needle-rotate");

    if (isPlaying1) {
      buttonContent.innerHTML = `<i class="btn-side-margin fa fa-play" aria-hidden="true"></i> Afspelen`;
    } else {
      buttonContent.innerHTML = `<i class="btn-side-margin fa fa-pause" aria-hidden="true"></i> Pauzeren`;
    }

    isPlaying1 = !isPlaying1;
  }
}
```
En in CSS heb ik een keyframe wat de plaat laat draaien.
```css
.rotate {
    animation: rotate 2s linear infinite;
}

@keyframes rotate {
    100% {transform: rotate(360deg);}  
}
```
## Testen
Omdat ik de web-app voor mobiele toestellen bouwde heb ik veel op mijn telefoon getest. De responsive mode in de browser werkt wel maar is niet altijd even accuraat. Ik ben er achter gekomen dat je veel van de browser op je telefoon kan verbergen. Dit is handig als het een web-app is en geen website.

## Integreren
Met GitHub kan ik mijn bestanden online bewaren. Omdat ik thuis via een ander apparaat werk is dit heel handig. Met railway kan ik mijn GitHub repo publiceren en er een live voorbeeld van maken. Zo kan je node.js in een serveromgeving draaien.