Uebung 1:
In der ersten Uebung legen wir das Fundament fuer unser System: eine kleine Anwendung, doe ein Sprachmodell aufruft, ohne zu wissen, welches. Das Modell steckt hinter einer Schnittstelle und wird nur ueber die Konfiguration ausgewaehlt.

Wichtige Begriffe:
Temperature: Ein Modell erzeugt Text Token fuer Token. Fuer das naechste Token berechnet es fuer alle moeglichen Tokens eine Wahrscheinlichkeit, zum Beispiel:
"Das Wetter heute ist ..." -> schoen(50 %), gut(30%) usw...
Die Temperature beeinflusst, wie das Modell aus dieser Liste auswaehlt. Niedrige Temperatures verschaerfen die Abstaende, sodass das Modell fast immer die wahrscheinlichste Antwort waehlt.
-> Deterministisch, praezise und wiederholbar.

Hoehere Temperatures flachen die Abstaende ab, die antworten werden dadurch kreativer und vielfaeltiger, aber auch halluzienierend, unzuverlaessig, usw.

die Asuwirkungen verschiedener Temperatures sieht man bspw. in sampling.py
