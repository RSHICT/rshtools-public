# Changelog

Alle wijzigingen in RSH Command Wheel, met de nieuwste versie bovenaan.

**Nieuw** = nieuwe functie · **Gewijzigd** = werkt of heet anders · **Opgelost** = fout verholpen

## 1.20 (28-12-2026)

**Nieuw**

- **Standaardteksten:** zet langere teksten in het wiel, zoals een antwoord aan een klant. Klik in het bewerkscherm op een lege plek en kies Standaardtekst. Je krijgt een groot tekstvak met vet, cursief, onderstrepen en lijsten. De opmaak gaat mee in programma's als Outlook, Word en Teams; elders komt er gewone tekst.
- Een standaardtekst werkt met **invulvelden**: Beste {vraag:Naam} vraagt eerst om de naam. Webadressen zijn na het plakken meteen aan te klikken.
- **Extra plek:** is het wiel of een map vol, dan verschijnt in het bewerkscherm een **+**. Daarmee voeg je een plek toe, tot het maximum van 16. Het aantal plekken geldt voor het hele wiel, dus ook voor je mappen, en wordt bewaard bij Opslaan.

**Gewijzigd**

- Kopieer je zelf iets terwijl het wiel aan het plakken is, dan blijft dat nu op je klembord staan.

**Goed om te weten:** een standaardtekst krijgt nooit vanzelf Enter, ook niet als dat voor commands aanstaat. Zo wordt een tekst in een chat niet ongemerkt verstuurd. Oudere versies kennen deze knop niet en behandelen de tekst als een command, zonder opmaak en met Enter als dat daar aanstaat. Laat collega's dus eerst bijwerken voordat je een set met ze deelt.

## 1.19 (28-12-2026)

**Nieuw**

- **RDP-knoppen:** maak met één klik verbinding met een server via Extern bureaublad. Klik in het bewerkscherm op een lege plek en kies RDP. Je kunt een poort opgeven, schermvullend of in een venster openen, een beheersessie starten (/admin, voorheen /console) en een RD Gateway instellen. Met {vraag:Server} vraagt de knop eerst om de server.
- **Extra opties via een .rdp-bestand:** op het tabblad Extra (.rdp) stel je een gebruikersnaam in en het delen van klembord, schijven, printers en geluid, of je opent een bestaand .rdp-bestand. Dit staat standaard uit, want Windows toont dan bij elke verbinding een beveiligingswaarschuwing.
- **RDP uit CSV:** maak in één keer een map met een knop per server, bijvoorbeeld uit een export van Get-ADComputer. Je ziet eerst wat er wordt toegevoegd. Je bestaande knoppen blijven staan en servers die al een knop hebben worden overgeslagen.

**Gewijzigd**

- Bij het **importeren** van een set zie je ook met welke servers de knoppen verbinding maken.
- In het venster voor een update staat in het **blauw** dat het programma even sluit.

**Goed om te weten:** een geëxporteerde set bevat de servernamen, gateways en gebruikersnamen van je RDP-knoppen, maar nooit wachtwoorden. Oudere versies kennen deze knoppen niet en typen de servernaam. Laat collega's dus eerst bijwerken voordat je een set met ze deelt.

## 1.18.2 (24-12-2026)

**Gewijzigd**

- Het venster **Instellingen** opent iets hoger, zodat je op geen enkel tabblad hoeft te scrollen. Op een klein scherm past het zich aan.

## 1.18.1 (24-12-2026)

**Nieuw**

- **Terug:** heb je op een lege plek een soort knop gekozen en wil je toch iets anders, dan ga je met Terug weer naar de keuze. Heb je al iets ingevuld, dan vraagt de app eerst of dat weg mag.

**Gewijzigd**

- Iets toevoegen doe je in het bewerkscherm op één plek: **klik op een lege plek** en kies in het midden command, map, klembord, website of programma. De knoppen boven de indeling zijn weg.
- Klik je in het **voorbeeld** op een lege plek, dan krijg je dezelfde keuze. Er wordt niet meer meteen een command aangemaakt.
- De app zoekt na het opstarten **elke 24 uur** naar updates, in plaats van elke 4 uur.

## 1.18 (24-12-2026)

**Nieuw**

- **Taal kiezen:** de app is er nu in het Nederlands, het Engels en het Urkers. Je kiest de taal bij Instellingen, op het tabblad Algemeen. Had je de app al, dan blijft hij Nederlands tot je iets anders kiest. Een nieuwe installatie volgt de taal van Windows; is die niet Engels, dan is de app Nederlands.
- Het **Urkers** is een eerste versie en wordt nog nagekeken. Weet je het beter, geef het door.

