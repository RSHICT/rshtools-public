# Changelog macOS

Alle wijzigingen in RSH Command Wheel voor macOS, met de nieuwste versie bovenaan.

**Nieuw** = nieuwe functie · **Gewijzigd** = werkt of heet anders · **Opgelost** = fout verholpen

## 1.20.0 (28-12-2026)

Deze versie bevat alles wat Windows in 1.18 tot en met 1.20 kreeg, met een eenvoudiger RDP-knop.

**Nieuw**

- **Standaardteksten:** zet langere teksten in het wiel, zoals een antwoord aan een klant. Je krijgt een groot tekstvak met vet, cursief, onderstrepen en lijsten. De opmaak gaat mee in programma's als Outlook, Word en Teams; elders komt er gewone tekst. Met {vraag:Naam} wordt er eerst om een waarde gevraagd.
- **RDP-knoppen:** maak met één klik verbinding met een server via Windows App van Microsoft, gratis in de App Store. Je kunt een poort opgeven, schermvullend of in een venster openen en een beheersessie starten. Met {vraag:Server} vraagt de knop eerst om de server.
- **Extra plek:** is het wiel of een map vol, dan verschijnt in het bewerkscherm een **+**. Daarmee voeg je een plek toe, tot het maximum van 16. Het aantal plekken geldt ook voor je mappen en wordt bewaard bij Opslaan.
- **Taal kiezen:** de app is er nu in het Nederlands, het Engels en het Urkers. Je kiest de taal bij Instellingen, op het tabblad Algemeen. Had je de app al, dan blijft hij Nederlands tot je iets anders kiest.
- **Terug:** heb je op een lege plek een soort knop gekozen en wil je toch iets anders, dan ga je met Terug weer naar de keuze.

**Gewijzigd**

- Iets toevoegen doe je in het bewerkscherm op één plek: **klik op een lege plek**, in de indeling of in het voorbeeld, en kies wat je er neerzet. De knoppen boven de indeling zijn weg.
- Bij het **importeren** van een set zie je ook met welke servers de knoppen verbinding maken.
- De app zoekt na het opstarten **elke 24 uur** naar updates, in plaats van elke 4 uur.
- Bij een update staat in het **blauw** dat het programma even sluit.
- Kopieer je zelf iets terwijl het wiel aan het plakken is, dan blijft dat op je klembord staan.

**Anders dan in Windows**

- **RD Gateway, Restricted Admin, Remote Credential Guard, Extra (.rdp) en RDP uit CSV** kunnen niet op de Mac. Staan die opties in een set van Windows, dan blijven ze bewaard en zie je bij de knop dat ze hier worden overgeslagen.
- Beschermt een knop op Windows je aanmeldgegevens met Restricted Admin of Remote Credential Guard, dan vraagt hij op de Mac altijd eerst om bevestiging. Je gegevens gaan hier namelijk wel naar de server.

**Goed om te weten:** een standaardtekst krijgt nooit vanzelf Enter. Oudere versies kennen standaardteksten en RDP-knoppen niet en typen de tekst of de servernaam. Laat collega's dus eerst bijwerken voordat je een set met ze deelt.

## 1.17.1 (24-12-2026)

**Nieuw**

- **Website openen:** een knop kan een website openen, in je standaardbrowser of in een browser die je kiest uit de geïnstalleerde browsers. Een privévenster kan ook, behalve bij Safari.
- **Programma starten:** kies een programma uit een doorzoekbare lijst, of blader zelf naar een app. Je kunt een bestand, een adres of opties meegeven. Een programma krijgt vanzelf zijn eigen icoon in het wiel.
- **Invulvelden** werken ook in het adres van een website en in de parameters van een programma. Met vnc://{vraag:Server} vraagt Schermdeling bijvoorbeeld eerst om de server.

**Gewijzigd**

- Klik je in het bewerkscherm op een lege plek, dan kies je met **grote knoppen** met uitleg wat je daar wilt neerzetten.
- Het **versienummer** staat in de titelbalk van Instellingen en van het bewerkscherm.
- Bij het importeren van een set zie je vooraf welke programma's de knoppen kunnen starten.

## 1.16.1 (23-12-2026)

**Nieuw**

