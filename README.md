# Gestiune Biblioteca Desktop

Prototipul interfeței grafice și documentația tehnică pentru aplicația desktop **„Gestionarea unei biblioteci”**, destinată evidenței fondului de carte, cititorilor, împrumuturilor și retururilor.

## Structura Proiectului

Proiectul este organizat în următoarele directoare principale:

* **diagrams/** — conține diagrama UML Use Case (`Diagram_Bibleoteca.jpg`).
* **docs/** — conține documentația tehnică și descrierea arhitecturii modulare (`arhitectura_modulara.md.txt`).
* **prototype/** — conține ecranele interfeței exportate din Figma (`1_Catalog.png`, `2_Modal_Adauga_Carte.png`, `3_Imprumut_Retur.png`).
* **README.md** — prezentarea generală a proiectului.

## Arhitectura Modulară a Aplicației

Aplicația este proiectată conform arhitecturii pe straturi (**Multilayer Architecture**), asigurând separarea clară a responsabilităților între interfață, logica aplicației și baza de date:

1. **Stratul de Prezentare (Presentation Layer / UI):** Afișează catalogul de cărți, ferestrele modale pentru adăugarea cărților noi și secțiunea de gestionare a împrumuturilor și retururilor. Preia acțiunile bibliotecarului și le transmite mai departe.
2. **Stratul de Logică de Business (Business Logic Layer / BLL):** Aplică regulile bibliotecii — verifică disponibilitatea cărților în stoc, validează datele introduse (titlu, autor, ISBN) și calculează termenul limită de returnare (14 zile).
3. **Stratul de Acces la Date (Data Access Layer / DAL):** Gestionează stocarea persistentă și execută operațiunile asupra bazei de date relaționale (cărți, cititori, istoricul împrumuturilor).

## Diagrama UML Use Case

Diagrama de mai jos prezintă scenariile principale de interacțiune ale **Bibliotecarului** cu sistemul informatic:

![Diagrama UML Use Case](diagrams/Diagram_Bibleoteca.jpg)

## Prototip Interactiv Figma

Prototipul realizat în Figma include 3 ecrane principale conectate interactiv:

1. **Catalog (`1_Catalog`)** — ecranul principal cu bară de căutare, filtrare și lista completă a cărților.
2. **Adăugare carte (`2_Modal_Adauga_Carte`)** — fereastră modală pentru înregistrarea unei cărți noi în sistem.
3. **Împrumut și Retur (`3_Imprumut_Retur`)** — gestionarea împrumuturilor active și înregistrarea retururilor.

* **Link către fișierul de design (Figma):** [Vezi proiectul în Figma](https://www.figma.com/design/e4ZL6rLr17eZFZn5GVAfOC/Gestiune-Biblioteca-Desktop?node-id=0-1&t=5cE6W0mK6m9z9y2V-1)
* **Link către prototipul interactiv (Play):** [Rulează prototipul interactiv](https://www.figma.com/proto/e4ZL6rLr17eZFZn5GVAfOC/Gestiune-Biblioteca-Desktop?node-id=1-2&t=5cE6W0mK6m9z9y2V-1)