## 1.17.1 (24-12-2026)

**Gewijzigd**

- Klik je in het bewerkscherm op een lege plek, dan kies je met **grote knoppen** met uitleg wat je daar wilt neerzetten.
- Bij een website staan in de lijst met browsers de **iconen** voor de namen.
- Het **versienummer** staat in de titelbalk van Instellingen en van het bewerkscherm.

**Opgelost**

- Bij een Store-app kon de controle of die als administrator kan starten blijven hangen. Programma-iconen en de programmalijst laadden dan ook niet meer.

## 1.17 (23-12-2026)

**Nieuw**

- **Website openen:** een knop kan een website openen, in je standaardbrowser of in een browser die je kiest uit de geïnstalleerde browsers. Een privévenster kan ook.
- **Programma starten:** kies een programma uit een doorzoekbare lijst met alles uit het startmenu, of blader zelf naar een bestand. Met parameters en, als je wilt, als administrator. Met rechtsklik in het wiel start een programma één keer als administrator.
- **Invulvelden** werken ook in het adres van een website en in de parameters van een programma. Met /v:{vraag:Server} vraagt Extern bureaublad bijvoorbeeld eerst om de server.
- Een programma krijgt vanzelf zijn eigen icoon in het wiel.

**Gewijzigd**

- Bij het importeren van een set zie je vooraf welke programma's de knoppen kunnen starten.

## 1.16.1 (23-12-2026)

**Gewijzigd**

- De knop met het **laatst gebruikte** command valt meer op: een gekleurde rand en een label met een klokje, in de kleur van de gekozen stijl.
- Bij een **Riskant Command** staat het command dat wordt uitgevoerd in een rood kader.
- De knop **Standaardset** in het bewerkscherm heet nu **Resetten naar standaard**.

## 1.16 (23-12-2026)

**Nieuw**

- **Invulvelden:** zet {vraag:Computernaam} in een command en het programma vraagt eerst om die waarde. Meerdere velden kan ook, en met {vraag:Poort=443} staat er al iets ingevuld. Automatisch Enter blijft gewoon werken.
- **Laatst gebruikt:** zet je laatst gebruikte command op plek 1 in het wiel. Staat standaard uit; aan te zetten bij Instellingen › Wiel. De andere knoppen schuiven op, er valt nooit een knop weg.
- **Ongedaan maken** in het bewerkscherm, met een knop of Ctrl+Z. Werkt ook na verwijderen, verplaatsen, importeren en Restore. Opnieuw uitvoeren kan met Ctrl+Y.
- **Acht nieuwe stijlen** voor het wiel: Poolnacht, Middernacht, Zonsondergang, Bos, Blauwdruk, Papier, Glas en Hoog contrast.

**Gewijzigd**

- In de lijst met stijlen zie je bij **Neon** dat er tien kleuren zijn.
- Lettertypes die alleen icoontjes of lege blokjes tonen, staan niet meer in de lijst.

## 1.15 (23-12-2026)

**Nieuw**

- **Handleiding:** een knop in de instellingen opent een korte uitleg van het programma en de functies. Blader met de pijlen of met de pijltjestoetsen.

**Gewijzigd**

- De knoppen **Standaardwaarden** en **Standaardset** hebben dezelfde stijl als Settings Folder.
- Versienummer en rechten staan in de instellingen nu onder Standaardwaarden.
- Is het programma geïnstalleerd, dan staat dat in groen bij Instellingen › Algemeen.

## 1.14.2 (23-12-2026)

**Gewijzigd**

- Iedereen wordt één keer opnieuw om akkoord met de licentie gevraagd. De voorwaarden zelf zijn niet gewijzigd.

**Opgelost**

- Wie bij het bijwerken vanaf een oudere versie de licentie weigerde, kon het programma daarna toch zonder akkoord gebruiken. De vraag komt nu bij elke start terug, totdat je akkoord gaat.

## 1.14.1 (22-12-2026)

**Gewijzigd**

- Nieuwe installaties volgen het lichte of donkere thema van Windows. Bestaande instellingen blijven zoals ze zijn.
- **Commands herladen** is uit het menu van het systeemvak-icoon gehaald. Wijzigingen in de commands worden al vanzelf geladen.

**Opgelost**

