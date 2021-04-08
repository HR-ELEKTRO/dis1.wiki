# Software benodigd voor de Hardware opdrachten van DIS10 kwartaal 4 2020-2021

Je kunt er dit jaar voor kiezen om de eerste drie hardware-opdrachten in het lab m.b.v. een microcontroller of thuis op een pc uit te voeren. 
Als je deze opdrachten thuis wilt uitvoeren, dan maak je gebruik van een aantal programma's: Matlab, Qt Creator, Soundcard Oscilloscope en VB-CABLE Virtual Audio Device. Een installatiehandleiding vind je hier. **Zorg dat je deze software vóór de eerste les geïnstalleerd hebt.**

## Matlab

We gaan ervan uit dat je Matlab al op je pc hebt geïnstalleerd. Als dit niet het geval is kun je een installatiehandleiding vinden in het Team EAS-ELE_DIS10_2020-2021 onder Bestanden/Lesmateriaal/Matlab_instructies. Let erop dat je de DSP System Toolbox en Fixed-Point Designer van Matlab hebt geïnstalleerd of toevoegt bij de installatie.

## Qt Creator

We gebruiken Qt Creator om audio DSP software in C op de pc te ontwikkelen. We gebruiken de open source variant. De online installer kun je downloaden van: [https://www.qt.io/download-open-source](https://www.qt.io/download-open-source). Gebruik de knop die helemaal onderaan die pagina te vinden is. Die knop ziet er zo uit:

![](Qt01.png)

Klik vervolgens op Download en sla het bestand qt-unified-windows-x86-4.0.1-1-online.exe op. Run dit bestand om de installatie te starten. Je bent verplicht om een account aan te maken:

![](Qt02.png)

Klik op Next. Nadat je het email adres hebt geverifieerd (door te klikken op een link die je per mail hebt ontvangen) kun je nogmaals op Next klikken om verder te gaan.

![](Qt03.png)

Geef aan dat je de Open Source variant wil gebruiken en klik op Next. Klik vervolgens nogmaals op Next.

Geef aan of je gebruiksstatistieken wilt versturen naar Qt. Klik op Next. Klik vervolgens nogmaals op Next.

Selecteer de Custom installation:

![](Qt04.png)

Klik op Next. Selecteer onder **Qt 5.15.2** alleen **MinGW 8.1.0 64-bit** (je kunt Qt 6 niet gebruiken omdat die *geen* support voor audio heeft, zie eventueel [hier](https://stackoverflow.com/questions/65213872/qt6-and-multimedia-module)):

![](Qt05.png)

Onder Developer and Designer Tools zijn al een aantal tools al geselecteerd. Verander daar niets aan. Klik op Next. 

Stem in met de license Agreement en klik op Next. Klik nogmaals op Next en tot slot op Install.

## Soundcard Oscilloscope

We gaan dit programma gebruiken om de DSP algoritmes die we gaan implementeren m.b.v. Qt Creator te testen. Deze software bevat niet alleen een oscilloscoop maar ook een functiegenerator.

Je kunt deze software downloaden vanaf: [https://www.zeitnitz.eu/scope_en](https://www.zeitnitz.eu/scope_en). De installatie wijst zichzelf.

## VB-CABLE Virtual Audio Device

We gebruiken deze software om een programma dat audio produceert te verbinden met een programma dat audio verwerkt, zonder de audio hardware van de pc te gebruiken.

Je kunt deze software downloaden vanaf: [https://www.vb-audio.com/Cable/index.htm](https://www.vb-audio.com/Cable/index.htm). De installatie wijst zichzelf.