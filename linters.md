# Linters ❌

Linters zorgen ervoor dat je een goede code hebt, dus zonder fouten. Het analyseert op een snelle manier je code en detecteert fouten. 

## Wat kunnen Linters doen? 📄
* Syntax error verifications: voor Javascript en andere talen
* Code Standards Adherence: wanneer een code een consistente stijl heeft is het makkelijker te begrijpen en er is minder kans op fouten
* Potential Problems (code smells): wijst op fouten in je code, dit wordt automatisch gedaan. Daarna kun je er indien nodig zelf mee verder
* Security Checks: het is altijd belangrijk om goede security te hebben, je bent nou eenmaal online bezig en daar is de kans op lekken groter

Er zijn meerdere soorten linters, alle linters hebben zo hen eigen voor- en nadelen. Om een goede keuze te kunnen maken, heb ik de twee grootste opgezocht en tegen elkaar gezet:

### 1. ESLint
**Voordelen**
* Het is gratis
* Focust op de kwaliteit en niet de stijl van de code 
* Aanpasbaar
* ES6

**Nadelen**
* Sommige opties moeten eerst geconfigureerd worden

### 2. JSLint
**Voordelen**
* Direct klaar voor gebruik (geen installatie nodig)
* Je kunt gebruik maken van de ervaring van Douglas Crockford

**Nadelen**
* Je kunt rules niet wijzigen
* Waarschuwingen kun je niet uitschakelen
* De rule waar een fout zit wordt niet weergeven (dus de fout is moeilijk te vinden)

Op basis van mijn onderzoek zou mijn voorkeur uitgaan naar ESLint. 


## Bronnen 🔍
* https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
* https://stackshare.io/eslint
* https://www.slant.co/versus/8626/8628/~jslint_vs_eslint