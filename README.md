# Kerstcadeau kiezer

Een kleine webapp om kerstcadeaus te kiezen voor een groep mensen, elk met een vast budget.

Je voegt per persoon cadeaus toe met een link en een prijs, kiest wat je koopt en houdt bij wat je al hebt besteld of in de winkel hebt gehaald. Alles staat in één HTML-bestand, zonder server of account.

## Wat het kan

- **Budget per persoon**, plus een optioneel **maximaal totaalbedrag** voor iedereen samen.
- **Zoveel mensen als je wilt**: toevoegen, hernoemen en verwijderen in Instellingen.
- **Het jaartal past zich aan.** Na tweede kerstdag springt het naar het volgende jaar.
- **Cadeaus toevoegen met een link.** De winkel wordt herkend (bol, Amazon, Coolblue, Action en meer), de naam wordt uit de link gehaald en je ziet meteen of het binnen het budget past.
- **Online of in de winkel.** Kies "Zelf in de winkel halen" voor dingen die je fysiek koopt. Die komen op een aparte ophaallijst.
- **Besteloverzicht** per webshop en per winkel, met vinkjes voor besteld of gehaald.
- **Vergrendel keuze**: toont alleen de gekozen cadeaus, zodat je niets per ongeluk verandert.
- **PDF** met voorblad, bestellijst, ophaallijst, overzicht per persoon en de niet-gekozen wensen. De vakjes kun je in je pdf-lezer aanvinken.
- **Verbergen in de PDF**: vink iemand uit en zijn of haar cadeaus tellen mee in de aantallen en het totaal, maar je ziet niet wat het is of waar het vandaan komt. Handig als die persoon de PDF ook ziet.
- **Back-up**: download je keuzes als JSON-bestand en zet ze terug in een andere browser.

## Gebruiken

Open `index.html` in je browser, of gebruik de online versie via GitHub Pages. Bij de eerste keer openen vraagt de app om het budget en de namen.

Je gegevens blijven in je eigen browser (localStorage). Er wordt niets naar een server gestuurd. Wil je verder op een andere computer, maak dan via Instellingen een back-up en zet die daar terug.

## Techniek

- Eén bestand: HTML, CSS en JavaScript zonder build-stap.
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 via cdnjs voor de PDF.
- Lettertypen Newsreader en Inter via Google Fonts.
- Licht en donker thema volgen je systeeminstelling.
