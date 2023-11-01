## Analyseren

Tijdens de analysefase hebben we als team uitgebreid overlegd om de opdracht met onze leraar Koop te bespreken. Na de briefing hebben we gezamenlijk een debriefing gehouden om ervoor te zorgen dat we alle aspecten van de opdracht goed begrepen.

**Debriefing**

Ulti.TV is een Ultimate Frisbee Entertainment TV Network en heeft als doel de sport ultimate frisbee aan mensen over de hele wereld te presenteren. Dit doen ze door wedstrijden en toernooien uit te zenden op hun YouTube-kanaal.

Het team bestaat uit freelancers uit verschillende landen die de sport zelf hebben gespeeld of nog spelen.

Ultimate Frisbee is een teamsport met drie verschillende divisies: heren, dames en gemengd. Ultimate Frisbee wordt gespeeld door twee teams van zeven spelers op een veld van 100 bij 37 meter. Aan beide zijden van het veld is een "end zone" van 18 meter diep, vergelijkbaar met American football en rugby. Het doel van het spel is om zoveel mogelijk punten te scoren.

Ulti.tv wil een systeem waarin ze live wedstrijdgegevens kunnen bekijken en toevoegen en daarop kunnen reageren. Er moeten minstens twee pagina's zijn: een pagina met alle gegevens zichtbaar op het scherm en een pagina waar een andere persoon live gegevens kan toevoegen. De pagina voor het toevoegen van gegevens moet gemakkelijk te gebruiken zijn op een tablet.

Voor UltiTV gaan we twee bestaande websites samenvoegen tot één. Dit betekent dat alle gegevens, inclusief statistieken per team, duidelijk moeten worden weergegeven. Achtergrondinformatie over elke individuele speler moet ook beschikbaar zijn. Bovendien moet de website voldoende kleurcontrast hebben vanwege de tijd en locatie van een wedstrijd en moet de snelst mogelijke laadtijd hebben.

**Taakverdeling**

- Luuk en Siem zijn verantwoordelijk voor het technische gedeelte.
- Ralph en Rosa werken aan styling en ontwerpen.
- Sascha fungeert als de vliegende keep, omdat hij kennis heeft van zowel technische als ontwerpaspecten.

