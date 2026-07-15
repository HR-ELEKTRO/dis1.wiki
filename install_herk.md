<!-- LTeX: language=nl -->
# Software benodigd voor de herkansingsopdrachten van DIS10 kwartaal 4

## MATLAB

We gaan ervan uit dat je MATLAB al op je pc hebt geïnstalleerd. Als dit niet het geval is kun je een installatiehandleiding vinden in het Team EAS-ELE_DIS10 onder Bestanden/Lesmateriaal/Matlab_instructies. Let erop dat je de DSP System Toolbox en Fixed-Point Designer van MATLAB hebt geïnstalleerd of toevoegt bij de installatie.

## Soundcard Oscilloscope

We gaan dit programma gebruiken om de DSP-algoritmen die we gaan implementeren op de pc te testen. Deze software bevat niet alleen een oscilloscoop maar ook een functiegenerator.

Je kunt deze software hier downloaden: [https://bitbucket.org/HR_ELEKTRO/dis10/downloads/scope_146.exe](https://bitbucket.org/HR_ELEKTRO/dis10/downloads/scope_146.exe). De installatie wijst zichzelf.

## Qt Creator

We gebruiken deze herkansing andere componenten Qt Creator dan de versie die bij [opdracht 4](https://github.com/HR-ELEKTRO/dis1/wiki/Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis_ebook.pdf) in (week 6) van het practicum gebruikt is. **We adviseren je om deze versie te verwijderen!**

We gebruiken bij deze herkansing Qt Creator om audiofilters een PID-regelaar in C op de pc te ontwikkelen. We gebruiken de open source variant. De online installer kun je downloaden van: [https://www.qt.io/download-qt-installer](https://www.qt.io/download-qt-installer).

Sla het bestand qt-online-installer-windows-x64-X.X.X.exe op. Run dit bestand om de installatie te starten. 

![](Qt01.png)

Klik op *Next*.

![](Qt01_1.png)

Je bent verplicht om een account aan te maken, klik op *Sign Up*:

![](Qt02.png)

Klik op Next. Nadat je het email adres hebt geverifieerd (door te klikken op een link die je per mail hebt ontvangen) kun je nogmaals op Next klikken om verder te gaan.

![](Qt02_1.png)

Geef aan of je gebruiksstatistieken wilt versturen naar Qt. Klik op Next.

![](Qt03.png)

Geef aan dat je de Open Source variant wil gebruiken en klik op Next. 

Selecteer de Custom installation voor **Qt 6.X.X**:

![](Qt04.png)

Klik op Next. Selecteer onder **de laatste versie van Qt 6.X.X**: **MinGW X.X.X 64-bit** en selecteer bij **Additional Libraries** **Qt Charts** en **Qt Multimedia**:

![](Qt05_herk.png)

Selecteer onder **Developer and Designer Tools**: **Qt Creator X.X.X**, **Qt Creator X.X.X CDB Debugger Support**, **Debugging Tools for Windows**, **CMake X.X.X** en **Ninja X.X.X**. Klik op Next. 

![](Qt06_herk.png)

![](Qt05.png)

Onder Build Tools en Qt Creator zijn al een aantal tools al geselecteerd. Verander daar niets aan. Klik op Next. 

Stem in met de license Agreement en klik op Next. Klik nogmaals op Next.

Vink de optie Associate common file types with Qt Creator aan en klik op Next. Klik tot slot op Install.

![](Qt06.png)

## VB-CABLE Virtual Audio Device

We gebruiken deze software om een programma dat audio produceert te verbinden met een programma dat audio verwerkt, zonder de audio hardware van de pc te gebruiken.

Je kunt deze software downloaden vanaf: [https://www.vb-audio.com/Cable/index.htm](https://www.vb-audio.com/Cable/index.htm). De installatie wijst zichzelf.