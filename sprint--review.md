# Sprint Review - Sprint 0

# Gastronomics – Recepten App

## Projectomschrijving
Gastronomics is een receptenapp, gebaseerd op de Paprika-app, die gehost wordt via interne servers van Talland.  
De applicatie is bedoeld voor onderwijsgebruik en richt zich op studenten en docenten binnen de horeca-opleiding.

Het doel is om één centrale, betrouwbare plek te bieden waar studenten eenvoudig correcte recepten kunnen vinden,
in plaats van onbetrouwbare bronnen zoals Google te gebruiken.

---

## Probleemstelling
Studenten zoeken momenteel recepten via Google, wat vaak leidt tot:
- Verkeerde werkwijzen
- Onjuiste ingrediënten
- Verspreide en inconsistente bronnen

Daarnaast staan recepten op meerdere plekken, wat onoverzichtelijk is.  
Er is behoefte aan een mobiele oplossing waarin docenten gecontroleerde recepten kunnen aanbieden.

---

## Doel van de applicatie
- Studenten laten zoeken naar **betrouwbare, docent-goedgekeurde recepten**
- Recepten centraal beheren in één database
- Ondersteuning bieden voor **klassikaal én praktisch gebruik**
- Mobiel gebruik optimaliseren (telefoon-first)

---

## Functionaliteiten

### Zoeken & Recepten
- Zoeken in een database naar recepten
- Zoekfilters op:
  - Naam
  - Hoofdingrediënten
  - Componenten
  - Allergenen
  - Technieken
  - Moeilijkheidsgraad
  - Verschijningsvorm
  - Texturen
- Receptencategorisatie (vlees, vis, vega, etc.)
- Recepten kunnen omrekenen
- Hoeveelheden in **stuks of gram**

---

### Receptopbouw
Elk recept bevat:
- Naam van het product
- Algemene informatie
- Ingrediënten weergegeven in **3 kolommen**
- Simpele instructies onder elkaar
- Recepttoepassing

---

### Gebruikers & Rollen
- Studentenaccounts worden **aangemaakt door docenten**
- Docentenaccounts beheren:
  - Klassen
  - Studenten
  - Recepten
- Klassen kunnen rechten krijgen om zelf recepten aan te maken
- Recepten worden gekoppeld aan de klas waarin ze zijn gemaakt
- Klassen zien hun eigen recepten
- Docenten moeten recepten **goedkeuren** voordat deze zichtbaar zijn voor iedereen

---

### Klassen & Menu’s
- Docenten kunnen klassen aanmaken
- Studenten kunnen aan klassen gekoppeld worden
- Docenten kunnen menu’s samenstellen
- Menu’s worden gekoppeld aan recepten
- Menu’s worden weergegeven per dag

---

## Database Structuur (globaal)
- Docentenaccounts
- Studentenaccounts
- Klassen
- Recepten
- Menu’s
- Recept-goedkeuringen

Relaties:
- Docenten maken klassen en studenten aan
- Studenten horen bij één of meerdere klassen
- Recepten zijn gekoppeld aan klassen
- Docenten keuren recepten goed voor algemeen gebruik

---

## Gebruik in de praktijk
De applicatie is bedoeld om:
- Online beschikbaar te zijn
- Actief gebruikt te worden tijdens praktijklessen
- Studenten snel en foutloos te laten werken in de keuken

---

## UX / UI Richtlijnen
- Mobile-first ontwerp
- Studenten moeten **zeer eenvoudig** kunnen werken op hun telefoon
- Focus op snelheid, duidelijkheid en gebruiksgemak

---

## Design Vragen

### 1. Kleurpalet
- Frisse, aantrekkelijke kleuren
- Eventueel gebaseerd op Talland-kleuren
- Geen visuele conflicten

### 2. Doel van de website
Een educatieve receptenapp voor gecontroleerd en praktisch gebruik binnen het onderwijs.

### 3. Inspiratie
Gebaseerd op de **Paprika app** (receptenbeheer & zoeken).

### 4. Accounts & Rechten
- Verschil tussen docenten en studenten
- Ongeveer 25 studenten per klas
- Alleen docenten en makers kunnen beheren
- Iedereen kan recepten inzien
- Docenten

---



# Sprint Retrospective – Sprint 1

## Wat ging er goed?
- De wireframes zijn succesvol gemaakt.

## Sprintdoel voor de volgende sprint
- Een functionele homepagina met een zoekbalk realiseren.

## Wat laten we achter?
- Er was weinig structuur in de manier van werken; iedereen werkte los van elkaar zonder duidelijke planning.

## Teamcommitment
- De communicatie binnen het team was goed.

## Persoonlijke leerpunten
- **Abdi:** Meer structuur aanbrengen in het werkproces.  
- **Joël:** Meer structuur aanbrengen in het werkproces.  
- **Lennard:** Meer structuur aanbrengen in het werkproces.


# Sprint Retrospective – Sprint 2

## Wat ging er goed?
- De homepagina is afgerond, inclusief een zoekbalk.

## Sprintdoel voor de volgende sprint
- Een receptenpagina maken.  
- Een pagina om recepten toe te voegen.  
- Een gebruikersaccount-systeem implementeren.

## Wat laten we achter?
- De zoekbalk werkte nog niet correct door problemen met het mergen van code.

## Teamcommitment
- De communicatie binnen het team was goed.

## Persoonlijke leerpunten
- **Abdi:** Beter plannen.  
- **Joël:** Beter plannen.  
- **Lennard:** Beter plannen.

---


# Sprint Retrospective – Sprint 3

## Wat ging er goed?
- De receptenpagina is afgerond.  
- Het toevoegen van recepten werkt.  
- Het gebruikersaccount-systeem is gerealiseerd.

## Sprintdoel voor de volgende sprint
- Leraar- en leerlingaccounts implementeren.  
- Start maken met het klassensysteem.  
- Beginnen met het updaten en verwijderen van recepten (update & delete).

## Wat laten we achter?
- De planning was opnieuw een aandachtspunt.  
- We zijn te laat begonnen met de voorbereiding van de sprint review, waardoor deze minder soepel verliep.

## Teamcommitment
- Het team heeft hard gewerkt en zich goed ingezet.

## Persoonlijke leerpunten
- **Abdi:** Beter plannen en de planning realistischer inschatten.  
- **Joël:** Beter plannen en de planning realistischer inschatten.  
- **Lennard:** Beter plannen en de planning realistischer inschatten.