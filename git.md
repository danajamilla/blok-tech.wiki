# Version Control ✅

Version Control is een systeem die verantwoordelijk is voor het beheren van wijzigingen van bijvoorbeeld software en documenten. Elke versie krijgt vaak een nummer, bijvoorbeeld revisie1, revisie2, etc. Al deze versies kun je vergelijken, herstellen en soms samenvoegen, het zorgt voor een goede structuur. Zo kun je bijvoorbeeld terug naar een oudere versie om je document of software te herstellen, wellicht als je per ongeluk iets verwijderd hebt. Ook kun je je code vergelijken en zien wanneer wat is aangepast.

## Git workflow 💭
Voor Version Control gebruik ik natuurlijk Github! Maar hoe werkt het allemaal?

### Commits
Ik commit voornamelijk als ik een bestand heb aangemaakt of aangepast in Github. Ik probeer dit tijdens het werken in Github in ieder geval elk +- halfuur te doen. Mocht mijn laptop ineens uitvallen of iets anders gebeuren, heb ik het over het algemeen redelijk recent gecommit. 

De commit messages probeer ik zo duidelijk maar kort mogelijk voor mijzelf mee te geven, bijvoorbeeld github update, mappenstructuur, etc. Ik houd hierbij ook rekening met het feit dat anderen de commit messages ook begrijpen, zonder dat ze mijn project gevolgd hebben.

### Hoe commit je?
1. `cd` (hiermee ga je naar de juiste map toe)
2. `git add . `
3. `git commit -m "message naam, bijvoorbeeld: github update"`
4. `git push`

![image](https://user-images.githubusercontent.com/94362031/158051440-bd8ba51b-8ccd-44db-8bed-78657c8a668e.png)

## Gebruikte CLI commands ❗
### File explorer

* `$ cd` (change directory) ➡️ veranderen van pad (folder)
* `$ cd ..` ➡️ teruggaan naar de vorige folder
* `$ pwd` ➡️ laat het pad zien waar je je momenteel bevind
* `$ ls` (list) ➡️ laat zien welke mappen er in de huidige folder staan
* `$ ls ls` ➡️ in nog meer detail welke mappen er in de huidige folder staan
* `$ touch` ➡️ maak een file aan
* `$ mkdir` (make directory) ➡️ maak een folder aan
* `$ rm` (remove) ➡️ verwijder iets
* `$ rm -d` ➡️ verwijder directory

### GIT
* `$ git clone` ➡️ cloned een git repository naar een lokale omgeving
* `$ git pull` ➡️ haalt de laatst gemaakte versie op
* `$ git add .` ➡️ vertelt Git dat je updates voor een bepaald bestand in de volgende commit wilt opnemen
* `$ git status` ➡️ meer informatie over bestanden, welke zijn verwijderd/toegevoegd/gewijzigd
* `$ git commit -m ""` ➡️ je commit bestanden met commentaar (zo kun je terug zien wat je hebt gedaan)
* `$ git push` ➡️ je stuurt bestanden naar je onlin repository


![command-line-cheat-sheet-large01](https://user-images.githubusercontent.com/94362031/158052137-e9d06fc6-b7df-43ec-bbfc-75193a7ef596.png)



## Bronnen 💧
* https://en.wikipedia.org/wiki/Version_control
* https://www.hpc.iastate.edu/guides/introduction-to-hpc-clusters/list-of-cli-commands
* https://www.git-tower.com/blog/command-line-cheat-sheet/