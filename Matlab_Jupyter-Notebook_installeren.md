# Installeren van MATLAB en Jupyter-Notebook

In deze cursus maak je gebruik van een Jupyter Notebook waarin je MATLAB-code kunt uitvoeren. 
Om dit te kunnen doen moet je MATLAB installeren, Jupyter Notebook installeren en de Jupyter Notebook extensie voor MATLAB installeren. In deze handleiding wordt uitgelegd hoe je dit kunt doen.

## Installeren van MATLAB

Hogeschool Rotterdam heeft een licentie voor MATLAB. 
Je kunt MATLAB installeren op je eigen computer via je schoolaccount.

1. Ga naar [https://matlab.mathworks.com/](https://matlab.mathworks.com/) en klik op de "Sign In".
2. Maak een account aan (als je dat nog niet hebt) met je **schoolmailadres** en log in.
3. Klik op de knop 'MATLAB'.
4. Klik op de knop 'Install MATLAB'.
5. Download het gewenste bestand voor jouw besturingssysteem.
6. Open het gedownloade installatiebestand en volg de installatie-instructies:
   - Log in met je MathWorks-account tijdens de installatie.
   - Kies de pakketten en toolboxes die je wilt installeren. 
     In deze cursus maken we alleen gebruik van de **DSP System Toolbox**, de **Control Systems Toolbox** en van **Fixed-Point Designer**.
7. Wacht tot de installatie voltooid is.

## Installeren van Jupyter Notebook en de Jupyter Notebook extensie voor MATLAB

Om Jupyter Notebook en de Jupyter Notebook extensie voor MATLAB te installeren, maak je gebruik van Thonny.

1. Download en installeer Thonny via [https://thonny.org/](https://thonny.org/).
2. Open Thonny.
3. Kies het menu Tools > Manage packages...
4. Type `jupyter` in het zoekveld, druk op Search on PyPI en als de package jupyter is gevonden, klik je op de link en klik je vervolgens op Install. 
5. Installeer op dezelfde manier ook de package `jupyter-matlab-proxy`.

## Test de installatie
Je gaat nu de installatie testen met een heel eenvoudig MATLAB Juptyer Notebook.

1. Download het bestand [test.zip](https://bitbucket.org/HR_ELEKTRO/dis10/wiki/Opdrachten/Matlab_Jupyter_Notebooks/test.zip).
2. Pak het bestand uit en onthoud waar je het hebt opgeslagen.
3. Open Thonny.
4. Kies het menu Tools > Open system shell...
5. Gebruik het `cd`-commando om naar de map te navigeren waar je het bestand hebt opgeslagen. Bijvoorbeeld `cd c:\dis10`.
6. Start Jupyter Notebook met het commando `jupyter-notebook`.
7. Als het goed is wordt nu een pagina in je browser geopend met de bestanden in de map.

![](MATLAB_jupyter_01.png)

8. Klik op `test` en vervolgens op het bestand `test.ipynb`. Als het goed is wordt nu een Jupyter Notebook geopend met de eenvoudige MATLAB-code `1+1`.
9. Selecteer rechtsboven de MATLAB kernel.

![](MATLAB_jupyter_02.png)

9. Klik in de cell met de MATLAB-code en druk op Shift+Enter. Als het goed is wordt na verloop van tijd het antwoord `2` getoond.