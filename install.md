<!-- LTeX: language=nl -->
# Software benodigd voor de Hardware opdrachten van DIS10 kwartaal 4 2021-2022

## MATLAB

We gaan ervan uit dat je MATLAB al op je pc hebt geïnstalleerd. Als dit niet het geval is kun je een installatiehandleiding vinden in het Team EAS-ELE_DIS10_2021-2022 onder Bestanden/Lesmateriaal/Matlab_instructies. Let erop dat je de DSP System Toolbox en Fixed-Point Designer van MATLAB hebt geïnstalleerd of toevoegt bij de installatie.

## Soundcard Oscilloscope

We gaan dit programma gebruiken om de DSP algoritmes die we gaan implementeren op de CC3220S Launchpad te testen. Deze software bevat niet alleen een oscilloscoop maar ook een functiegenerator.

Je kunt deze software downloaden vanaf: [https://www.zeitnitz.eu/scope_en](https://www.zeitnitz.eu/scope_en). De installatie wijst zichzelf.

## Qt Creator

We gebruiken bij [opdracht 4](https://bitbucket.org/HR_ELEKTRO/dis10/wiki/Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis_ebook.pdf) in (week 6) Qt Creator om een PID regelaar in C op de pc te ontwikkelen. We gebruiken de open source variant. De online installer kun je downloaden van: [https://www.qt.io/download-qt-installer](https://www.qt.io/download-qt-installer).

Klik op Download en sla het bestand qt-unified-windows-x86-4.3.0-1-online.exe op. Run dit bestand om de installatie te starten. Je bent verplicht om een account aan te maken:

![](Qt02.png)

Klik op Next. Nadat je het email adres hebt geverifieerd (door te klikken op een link die je per mail hebt ontvangen) kun je nogmaals op Next klikken om verder te gaan.

![](Qt03.png)

Geef aan dat je de Open Source variant wil gebruiken en klik op Next. Klik vervolgens nogmaals op Next.

Geef aan of je gebruiksstatistieken wilt versturen naar Qt. Klik op Next. Klik vervolgens nogmaals op Next.

Selecteer de Custom installation:

![](Qt04.png)

Klik op Next. Selecteer onder **Qt 6.3.0** **MinGW 11.2.0 64-bit** en selecteer bij **Additional Libraries** **Qt Charts**:

![](Qt05.png)

Onder Developer and Designer Tools zijn al een aantal tools al geselecteerd. Verander daar niets aan. Klik op Next. 

Stem in met de license Agreement en klik op Next. Klik nogmaals op Next en tot slot op Install.