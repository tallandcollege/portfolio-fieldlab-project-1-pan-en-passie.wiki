
# 🌟 Pan en Passie Receptenapp

### *Volledige Projectdocumentatie – Wiki Home*

De **Pan en Passie Receptenapp** is een onderwijsgerichte receptenapp voor horecastudenten, gebaseerd op de website **Gastronomics** en geïnspireerd door de functionaliteit en structuur van de **Paprika-app**.
De app wordt gehost via **interne Talland-servers** en richt zich op **mobiel gebruik**, klasbeheer, receptcontrole door docenten, en betrouwbare zoekresultaten.

---

# 📌 1. Doel van het Project

Studenten zoeken nu vaak recepten via Google, maar gebruiken dan verkeerde termen, slechte werkwijzen of foutieve hoeveelheden. Bovendien staan recepten overal verspreid.

De oplossing:
✔️ Eén centrale plek voor **betrouwbare, door docenten gecontroleerde recepten**
✔️ Studenten kunnen zoeken op ingrediënten, technieken en categorieën
✔️ Recepten komen pas online als een docent ze **goedkeurt**
✔️ Volledige integratie met klassenstructuur binnen de opleiding
✔️ De app moet in de praktijk tijdens de les **op telefoon** gebruikt kunnen worden

---

# 📱 2. Kernfunctionaliteiten

## 🔍 2.1 Zoekfunctie

Gebruikers kunnen zoeken op:

* Naam
* Hoofdingrediënten
* Componenten
* Allergenen
* Technieken
* Moeilijkheidsgraad
* Verschijningsvormen
* Texturen

Gebaseerd op **Gastronomics**, waar dit ook binnen de receptendatabase kan.

---

# 📘 3. Structuur van Recepten

Elk recept bevat:

### **3.1 Basiselementen**

* **Productnaam**
* **Algemene informatie**

### **3.2 Ingrediënten**

* Ingrediënten in **drie kolommen**
* Eenheden:

  * **Stuks**
  * **Gram**

### **3.3 Instructies**

* Heldere instructies **onder elkaar**
* Geen overbodige opmaak
* Gericht op keukenpraktijk

### **3.4 Extra functionaliteit**

* **Automatisch omrekenen** van hoeveelheden
* Koppeling aan:

  * Een klas
  * Eventueel een menu
* Categorieën:

  * Vlees
  * Vis
  * Vega
  * (Uitbreidbaar)

---

# 🧑‍🏫 4. Gebruikersrollen & Rechten

## 👩‍🏫 4.1 Docenten

Docenten hebben uitgebreide rechten:

* Klassen aanmaken
* Studentaccounts aanmaken
* Studenten koppelen aan klassen
* Recepten beheren
* Recepten **goedkeuren**
* Pas na goedkeuring komen recepten op het **open web** (platformbreed)
* Menu’s samenstellen
* Menu’s koppelen aan recepten
* Menu’s op geplande dagen tonen

Docenten + ontwikkelaars zijn de enige personen met **beheerrechten**.

---

## 👩‍🎓 4.2 Studenten

* Studenten worden door docenten in een klas geplaatst
* Binnen hun klas zien ze:

  * Alle recepten van hun klas
  * Recepten van klasgenoten
* Klassen kunnen (optioneel) de bevoegdheid krijgen om **zelf recepten toe te voegen**
* Recepten die studenten zelf maken:

  * Zijn **alleen zichtbaar binnen de klas**
  * Worden pas openbaar na **docentgoedkeuring**

---

# 🧩 5. Klassenstructuur

* Elke student hoort verplicht bij een klas
* Klassen vormen **gesloten groepen**
* Recepten worden altijd gekoppeld aan de klas waarin ze zijn gemaakt
* Studenten kunnen alle recepten van hun klasgenoten zien
* Docenten bepalen welke recepten worden:

  * Afgekeurd
  * Goedgekeurd
  * Openbaar gemaakt
* Zo blijft de kwaliteit gewaarborgd

---

# 📅 6. Menu Functionaliteit

Docenten kunnen menu’s:

* Aanmaken
* Recepten koppelen aan de onderdelen van het menu
* Instellen voor specifieke lesdagen

Dit maakt het mogelijk om lessen, practica en kookopdrachten voor te bereiden met gekoppelde recepten.

---

# 🎨 7. Designrichtlijnen

### 7.1 Kleurenpalet

* Fris
* Aantrekkelijk
* Rustig
* Mag gebaseerd zijn op het **Talland-kleurpalet**
* Kleuren mogen **niet visueel vloeken**

### 7.2 UX richtlijnen

* Primair ontworpen voor **mobiele telefoon**
* Minimalistische interface
* Grote knoppen, duidelijke lijsten
* Geen overbodige schermlagen

---

# 🌐 8. Technische Basis

* Gehost via **interne servers van Talland**
* Project is gebaseerd op:

  * **Gastronomics** (website – inhoudelijke opbouw & search)
  * **Paprika** (app – structuur, gebruik, receptlayout)
