# 📅 16-10-2023 | Wie, Wat, Waar?

Als website heb ik de site gekozen van een vriend van mij, [UserR00T](https://userr00t.com/). 

# 📅 16-10-2023 | Lighthouse

In de eerste instantie scored de website een score van 92. Dat is groen, dus in ieder geval goed genoeg.. Maar het kan altijd beter ;) <br>

<img width="590" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/cd0676cf-be1c-4e5b-8ae4-8f84d23bfb21">

De eerste issue die Lighthouse geeft gaat over de background en foreground color contrast. Deze is niet groot genoeg zodat iedereen de tekst duidelijk kan lezen. Eronder zie je een lijst van elementen die allemaal deze kleur hebben. <br>

<img width="575" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/126baab5-0516-44dd-9012-1923dc70a34a">

De tweede issue die Lighthouse geeft is ook over color contrast, maar dit gaat dan weer specifiek over een link. Eronder geeft Lighthouse aan over welk stukje code dit gaat. <br>

<img width="574" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/728d3fc6-665e-4e31-869e-6138332de54f">


# 📅 16-10-2023 | Tab

Eigenlijk doet de site het best goed, alle plekken waar je wil kunnen klikken kom je langs; tot je bij de footer komt. De dark-mode knop is namelijk niet bereikbaar met de tab. Ook gaat de footer van rechts naar links, inplaats van links naar rechts.

Hier zie je een overzicht van de Tab test over de hele website

![Recording 2023-10-16 at 12 53 45](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/3b39d214-35a5-448f-972d-2b04eb2f7913)

Hier een vertraagde versie van de footer, zodat je het goed kan zien.

![root tab error cropped](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/320345e8-bb04-45e8-b464-eab7ebd4f44d)

# 📅 17-10-2023 | Screenreader

First things first, er zijn geen ```<img>```'s aanwezig op de website, en daarom dus ook niet veel ```alt```'s.

Ik ben met de screenreader de hele site af gegaan met de pijltjestoets. Alle content in de  ```<nav>``` en ```<main>``` werd goed van links naar rechts voorgelezen, het was duidelijk wat een link was en wat niet. Wat mij op viel was dat in de ```<footer>``` de content van rechts naar links ging, waar dat nergens anders op de site zo was. Dit kan verwarrend zijn voor de beeldvorming van de website. Maar het is tenminste wel functioneel!

De dark mode knop is wederom compleet niet bereikbaar, dus die valt weg uit deze test. De ```alt``` bij het github logo in de footer had iets specifieker gemogen, je hoort nu namelijk alleen 'Github link.' Van wie is deze github link dan? Echter omdat dit een portfolio site is, snap ik het wel. 

Er was in de ```<main>``` content eigenlijk maar één grote flaw aanwezig. Dat gaat over het deel waar de skills worden weergegeven. De screenreader leest namelijk alleen de tekst op, maar niet op hoeveel procent (of elke andere waarde) de progress bar ernaast staat. Als ik nu geen zicht had gehad, had ik dus nooit kunnen weten wat hier stond. Er zou dus iets toegevoegd moeten worden waarmee er door de screenreader opgelezen wordt wat de waarde is van deze progress bar.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/3fad907a-a955-4bd9-94cf-e8e2ffaac145)

# 📅 16-10-2023 | Interactive Elements

De website maakt in de ```<nav>``` gebruik van een ```:hover``` om duidelijk te maken over welke knop je heen gaat. Er is sprake van een underline, zoals [deze](https://web.dev/articles/how-to-review#interactive_elements_like_links_and_buttons_should_indicate_their_purpose_and_state) bron als suggestie geeft. Ook is de actieve pagina gehighlight met een fellere kleur, zodat je kan zien waar je nu bent.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/095388f1-7f8e-43e3-a279-9f4673a53e2d)

In de roze gebieden gebruikt deze website de property ```cursor: pointer;``` om duidelijk te maken dat het klikbaar is. Als je de cursor dus niet goed kan zien, is het lastig te zien dat hier een link achter schuilt.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/21842953-f6d4-4be3-a516-f6f9bff4118f)

In de footer heeft de knop links ook enkel de property ```cursor: pointer;```, en de knoppen rechts maken gebruik van een kleur/opacity change. Het github icoontje laat zien waar de kleir in veranderd als de selector ```:hover``` actief is.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/75a00231-0e5c-4943-8eb5-f6aea14f8c75)

# 📅 17-10-2023 | Headings and Landmarks

Ik ben met [de screenreader](https://www.nvaccess.org/download/) en de ```H``` toets over de pagina gaan navigeren om alle headings langs te gaan, en dit was de volgorde waarop dat ging:

1. Hi, my name is UserR00T ```h1```
2. Latest Project BP-ServerBrowser ```h1, link```
3. Latest Updated Project BP-ServerBrowser ```h1, link```
4. Skills Programming Languages ```h1```
5. Skills Programming Frameworks/Libraries ```h1```
6. Skills Databases ```h1```
7. Skills CI (Continuous Integration) ```h1```

We zien hier dus duidelijk dat alle headings netjes van boven naar beneden gaan, wat de bedoeling is. Echter is er voor alle headings H1 gebruikt, wat suggereert dat alles even belangrijk is. In de werkelijkheid is de eerste ```h1``` een groot onderdeel van de visuele hiërarchie omdat deze ook een stuk groter is weergegeven op de website. Ik zou daarom suggereren om dat een ```h1``` te laten en bijvoorbeeld de projecten in ```h2```, de skills in ```h3``` zodat er onderscheid gemaakt kan worden. Hieronder nog een verduidelijkte visual, zo gaat het dus helemaal tot aan de onderkant van de website.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/5ed64661-2b97-41bc-a98c-dddbf603f577)