- Vensters konden met de titelbalk buiten beeld openen als het scherm te klein was. Alle vensters openen nu volledig in beeld en worden zo nodig kleiner.
- **Verplaatsen** via de taakbalk zet een venster waarvan de titelbalk niet zichtbaar is eerst terug op het scherm.

## 1.14 (22-12-2026)

**Nieuw**

- **What's new?:** een knop in de instellingen die laat zien wat er per versie is veranderd.
- **Settings Folder:** een knop in de instellingen die de map met je instellingen, commands en back-ups opent.
- **About:** een klein scherm met de geïnstalleerde versie, de licentievoorwaarden en een knop om op updates te controleren. Te openen via het menu van het systeemvak-icoon.

**Gewijzigd**

- Het menu van het systeemvak-icoon is korter. De map met instellingen en de licentievoorwaarden zijn verplaatst, en commands.json openen is vervallen.

## 1.13.2 (22-12-2026)

**Nieuw**

- Deze changelog.

**Gewijzigd**

- De knop **Restore** in het scherm Commands bewerken is blauw, zodat hij beter opvalt.

## 1.13.1 (22-12-2026)

**Gewijzigd**

- De tabbladen in Commands bewerken zijn een duidelijke balk, met het gekozen tabblad in blauw.
- De optie om eerst bevestiging te vragen heet **Riskant Command** en staat in een rood kader.
- De knop voor back-ups heet **Restore**.
- Commands bewerken opent ongeveer 25% groter, of kleiner als het scherm dat niet toelaat.

## 1.13 (22-12-2026)

**Nieuw**

- **Zoeken in het wiel:** open het wiel en begin te typen. Er wordt gezocht in naam, command, omschrijving en map. Enter kiest een resultaat, Esc stopt met zoeken.
- **Back-ups:** bij elke keer opslaan wordt je vorige set commands bewaard. De laatste 20 zijn terug te zetten vanuit Commands bewerken.
- **Bevestiging per command:** een riskant command vraagt eerst of je door wilt gaan. Dat geldt ook bij rechtsklik en bij een eigen sneltoets.
- **Plakplek per command:** kies per command of het in het laatst actieve venster komt, of op een plek die je aanklikt.

**Gewijzigd**

- De opties in Commands bewerken zijn verdeeld over drie tabbladen.

## 1.12.2 (22-12-2026)

**Nieuw**

- De licentievoorwaarden zijn ook te openen via het menu van het systeemvak-icoon.

**Gewijzigd**

- Meldingen en vragen hebben dezelfde stijl als de rest van het programma, ook in het donkere thema.

## 1.12.1 (22-12-2026)

**Nieuw**

- Bij de eerste start vraagt het programma om akkoord met de licentie. Daarna gebeurt dat alleen opnieuw als de voorwaarden wijzigen.

**Gewijzigd**

- De licentie noemt de volledige naam van de rechthebbende: R.S.H. ICT Management B.V.

## 1.12 (22-12-2026)

**Nieuw**

- **Licentie:** gratis voor persoonlijk en zakelijk gebruik. Aanpassen en gratis delen mag, verkopen niet. De tekst staat bij Instellingen › Algemeen.

## 1.11.1 (22-12-2026)

**Nieuw**

- Klik in het voorbeeld van de instellingen op een knop om die direct te bewerken.

## 1.11 (22-12-2026)

**Nieuw**

- **Wiel verslepen:** pak het open wiel vast aan de middelste cirkel, ook om het naar een ander scherm te slepen.
- **Schermkeuze:** laat het wiel openen bij de muis, op het primaire scherm of op een ander scherm. Is dat scherm niet aangesloten, dan opent het op het primaire scherm.

**Gewijzigd**

- De instellingen zijn verdeeld over tabbladen.

## 1.10.2 (22-12-2026)

**Gewijzigd**

- Stijl Neon: tekst en iconen zijn wit. De gekozen kleur zit alleen in de randen en de gloed.

## 1.10.1 (22-12-2026)

**Opgelost**

- Rechtsklik als administrator opende een oud PowerShell-venster. Dat gaat nu ook via Windows Terminal, als dat beschikbaar is.

## 1.10 (22-12-2026)

**Nieuw**

- **Rechtsklik opent PowerShell:** rechtsklik op een command in het wiel opent een nieuw venster met het command erin.
- Bij Instellingen › Rechtsklik kies je of het als administrator opent, en of het command klaarstaat of direct wordt uitgevoerd. Uitzetten kan ook.
- Beide keuzes zijn per command aan te passen.

