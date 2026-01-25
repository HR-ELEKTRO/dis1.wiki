<!-- LTeX: language=nl -->
# Software benodigd voor de Hardware opdrachten van DIS10 kwartaal 4

## MATLAB

We gaan ervan uit dat je MATLAB al op je pc hebt geïnstalleerd. Als dit niet het geval is kun je een installatiehandleiding vinden in het Team EAS-ELE_DIS10 onder Bestanden/Lesmateriaal/Matlab_instructies. 
Let erop dat je de DSP System Toolbox en Fixed-Point Designer van MATLAB hebt geïnstalleerd of toevoegt bij de installatie.

## Code Composer Studio (CCS)

We gaan de DSP algoritmes implementeren op de CC3220S Launchpad. Hiervoor gebruiken we de *Integrated Development Environment* (IDE) Code Composer Studio **versie 12.4**.

Je kunt deze IDE gebruiken onder Windows, Linux en macOS.
Deze handleiding beschrijft hoe je CCS installeert op Windows.

1. Download de versie 12.4 van CCS van [https://www.ti.com/tool/download/CCSTUDIO/12.4.0](https://www.ti.com/tool/download/CCSTUDIO/12.4.0).
   Je kunt kiezen tussen de *offline* of *web installer*. 
   Onze ervaring is dat de eerste (offline) versie vaak sneller werkt.
   Deze handleiding gaat ervan uit dat je de offline versie download (dat is een zip-file).

2. Pak de zip-file uit in een willekeurig directory.

3. Voer het bestand *CCS12.4.0.00007_win64.exe* uit.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_01.png)

4. Klik op *Next*, accepteer de licentie en klik vervolgens op *Next*.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_02.png)

5. Er worden enkele checks uitgevoerd.
   Volg eventuele aanwijzingen op en klik vervolgens op *Next*.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_04.png)

6. Accepteer het voorgestelde installatiedirectory door op *Next* te klikken.
   Wij adviseren je om het default door CCS gekozen directory te gebruiken.
   Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_05.png)

7. Kies voor een *Custom Installation* door op *Next* te klikken.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_06.png)

8. Vink ***alleen*** *MSP430 ultra-low power MCUs* en *SimpleLink™ Wi-Fi® CC32xx Wireless MCUs* aan:

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_07.png)

9.  Klik op *Next*.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_09.png)

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_10.png)

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_11.png)

10. Klik nog een aantal keer op *Next* en uiteindelijk op *Finish* om de installatie af te ronden.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_13.png)

Start je pc opnieuw op, als daarom gevraagd is.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_CCS_12_4_12.png)

Als je CCS opstart moet je een zogenoemde workspace kiezen.
Let er op dat er **geen spaties** in de padnaam van de workspace mogen voorkomen! 

## SimpleLink CC32XX SDK 6.10

We gaan de DSP algoritmes implementeren op de CC3220S Launchpad. Hiervoor hebben we de SimpleLink CC32XX *Software Development Kit* (SDK) nodig **versie 6.10**.

1. Download versie 6.10 van de SimpleLink CC32XX SDK van [https://bitbucket.org/HR_ELEKTRO/dis10/downloads/simplelink_cc32xx_sdk_6_10_00_05.exe](https://bitbucket.org/HR_ELEKTRO/dis10/downloads/simplelink_cc32xx_sdk_6_10_00_05.exe).

2. Voer het bestand *simplelink_cc32xx_sdk_6_10_00_05.exe* uit.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_SDK_6_10_01.png)

3. Klik op *Next*, accepteer de licentie en klik vervolgens op *Next*.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_SDK_6_10_02.png)

4. Accepteer het voorgestelde installatiedirectory door op *Next* te klikken.
   Wij adviseren je om het default door CCS gekozen directory te gebruiken.
   Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_SDK_6_10_03.png)

5. Klik nog een keer op *Next* en uiteindelijk op *Finish* om de installatie af te ronden.

![](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Install_SDK_6_10_04.png)

![](Install_SDK_6_10_05.png)

## Soundcard Oscilloscope

Je kunt dit programma gebruiken om de DSP algoritmes die we gaan implementeren op de CC3220S Launchpad te testen.
Deze software bevat niet alleen een oscilloscoop maar ook een functiegenerator.

Als je ook buiten het lab aan het DIS10 practicum wilt werken, dan kun je deze software downloaden vanaf: <!--[https://www.zeitnitz.eu/scope_en](https://www.zeitnitz.eu/scope_en)-->[https://bitbucket.org/HR_ELEKTRO/dis10/downloads/scope_146.exe](https://bitbucket.org/HR_ELEKTRO/dis10/downloads/scope_146.exe).
De installatie wijst zichzelf.

Een handleiding voor het opnemen van de frequentierespons van een filter m.b.v. dit programma op een school-pc en een functiegenerator in het lab vind je hier: [Meten_frequentierespons_filter.pdf](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Opdrachten/Hardware_Opdrachten/Meten_frequentierespons_filter.pdf).

## Qt Creator

We gebruiken bij [opdracht 4](https://bytebucket.org/HR_ELEKTRO/dis10/wiki/Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis_ebook.pdf) in (week 4.6) Qt Creator om een PID-regelaar in C op de pc te ontwikkelen.
De installatiehandleiding vind je [hier](install_qt.md).