- **Invulvelden:** zet {vraag:Computernaam} in een command en het programma vraagt eerst om die waarde. Meerdere velden kan ook, en met {vraag:Poort=443} staat er al iets ingevuld. Automatisch Enter blijft gewoon werken.
- **Laatst gebruikt:** zet je laatst gebruikte command op plek 1 in het wiel, met een gekleurde rand en een label. Staat standaard uit; aan te zetten bij Instellingen › Wiel. De andere knoppen schuiven op, er valt nooit een knop weg.
- **Ongedaan maken** in het bewerkscherm, met een knop of ⌘Z. Werkt ook na verwijderen, verplaatsen, importeren en Restore. Opnieuw uitvoeren kan met ⇧⌘Z.
- **Acht nieuwe stijlen** voor het wiel: Poolnacht, Middernacht, Zonsondergang, Bos, Blauwdruk, Papier, Glas en Hoog contrast.

**Gewijzigd**

- Bij een **Riskant Command** staat het command dat wordt uitgevoerd in een rood kader.
- De knop **Standaardset** in het bewerkscherm heet nu **Resetten naar standaard**.
- Bij de stijl **Neon** zie je dat er tien kleuren zijn.
- Lettertypes die alleen icoontjes of lege blokjes tonen, staan niet meer in de lijst.

## 1.15.0 (23-12-2026)

**Nieuw**

- **Handleiding:** een knop in de instellingen opent een korte uitleg van het programma en de functies. Blader met de pijlen of met de pijltjestoetsen.

**Gewijzigd**

- De knoppen **Standaardwaarden** en **Standaardset** hebben dezelfde stijl als Settings Folder.
- Het versienummer staat in de instellingen nu onder Standaardwaarden.

## 1.14.2 (23-12-2026)

**Gewijzigd**

- Iedereen wordt één keer opnieuw om akkoord met de licentie gevraagd. De voorwaarden zelf zijn niet gewijzigd.
- De licentievraag blijft boven andere vensters staan, zodat je hem niet over het hoofd ziet.

## 1.14.1 (22-12-2026)

De Mac-versie heeft nu dezelfde functies en hetzelfde versienummer als de Windows-versie.

**Nieuw**

- **Zoeken in het wiel:** open het wiel en begin te typen. Er wordt gezocht in naam, command, omschrijving en map. Enter kiest een resultaat, Esc stopt met zoeken.
- **Rechtsklik opent Terminal:** rechtsklik op een command in het wiel opent een nieuw Terminal-venster met het command erin. Bij Instellingen › Rechtsklik kies je of het klaarstaat of direct wordt uitgevoerd, en of er sudo voor komt.
- **Wiel verslepen:** pak het open wiel vast aan de middelste cirkel, ook om het naar een ander scherm te slepen.
- **Schermkeuze:** laat het wiel openen bij de muis, op het primaire scherm of op een ander scherm.
- **Back-ups:** bij elke keer opslaan wordt je vorige set commands bewaard. De laatste 20 zet je terug met **Restore** in Commands bewerken.
- **Riskant Command:** zo'n command vraagt eerst of je door wilt gaan. Dat geldt ook bij rechtsklik en bij een eigen sneltoets.
- **Plakplek per command:** kies per command of het in het laatst actieve programma komt, of op een plek die je aanklikt.
- **What's new?** en **Settings Folder:** twee knoppen in de instellingen, voor deze changelog en voor de map met je instellingen, commands en back-ups.
- **About:** een klein scherm met de versie, de licentievoorwaarden en een knop om op updates te controleren. Te openen via het menubalk-icoon.
- **Licentie:** bij de eerste start vraagt het programma om akkoord. Daarna gebeurt dat alleen opnieuw als de voorwaarden wijzigen.
- Klik in het voorbeeld van de instellingen op een knop om die direct te bewerken.
- Eén app voor Macs met een Apple-chip en met een Intel-processor.

**Gewijzigd**

- De instellingen en de opties in Commands bewerken zijn verdeeld over tabbladen.
- Stijl Neon: tekst en iconen zijn wit. De gekozen kleur zit alleen in de randen en de gloed.
- Het menu van het menubalk-icoon is korter. De map met instellingen staat nu in de instellingen. commands.json openen en Commands herladen zijn vervallen; wijzigingen worden vanzelf geladen.
- Vensters openen altijd volledig in beeld en worden zo nodig kleiner.

**Opgelost**

- In Commands bewerken liep het venster vast zodra je een knop koos, waardoor je die niet kon wijzigen.
- Een set van Windows verloor bij het opslaan op de Mac de keuzes voor bevestiging, plakplek en administrator.

## 1.0 (22-12-2026)

Eerste macOS-versie, met dezelfde functies als de Windows-versie 1.9.3.
