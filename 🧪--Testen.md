# 📅 16-10-2023 | Wie, Wat, Waar?

Als website heb ik de site gekozen van een vriend van mij, [UserR00T](https://userr00t.com/). 

# 📅 16-10-2023 | Lighthouse

In de eerste instantie scored zijn website een score van 92. Dat is groen, dus in ieder geval goed genoeg.. Maar het kan altijd beter ;) <br>

<img width="590" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/cd0676cf-be1c-4e5b-8ae4-8f84d23bfb21">

De eerste issue die Lighthouse geeft gaat over de background en foreground color contrast. Deze is niet groot genoeg zodat iedereen de tekst duidelijk kan lezen. Eronder zie je een lijst van elementen die allemaal deze kleur hebben. <br>

<img width="575" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/126baab5-0516-44dd-9012-1923dc70a34a">

De tweede issue die Lighthouse geeft is ook over color contrast, maar dit gaat dan weer specifiek over een link. Eronder geeft Lighthouse aan over welk stukje code dit gaat. <br>

<img width="574" alt="image" src="https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/728d3fc6-665e-4e31-869e-6138332de54f">


# 📅 16-10-2023 | Tab

Eigenlijk doet de site het best goed, alle plekken waar je wil kunnen klikken kom je langs; tot je bij de footer komt. De dark-mode knop is namelijk niet bereikbaar met de tab.

Hier zie je een overzicht van de Tab test over de hele website

![Recording 2023-10-16 at 12 53 45](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/3b39d214-35a5-448f-972d-2b04eb2f7913)

Hier een vertraagde versie van de footer, zodat je het goed kan zien.

![root tab error cropped](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/320345e8-bb04-45e8-b464-eab7ebd4f44d)

# 📅 16-10-2023 | Screenreader

[ do on mac ]

# 📅 16-10-2023 | Interactive Elements

De website maakt in de ```<nav>``` gebruik van een ```:hover``` om duidelijk te maken over welke knop je heen gaat. Er is sprake van een underline, zoals [deze](https://web.dev/articles/how-to-review#interactive_elements_like_links_and_buttons_should_indicate_their_purpose_and_state) bron als suggestie geeft. Ook is de actieve pagina gehighlight met een fellere kleur, zodat je kan zien waar je nu bent.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/095388f1-7f8e-43e3-a279-9f4673a53e2d)

In de roze gebieden gebruikt deze website de property ```cursor: pointer;``` om duidelijk te maken dat het klikbaar is. Als je de cursor dus niet goed kan zien, is het lastig te zien dat hier een link achter schuilt.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/21842953-f6d4-4be3-a516-f6f9bff4118f)

In de footer heeft de knop links ook enkel de property ```cursor: pointer;```, en de knoppen rechts maken gebruik van een kleur/opacity change. Het github icoontje laat zien waar de kleir in veranderd als de selector ```:hover``` actief is.

![image](https://github.com/itsValyria/all-human-wcag-audit/assets/76444716/75a00231-0e5c-4943-8eb5-f6aea14f8c75)

# 📅 16-10-2023 | Headings and Landmarks


