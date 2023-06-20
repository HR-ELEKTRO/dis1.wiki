<!-- LTeX: language=nl -->
# Software benodigd voor de herkansingsopdrachten van DIS10 kwartaal 2022-2023

## MATLAB

We gaan ervan uit dat je MATLAB al op je pc hebt geïnstalleerd. Als dit niet het geval is kun je een installatiehandleiding vinden in het Team EAS-ELE_DIS10_2022-2023 onder Bestanden/Lesmateriaal/Matlab_instructies. Let erop dat je de DSP System Toolbox en Fixed-Point Designer van MATLAB hebt geïnstalleerd of toevoegt bij de installatie.

## Soundcard Oscilloscope

We gaan dit programma gebruiken om de DSP-algoritmen die we gaan implementeren op de CC3220S Launchpad te testen. Deze software bevat niet alleen een oscilloscoop maar ook een functiegenerator.

Je kunt deze software downloaden vanaf: [https://www.zeitnitz.eu/scope_en](https://www.zeitnitz.eu/scope_en). De installatie wijst zichzelf.

## Qt Creator

We gebruiken deze herkansing een andere versie van Qt Creator dan de versie die bij [opdracht 4](https://bitbucket.org/HR_ELEKTRO/dis10/wiki/Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis_ebook.pdf) in (week 6) van het practicum gebruikt is. **We adviseren je om deze versie te verwijderen!**

We gebruiken bij deze herkansing versie 6.5.1 van Qt Creator om audiofilters een PID-regelaar in C op de pc te ontwikkelen. We gebruiken de open source variant. De online installer kun je downloaden van: [https://www.qt.io/download-qt-installer](https://www.qt.io/download-qt-installer).

Klik op Download en sla het bestand qt-unified-windows-x64-4.6.0-online.exe op. Run dit bestand om de installatie te starten. Je bent verplicht om een account aan te maken:

![](Qt02.png)

Klik op Next. Nadat je het email adres hebt geverifieerd (door te klikken op een link die je per mail hebt ontvangen) kun je nogmaals op Next klikken om verder te gaan.

![](Qt03.png)

Geef aan dat je de Open Source variant wil gebruiken en klik op Next. Klik vervolgens nogmaals op Next.

Geef aan of je gebruiksstatistieken wilt versturen naar Qt. Klik op Next. Klik vervolgens nogmaals op Next.

Selecteer de Custom installation:

![](Qt04.png)

Klik op Next. Selecteer onder **Qt 6.5.1**: **MinGW 11.2.0 64-bit** en selecteer bij **Additional Libraries** **Qt Charts** en **Qt Multimedia**:

![](Qt05_herk.png)

Selecteer onder **Developer and Designer Tools**: **Qt Creator 10.0.2**, **Qt Creator 10.0.2 CDB Debugger Support**, **Debugging Tools for Windows**, **CMake 3.24.2** en **Ninja 1.10.2**. Klik op Next. 

![](Qt06_herk.png)

Stem in met de license Agreement en klik op Next. Klik nogmaals op Next en tot slot op Install.

## VB-CABLE Virtual Audio Device

We gebruiken deze software om een programma dat audio produceert te verbinden met een programma dat audio verwerkt, zonder de audio hardware van de pc te gebruiken.

Je kunt deze software downloaden vanaf: [https://www.vb-audio.com/Cable/index.htm](https://www.vb-audio.com/Cable/index.htm). De installatie wijst zichzelf.