Om deze taakverdeling te ondersteunen, hebben we gezamenlijk een [teamcanvas](https://github.com/luukbrauckmann/fdnd-s14-l1/wiki/analysis#team-canvas) ingevuld, dat online gedocumenteerd is in Luuk's wiki. Dit document biedt een overzicht van onze individuele rollen, verantwoordelijkheden en de algemene aanpak van ons team om de opdracht aan te pakken.

**Het werken en leren met mijn teamgenoten**

Het ontwerpen van een web-app, vooral op het gebied van UI/UX-elementen, is een aspect waar ik veel plezier aan beleef. Mijn vermogen om een consistent ontwerp te creëren en dit aan anderen te presenteren voor feedback is iets waar ik trots op ben. Het proces van het delen van mijn werk met anderen helpt me niet alleen om mijn eigen capaciteiten te begrijpen, maar ook om het perspectief van anderen te waarderen.

Hoewel ik merk dat mijn kracht ligt in het ontwerpaspect, ben ik me bewust van mijn beperkingen op het technische van frontend-ontwikkeling. Echter, dit project biedt een geweldige kans om te groeien, omdat ik samenwerk met teamleden zoals Luuk en Siem. Het feit dat zij bereid zijn om hun kennis te delen en mij te begeleiden in het fetchen en verwerken van data met Supabase is voor mij van waarde. Zo hebben ze mij uitgelegd hoe ze de data hebben opgehaald voor de pagina's waar ik mee aan het werk was. _Zie hieronder de code hiervoor:_

```js

import { supabase } from "$lib";

export async function load() {
  const { data } = await supabase.from('teams').select('*, country (*)');
  return { teams: data };
}


```

Wat het technische aspect betreft, ben ik betrokken bij het gebruik van een ander platform genaamd Supabase. Deze samenwerking biedt mij de kans om mijn vaardigheden op het technische gebied van frontend-ontwikkeling te verbeteren. Ik waardeer de mogelijkheid om te leren van mijn collega's en ben enthousiast over de vooruitgang die ik maak in mijn begrip van het fetchen en verwerken van data. Het feit dat ik met een team werk dat mijn groei ondersteunt en dat we gebruik maken van geavanceerde platforms zoals Supabase, draagt bij aan een positieve leeromgeving. Ik ben ervan overtuigd dat deze ervaringen mij niet alleen zullen helpen om mijn eigen capaciteiten verder te ontwikkelen, maar ook om mijn beperkingen te overwinnen door samen te werken en te leren van anderen in het team.


## Ontwerpen

In de ontwerpfase hebben Ralph en ik thuis gewerkt via Teams aan het ontwerp van de **UltiTV - Commentary Tool**. 
Als team zijn we begonnen met het schetsen van een wireflow, die we vervolgens digitaal hebben uitgewerkt in Figma. Het ontwerpproces hebben Ralph en ik voortgezet in Figma, waarbij we nauwlettend hebben gelet op de wensen van de opdrachtgever. Je kunt het ontwerp [hier bekijken](https://www.figma.com/file/581W2voE0PnPJDwHyALyyF/UltiTV---Commentary-Tool-Design?type=design&node-id=0%3A1&mode=design&t=Cqr9wPP6aHsowCCG-1).

Onze eerste focus lag op het creëren van een toernooi, waarbij we ons al snel realiseerden dat het noodzakelijk was om ook spelers en teams te kunnen aanmaken. Deze functionaliteiten hebben we vervolgens uitvoerig ontworpen. Na deze fase hebben we een stand-up gehouden met het team om de flow van het ontwerp uit te leggen. Het team was enthousiast over het design en stemde in met onze benadering. 

_Bekijk hieronder de flow van ons ontwerp:_

<img width="700" alt="Schermafbeelding 2023-09-28 om 13 48 30" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/96645556-3d5c-473b-81ba-fd47076bb022">


---

Hierna hebben Ralph en ik de aandacht gericht op het uitwerken van het dashboard voor een wedstrijd. Hierbij hebben we gekeken naar het aantal spelers, de puntentelling, de teams die tegen elkaar spelen en een scoreboard. 

_Bekijk hieronder het design van het dashboard:_

<img width="700" alt="Schermafbeelding 2023-09-28 om 13 49 28" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/72be5fca-cc95-4b59-8561-17e68274b9f2">


---

Vervolgens hebben we nagedacht over een gebruiksvriendelijke manier om punten toe te voegen. Onze opdrachtgevers deden dit alles op één scherm, maar we besloten een aparte weergave te maken. Dit maakt het eenvoudiger en sneller om punten toe te wijzen aan teams. 

_Bekijk hieronder het design van het toevoegen van een punt:_

<img width="700" alt="Schermafbeelding 2023-09-28 om 13 49 59" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/f8cf1528-bbf3-410b-9010-f8525e04e72d">


## Bouwen

**De keuze van Supabase**

Voor de ontwikkeling van onze web-app hebben we eerst onderzocht op welk platform we onze data zouden ophalen. Na overleg met Justus en Joost zijn we tot de conclusie gekomen dat Supabase de beste keuze is. Ik heb advies ingewonnen bij hen om te beoordelen of het verstandig was om dit platform te gebruiken, gezien het nieuw voor ons was. Ons knelpunt was het bouwen van een realtime functie. Het voordeel van Supabase ten opzichte van Hygraph is dat Supabase deze functie al in hun platform aanbiedt. Hierdoor waren Justus en Joost het ermee eens om Supabase te gebruiken. Gelukkig heeft mijn teamgenoot Luuk ook kennis van zaken, en daarom zijn we begonnen met het gebruik van Supabase.

**Voortgangsbewaking en Teamcommunicatie**

Gedurende onze samenwerking heb ik nauwlettend de voortgang bewaakt door onze teamleden regelmatig op de hoogte te stellen van onze activiteiten. In het onderstaande gesprek zie je dat ik zorgvuldig de aanpassingen van Sasha heb beoordeeld en positief heb gereageerd op het resultaat. Sasha deelde zijn werkzaamheden, waarop ik benadrukte dat het belangrijk was om dit gedocumenteerd in onze gezamenlijke wiki op te nemen.

<img width="600" alt="image" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/81fccc93-bfee-4deb-8a93-f3292f98a795">

<img width="600" alt="image" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/6cfa84a2-4507-4412-886a-60f272a4c4ce">


Tijdens het project heb ik regelmatig geïnformeerd naar onze stand van zaken, bijvoorbeeld door te vragen hoe ver we waren met het verzamelen van data. Daarnaast heb ik mijn teamleden voorzien van zowel positieve feedback als constructieve suggesties. In dit specifieke geval heb ik Luuk laten weten dat ik zijn inzet waardeerde en dat het resultaat er goed uitzag.

<img width="600" alt="image" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/8aeb5d47-6ed7-426a-a112-385c2bad0c27">

<img width="600" alt="image" src="https://github.com/rosahoffer/lose-your-head-the-client-case/assets/112861375/96cdf7fc-cb2b-4f5f-8d90-9a631f41b0c0">



## Integreren


## Testen

**Sprint-review met de opdrachtgever**

Op woensdag 11 oktober 2023 hebben mijn team en ik een sprint review gehouden met onze opdrachtgever, Milan. We begonnen de sessie door ons ontwerp te presenteren, waarbij we de logica achter het scoreboard en de "Add Point"-functionaliteit uiteenzetten. Milan toonde waardering voor het aspect van ons design en prees het feit dat we elementen van de vorige twee projecten van andere teams hebben geïntegreerd. Dit positieve feedbackpunt stimuleerde ons team.

Na deze inleiding namen we Milan mee door wat we tot nu toe hadden gebouwd. Hij erkende dat we op de goede weg waren en deelde enkele opmerkingen. Terugkerend naar het ontwerp van het scoreboard en de "Add Point"-pagina, benadrukte Milan dat minimaal 25 spelers in één oogopslag zichtbaar moeten zijn, terwijl wij er op dat moment 20 hadden. Na enig beraad met Milan zijn we tot de conclusie gekomen dat een mogelijke oplossing zou kunnen zijn om een "active" status toe te voegen aan spelers die op dat moment daadwerkelijk aan het spelen zijn. Op deze manier worden deze 7 spelers geaccentueerd en bovenaan de lijst weergegeven. Hoewel dit als een "Could Have" wordt beschouwd, zijn zowel het team als Milan enthousiast over dit idee.

Daarnaast hebben we een testomgeving gekregen van de huidige Commentary Tool van Milan. Dit stelt ons in staat om de "Add Point"-pagina aan te passen op basis van de bestaande versie, met een nieuw ontwerp en verbeterde functionaliteit. Milan toonde tevredenheid over de vooruitgang die we tot nu toe hebben geboekt en moedigde ons aan om op dezelfde positieve weg door te gaan. We bedankten hem hartelijk voor het waardevolle gesprek en kijken uit naar verdere samenwerking.



