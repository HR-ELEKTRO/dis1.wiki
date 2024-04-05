<!-- LTeX: language=nl -->
# DIS10 - Digitale Systemen 1

Dit repository is bedoeld voor studenten en docenten van de opleiding Elektrotechniek van de Hogeschool Rotterdam en wordt gebruikt om studiemateriaal voor de cursus "DIS10 - Digitale Systemen 1" te verspreiden.

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://bitbucket.org/HR_ELEKTRO/dis10/issues) aan.

**Let op! Documenten kunnen lopende de cursus nog aangepast worden.**

[TOC]

## Cursushandleiding

- [Cursushandleiding\_DIS10.pdf](Cursushandleiding/Cursushandleiding_DIS10.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding\_DIS10\_ebook.pdf](Cursushandleiding/Cursushandleiding_DIS10_ebook.pdf) om online te bekijken.

## Voor je begint: pas je browserinstellingen aan!

In de pdf-bestanden die je op deze wiki vindt, wordt veel gebruik gemaakt van links naar specifieke locaties in andere pdf-bestanden. Om dit te laten werken is het nodig om je browserinstellingen aan te passen.

- Microsoft Edge: Installeer deze extensie: [https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi](https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi).

- Google Chrome: Installeer deze extensie: [https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl](https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl).

- Firefox: Type `about:config` in de adresbalk, zoek naar `browser.download.open_pdf_attachments_inline` en  zet deze optie op `true`.

## Kwartaal 3

### Weekplanning

<!-- Tabellen gefatsoeneerd met https://marketplace.visualstudio.com/items?itemName=TakumiI.markdowntable. Gebruik ALT+Z om linewrap uit te zetten. -->