## 1.9.3 (22-12-2026)

- Testversie voor de automatische updates, zonder wijzigingen.

## 1.9.2 (22-12-2026)

**Opgelost**

- Installeren of bijwerken mislukte als het gedownloade bestand een andere naam had. De oude versie kon daarbij verdwijnen.

## 1.9.1 (22-12-2026)

**Gewijzigd**

- Updates komen uit de openbare GitHub-map van RSH Command Wheel.

## 1.9 (22-12-2026)

**Nieuw**

- **Automatische updates:** het programma kijkt na het opstarten en daarna elke 4 uur of er een nieuwe versie is, en vraagt of je wilt bijwerken.
- Een versie overslaan kan met **Niet meer vragen**. Zelf controleren kan bij Instellingen › Algemeen.

## 1.8 (22-12-2026)

**Nieuw**

- **Vrije plaatsing:** zet een knop op elke plek in het wiel, ook na lege plekken.
- Het voorbeeld toont een lettertype of neonkleur al terwijl je door de lijst bladert.

**Gewijzigd**

- Andere knoppen blijven op hun plek als je er een verwijdert of verplaatst.
- Importeren en exporteren zijn makkelijker te vinden.

## 1.7 (22-12-2026)

**Nieuw**

- Moersleutel in het midden van het wiel: opent direct Commands bewerken.
- Tien kleuren voor de stijl Neon.
- Het voorbeeld toont een stijl al terwijl je door de lijst bladert.
- Typen annuleren met een instelbare sneltoets, standaard Esc.
- Een melding in het venster na het opslaan.

**Opgelost**

- Een toets als Ctrl of Alt vasthouden tijdens het typen kon ongewenste sneltoetsen uitvoeren. Het typen wacht nu even.
- Twee typacties kunnen niet meer door elkaar lopen.

## 1.6 (21-12-2026)

**Nieuw**

- Een eigen typsnelheid voor Klembord typen.

**Gewijzigd**

- De knop Opslaan is grijs zolang er niets gewijzigd is.
- Duidelijker tandwiel-icoon in het wiel.

## 1.5 (21-12-2026)

**Nieuw**

- Het hele programma zit in één bestand.
- Tandwiel in het midden van het wiel: opent de instellingen.
- **Klembord typen:** typt de tekst op het klembord met toetsenbord-emulatie.
- Plakmethode, typsnelheid en een eigen sneltoets per command.

**Gewijzigd**

- De instellingen blijven open na het opslaan. Sluit je met wijzigingen, dan vraagt het programma of je wilt opslaan.
- Nieuwe installaties beginnen met 10 knoppen per ring.

## 1.4 (21-12-2026)

**Gewijzigd**

- Het programma heet voortaan **RSH Command Wheel** in plaats van Commandwiel. Instellingen en commands gaan automatisch mee.

## 1.3 (21-12-2026)

**Nieuw**

- **Installeren zonder administratorrechten**, met een keuze voor snelkoppelingen en automatisch starten.
- Een losse, nieuwere versie biedt aan om de geïnstalleerde versie bij te werken en sluit die zelf af.
- Het programma staat bij de geïnstalleerde apps in Windows. Bij verwijderen kies je of je instellingen en commands bewaard blijven.

## 1.2 (21-12-2026)

**Nieuw**

- Licht en donker thema, of de instelling van Windows volgen.
- **Toetsenbord-emulatie** met vijf snelheden, voor vensters die plakken weigeren, zoals VM-consoles en iLO/iDRAC.
- Genummerde plekken in Commands bewerken. Lege plekken heten "(Leeg)".

**Gewijzigd**

- Mappen staan standaard dichtgeklapt.

## 1.1 (21-12-2026)

**Nieuw**

- **Commands bewerken:** mappen, commands en klembordknoppen beheren met een live voorbeeld, inclusief importeren en exporteren.
- 4 tot 16 knoppen per ring. Het wiel past zijn grootte automatisch aan.
- **Klik om te plakken:** klik zelf aan waar het command moet komen.
- Klembordknop, die de tekst op het klembord plakt.

**Gewijzigd**

- Nieuw uiterlijk voor de instellingen.

## 1.0 (21-12-2026)

Eerste versie:

- Selectiewiel met submenu's, te openen met een eigen sneltoets.
- Commands typen of plakken in het laatst actieve venster, met of zonder Enter.
- Zes stijlen, met instelbare grootte en lettertype.
- Automatisch starten met Windows.