| Week                      | Presentatie                                                                                                                  | Huiswerk / Opdracht                                                                                                                                            | Opgaven uit boek                                                                                                                                                     | Oefenopgaven                                                                                                                                                                                                          | Overige                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 Theorie                 | [Pres\_WK1](Presentaties/DIS10_WK1.pdf), [Presentatie\_Uitwerkingen\_WK1.pdf](Presentaties/Presentatie_Uitwerkingen_WK1.pdf) | [Huiswerk\_WK1](Huiswerk/Huiswerk_WK1.pdf)                                                                                                                     | [WK1_H1_opgaven.pdf](Opgaven/WK1_H1_opgaven.pdf), [WK1_H1_antwoorden.pdf](Opgaven/WK1_H1_antwoorden.pdf), [WK1_H1_uitwerkingen.pdf](Opgaven/WK1_H1_uitwerkingen.pdf) | [Oefenopgaven\_week\_1.pdf](Opgaven/Oefenopgaven_WK1.pdf), [Oefenopgaven\_week\_1\_uitwerkingen.pdf](Opgaven/Oefenopgaven_WK1_uitwerkingen.pdf)                                                                       | [Positieve en negatieve frequentie phasors demo uit de les](https://dspfirst.gatech.edu/chapters/03spect/demos/phasors/index.html), [Aliasing demo uit de les: con2dis](http://dspfirst.gatech.edu/matlab/), [Extra uitleg over aliasing](https://harrybroeders.bitbucket.io/DIS10/aliasing_demo/nyquist_demo.html), [fftplot.m](https://harrybroeders.bitbucket.io/DIS10/aliasing_demo/fftplot.m) |
| 2 Theorie                 | [Pres\_WK2](Presentaties/DIS10_WK2.pdf), [Presentatie\_Uitwerkingen\_WK2.pdf](Presentaties/Presentatie_Uitwerkingen_WK2.pdf) | [Huiswerk\_WK2](Huiswerk/Huiswerk_WK2.pdf)                                                                                                                     | [WK2_H2_opgaven.pdf](Opgaven/WK2_H2_opgaven.pdf), [WK2_H2_antwoorden.pdf](Opgaven/WK2_H2_antwoorden.pdf)                                                             |                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                    |
| 3 Theorie                 | [Pres\_WK3](Presentaties/DIS10_WK3.pdf), [Presentatie\_Uitwerkingen\_WK3.pdf](Presentaties/Presentatie_Uitwerkingen_WK3.pdf) | [Huiswerk\_WK3](Huiswerk/Huiswerk_WK3.pdf)                                                                                                                     | [WK3_H3_opgaven.pdf](Opgaven/WK3_H3_opgaven.pdf), [WK3_H3_antwoorden.pdf](Opgaven/WK3_H3_antwoorden.pdf), [WK3_H3_uitwerkingen.pdf](Opgaven/WK3_H3_uitwerkingen.pdf) |                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                    |
| 4 MATLAB online practicum | Systeemresponsies en signaaltransformaties                                                                                   | [Opdr\_1\_ebook](Opdrachten/Matlab_Opdrachten/DIS10_Matlab_Opdracht_1_ebook.pdf) of [Opdr\_1\_print](Opdrachten/Matlab_Opdrachten/DIS10_Matlab_Opdracht_1.pdf) |                                                                                                                                                                      |                                                                                                                                                                                                                       | [wannabe\_in\_la.wav](Opdrachten/Matlab_Opdrachten/wannabe_in_la.wav)                                                                                                                                                                                                                                                                                                                              |
| 5 Theorie                 | [Pres\_WK5](Presentaties/DIS10_WK5.pdf), [Presentatie\_Uitwerkingen\_WK5.pdf](Presentaties/Presentatie_Uitwerkingen_WK5.pdf) | [Huiswerk\_WK5](Huiswerk/Huiswerk_WK5.pdf)                                                                                                                     | [WK5_H4_opgaven.pdf](Opgaven/WK5_H4_opgaven.pdf), [WK5_H4_antwoorden.pdf](Opgaven/WK5_H4_antwoorden.pdf), [WK5_H4_uitwerkingen.pdf](Opgaven/WK5_H4_uitwerkingen.pdf) | [Oefenopgaven\_week\_5.pdf](Opgaven/Oefenopgaven_WK5.pdf), [Oefenopgaven_WK5_antwoorden.pdf](Opgaven/Oefenopgaven_WK5_antwoorden.pdf), [Oefenopgaven_WK5_uitwerkingen.pdf](Opgaven/Oefenopgaven_WK5_uitwerkingen.pdf) |                                                                                                                                                                                                                                                                                                                                                                                                    |
| 6 Theorie                 | [Pres\_WK6](Presentaties/DIS10_WK6.pdf), [Filter\_types\_WK6.ppxs](Presentaties/Filter_types_WK6.ppsx)                       | [Huiswerk\_WK6](Huiswerk/Huiswerk_WK6.pdf)                                                                                                                     | [WK6_H4_opgaven.pdf](Opgaven/WK6_H4_opgaven.pdf), [WK6_H4_antwoorden.pdf](Opgaven/WK6_H4_antwoorden.pdf), [WK6_H4_uitwerkingen.pdf](Opgaven/WK6_H4_uitwerkingen.pdf) | [Oefenopgaven\_week\_6.pdf](Opgaven/Oefenopgaven_WK6.pdf), [Oefenopgaven_WK6_antwoorden.pdf](Opgaven/Oefenopgaven_WK6_antwoorden.pdf), [Oefenopgaven_WK6_uitwerkingen.pdf](Opgaven/Oefenopgaven_WK6_uitwerkingen.pdf) |                                                                                                                                                                                                                                                                                                                                                                                                    |
| 7 MATLAB online practicum | Notch-filterontwerp en realisatie                                                                                            | [Opdr\_2\_ebook](Opdrachten/Matlab_Opdrachten/DIS10_Matlab_Opdracht_2_ebook.pdf) of [Opdr\_2\_print](Opdrachten/Matlab_Opdrachten/DIS10_Matlab_Opdracht_2.pdf) | [WK7_H6_voorbeeld.pdf](Opgaven/WK7_H6_voorbeeld.pdf)                                                                                                                 |                                                                                                                                                                                                                       | [inputsound.mat](Opdrachten/Matlab_Opdrachten/inputsound.mat), [dsp_assign.p](Opdrachten/Matlab_Opdrachten/dsp_assign.p), [calcparam.p](Opdrachten/Matlab_Opdrachten/calcparam.p), [addfade.p](Opdrachten/Matlab_Opdrachten/addfade.p)                                                                                                                                                             |
| 8 Theorie                 |                                                                                                                              |                                                                                                                                                                |                                                                                                                                                                      |                                                                                                                                                                                                                       | [Opgaven_per_leerdoel.pdf](Opgaven/Opgaven_per_leerdoel.pdf)                                                                                                                                                                                                                                                                                                                                       |

### Eisen en nakijkmodel verslag

- [DIS10_Verslag_1_Eisen.pdf](Verslag/DIS10_Verslag_1_Eisen.pdf) om dubbelzijdig af te drukken.
- [DIS10_Verslag_1_Eisen_ebook.pdf](Verslag/DIS10_Verslag_1_Eisen_ebook.pdf) om online te bekijken.
- [DIS10_Nakijkmodel_Verslag_1.pdf](Verslag/DIS10_Nakijkmodel_Verslag_1.pdf)

### Formuleblad

- [DIS10_Formuleblad.pdf](DIS10_Formuleblad.pdf)

### Toetsen

- [DIS10_Oefentoets.pdf](Toetsen/DIS10_Oefentoets.pdf)
- [DIS10_Oefentoets_uitwerkingen.pdf](Toetsen/DIS10_Oefentoets_uitwerkingen.pdf)
- [DIS10_toets_T3_2018-2019.pdf](Toetsen/DIS10_toets_T3_2018-2019.pdf)
- [DIS10_toets_T3_2018-2019_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2018-2019_uitwerkingen.pdf)
- [DIS10_toets_T3_2019-2020.pdf](Toetsen/DIS10_toets_T3_2019-2020.pdf)
- [DIS10_toets_T3_2019-2020_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2019-2020_uitwerkingen.pdf) met bijbehorende Excel file: [DIS10_toets_T3_2019_2020.xlsx](Toetsen/DIS10_toets_T3_2019_2020.xlsx)
- [DIS10_toets_T3_2020-2021.pdf](Toetsen/DIS10_toets_T3_2020-2021.pdf)
- [DIS10_toets_T3_2020-2021_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2020-2021_uitwerkingen.pdf)
- [DIS10_toets_T3_2021-2022.pdf](Toetsen/DIS10_toets_T3_2021-2022.pdf)
- [DIS10_toets_T3_2021-2022_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2021-2022_uitwerkingen.pdf)
- [DIS10_toets_T3_2022-2023.pdf](Toetsen/DIS10_toets_T3_2022-2023.pdf)
- [DIS10_toets_T3_2022-2023_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2022-2023_uitwerkingen.pdf)
- [DIS10_toets_T3_2023-2024.pdf](Toetsen/DIS10_toets_T3_2023-2024.pdf)
- [DIS10_toets_T3_2023-2024_uitwerkingen.pdf](Toetsen/DIS10_toets_T3_2023-2024_uitwerkingen.pdf)
- 

### Extra studiemateriaal

- [Foutjes die gevonden zijn in het boek *Inleiding Digitale Signaalbewerking*](Foutjes_in_boek.md).
- [Antwoorden boek Digitale signaalbewerking in het Zweeds.](http://www.cse.chalmers.se/~svenk/dig_sign/exempel/lf_facit.pdf)
- Eenvoudige uitleg van de formule van Euler: [e tot de pi i voor dummies](https://www.youtube.com/watch?v=-dhHrg-KbJ0).
- [MATLAB Primer](https://nl.mathworks.com/help/pdf_doc/matlab/learn_matlab.pdf)
- Een eenvoudig MATLAB-script om het effect van polen en nulpunten in het Z-vlak op de frequentieresponsie te bekijken: [zpgui.m](https://bitbucket.org/HR_ELEKTRO/dis10/raw/master/Oefenopgaven_en_Huiswerk/progs/zpgui.m) en [plot_z_surface.m](https://bitbucket.org/HR_ELEKTRO/dis10/raw/master/Oefenopgaven_en_Huiswerk/progs/plot_z_surface.m).
- Een uitgebreid programma om digitale filters te ontwerpen: [http://www.micromodeler.com/dsp/](http://www.micromodeler.com/dsp/).

## Kwartaal 4

### Dictaat Digitale Regelsystemen

- [Dictaat\_DIS10.pdf](Dictaat/Dictaat_DIS10.pdf) om dubbelzijdig af te drukken. 
- [Dictaat\_DIS10\_ebook.pdf](Dictaat/Dictaat_DIS10_ebook.pdf) om online te bekijken. 

### Weekplanning

| Week               | Titel                 | Presentatie                                      | Opdracht                                                                                        | Opdracht om af te drukken                                                                     | Overige                                                                                                                                                                                                                                                                                                                          |
| ------------------ | --------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HT2 Thuis          | Introductie           |                                                  | [Opdr\_0\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_0_school_ebook.pdf) | [Opdr\_0\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_0_school.pdf)     |                                                                                                                                                                                                                                                                                                                                  |
| 1 Lab              | Input, output en echo | [WK4_1.pdf](Presentaties/DIS10_WK4_1_school.pdf) | [Opdr\_1\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_1_school_ebook.pdf) | [Opdr\_1\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_1_school.pdf)     | [line_in_2_line_out_6_10.zip](Opdrachten/Hardware_Opdrachten/line_in_2_line_out_6_10.zip) voor CCS12.x en SDK 6.10                                                                                                                                                                                                               |
| 2 Lab              | FIR-filters           | [WK4\_2.pdf](Presentaties/DIS10_WK4_2.pdf)       | [Opdr\_2\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_2_school_ebook.pdf) | [Opdracht\_2\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_2_school.pdf) | [DIS10_Klas_A_FIR_Filterspecs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_A_FIR_Filterspecs.pdf) en [DIS10_Klas_B_FIR_Filterspecs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_B_FIR_Filterspecs.pdf)                                                                                                                       |
| 3 Lab              | IIR-filters           |                                                  | [Opdr\_3\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_3_school_ebook.pdf) | [Opdracht\_3\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_3_school.pdf) | [DIS10_Klas_A_IIR_Filterspecs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_A_IIR_Filterspecs.pdf) en [DIS10_Klas_B_IIR_Filterspecs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_B_IIR_Filterspecs.pdf)                                                                                                                       |
| 4 Theorie          |                       | [WK4\_4.pdf](Presentaties/DIS10_WK4_4.pdf)       |                                                                                                 |                                                                                               |                                                                                                                                                                                                                                                                                                                                  |
| 5 Theorie          |                       | [WK4\_5.pdf](Presentaties/DIS10_WK4_5.pdf)       |                                                                                                 |                                                                                               | [WK4_5_handout1.pdf](Presentaties/DIS10_WK4_5_handout1.pdf), [WK4_5_handout2.pdf](Presentaties/DIS10_WK4_5_handout2.pdf), [WK4_5_handout3.pdf](Presentaties/DIS10_WK4_5_handout3.pdf)                                                                                                                                            |
| 6 Online practicum | Temperatuur-regelaar  |                                                  | [Opdr\_4\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis_ebook.pdf)  | [Opdr\_4\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_4_thuis.pdf)      | Deze opdracht wordt door iedereen thuis uitgevoerd, hierbij maak je gebruik van het programma Qt Creator. Een installatiehandleiding vind je [hier](install.md). **Zorg dat je Qt Creator vóór deze les geïnstalleerd hebt.** [TempWeerstand.zip](Opdrachten/Hardware_Opdrachten/TempWeerstand.zip)                              |
| 7 Lab              | Pingpong-regelaar     |                                                  | [Opdr\_5\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_5_school_ebook.pdf) | [Opdr\_5\_print.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_5_school.pdf)     | [pingpong_6_10.zip](Opdrachten/Hardware_Opdrachten/pingpong_6_10.zip), [pingpong_5_30.zip](Opdrachten/Hardware_Opdrachten/pingpong_5_30.zip), [DIS10_Klas_A_PID_specs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_A_PID_specs.pdf) en [DIS10_Klas_B_PID_specs.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Klas_B_PID_specs.pdf) |
| 8 Lab              |                       |                                                  |                                                                                                 |                                                                                               |                                                                                                                                                                                                                                                                                                                                  |

### Eisen en nakijkmodel verslag

- [DIS10_Verslag_2_Eisen.pdf](Verslag/DIS10_Verslag_2_Eisen.pdf) om dubbelzijdig af te drukken.
- [DIS10_Verslag_2_Eisen_ebook.pdf](Verslag/DIS10_Verslag_2_Eisen_ebook.pdf) om online te bekijken.
- [DIS10_Nakijkmodel_Verslag_2.pdf](Verslag/DIS10_Nakijkmodel_Verslag_2.pdf)

### Extra studiemateriaal

- [Fixed-point_berekeningen.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Fixed-point_berekeningen.pdf) om dubbelzijdig af te drukken.
- [Fixed-point_berekeningen_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Fixed-point_berekeningen_ebook.pdf) om online te bekijken.
- Extra informatie over [het ontwikkelen van een IIR-filter met een fixed-point implementatie](https://bitbucket.org/HR_ELEKTRO/dis10/wiki/IIRfilter.md).
- Een handig programma genaamd SerialPlot om de waarden die via de UART naar de pc gestuurd worden real-time in een grafiek te plotten: [SerialPlot - Realtime Plotting Software | Hackaday.io](https://hackaday.io/project/5334-serialplot-realtime-plotting-software).
- Extra tips en tricks voor het ontwikkelen van een PID-regelaar: [PID_tips_tricks.pdf](Opdrachten/Hardware_Opdrachten/PID_tips_tricks.pdf).
- Handleiding voor het opnemen van de frequentierespons van een filter m.b.v. een functiegenerator en een school-pc in het lab: [Meten_frequentierespons_filter.pdf](Opdrachten/Hardware_Opdrachten/Meten_frequentierespons_filter.pdf).

## Herkansing

Het theoretische deel kan herkanst worden door deel te nemen aan het herkansingstentamen in week HT3. Beide praktische delen kunnen herkanst worden door de betreffende herkansingsopdrachten te maken.

### Benodigde software

De herkansingsopdrachten worden thuis uitgevoerd, hierbij maak je gebruik van verschillende programma's. Een installatiehandleiding vind je [hier](install_herk.md).

### Herkansingsopdrachten

| #   | Titel                               | Om af te drukken                                                                                        | Om online te lezen                                                                                                   | Benodigde bestanden                                                                                                                                                                                                                                                             |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Notch FIR-filter en echo IIR-filter | [DIS10\_Matlab\_Opdracht\_H1.pdf](Opdrachten/Matlab_Herkansing_Opdrachten/DIS10_Matlab_Opdracht_H1.pdf) | [DIS10\_Matlab\_Opdracht\_H1\_ebook.pdf](Opdrachten/Matlab_Herkansing_Opdrachten/DIS10_Matlab_Opdracht_H1_ebook.pdf) | [dsp_assign.p](Opdrachten/Matlab_Herkansing_Opdrachten/dsp_assign.p) [addfade.p](Opdrachten/Matlab_Herkansing_Opdrachten/addfade.p) [calcparam.p](Opdrachten/Matlab_Herkansing_Opdrachten/calcparam.p) [inputsound.mat](Opdrachten/Matlab_Herkansing_Opdrachten/inputsound.mat) |
| 2   | filters                             | [DIS10\_Hardware\_opdracht\_H2.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_H2.pdf)      | [DIS10\_Hardware\_opdracht\_H2\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_H2_ebook.pdf)      |                                                                                                                                                                                                                                                                                 |
|     | regelaar                            | [DIS10\_Hardware\_opdracht\_H3.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_H3.pdf)      | [DIS10\_Hardware\_opdracht\_H3\_ebook.pdf](Opdrachten/Hardware_Opdrachten/DIS10_Hardware_Opdracht_H3_ebook.pdf)      | [Drukvat.zip](Opdrachten/Hardware_Opdrachten/Drukvat.zip)                                                                                                                                                                                                                       |

### Verslag herkansing eisen

- [DIS10\_Verslag\_1\_Herk\_Eisen.pdf](Verslag/DIS10_Verslag_1_Herk_Eisen.pdf) om dubbelzijdig af te drukken.
- [DIS10\_Verslag\_1\_Herk\_Eisen\_ebook.pdf](Verslag/DIS10_Verslag_1_Herk_Eisen_ebook.pdf) om online te bekijken.
- [DIS10\_Verslag\_2\_Herk\_Eisen.pdf](Verslag/DIS10_Verslag_2_Herk_Eisen.pdf) om dubbelzijdig af te drukken.
- [DIS10\_Verslag\_2\_Herk\_Eisen\_ebook.pdf](Verslag/DIS10_Verslag_2_Herk_Eisen_ebook.pdf) om online te bekijken.