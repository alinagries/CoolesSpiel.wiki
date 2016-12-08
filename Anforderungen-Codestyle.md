#Kriterien zur Projektentwicklung#

Der folgende Kriterienkatalog ist **verbindlich für alle Dateien des Abschlussprojekts** des Q3/Q4-Informatik-Leistungskurses des Lilienthal-Gymnasiums bei Herrn Beyer (2016/2017). **Dateien als Bestandteil jeglicher End- oder Zwischenfassung** des Projektes, die gegen die festgelegten Kriterien **verstoßen** , müssen entweder

1. aus der aktuellen Projektfassung **entfernt** werden, oder
2. unverzüglich der Kriterien entsprechend angepasst werden.

Es werden folgende Kriterien definiert (Ergänzungen dieser Kriterien ist zu jedem Zeitpunkt möglich):

##Begriffsdefinitionen##

1. **sinngemäß / sinnvoll** : Bezeichner oder Namen, die einen **Hinweis auf die Funktion bzw. Bedeutung** des Elementes geben („sprechende Bezeichner&quot;).
2. **Programmdatei** : Jegliche Dateien, welche durch einen (Python-) **Interpreter ausführbar** sind.
3. **Initiationsdatei** : Eine Programmdatei „ **\_\_init\_\_.py**&quot;, die der Programmordnung dient.
4. **Package** : Ein (- dem Projektordner untergeordneter -) **Ordner** , der **Dateien einer Einheit** enthält.
5. **Private Methoden / Variablen** : Methoden oder Variablen, welche Dateiintern sind und nicht direkt von außen ansprechbar sind. Eine Bearbeitung kann durch Getter und Setter erfolgen.

    *Beispiel:* `self.__posX; getX(); setX(x)`

##Programm- und Dateiordnung##

1. Jegliche Datei- und Ordnernamen sind in **englischer Sprache** zu wählen und sind ihrem Zweck **sinngemäß**. Der Name beginnt mit einem **kleinen Buchstaben oder einem Unterstrich**. Bei zusammengesetzten Wörtern beginnt jedes **neue Wort mit einem großen Buchstaben**.

    *Beispiel:* `server; client; soundsAmbient`

2. Dateien, die eine Programm- oder Material **Einheit** bilden, werden in ein eigenes **Package -** entsprechend (1) - geordnet.

    *Beispiel:* 

        <Projektordner> / <Serverordner> / [server.py, player.py];

        / <Clientordner>; / [socket.py, client.py]; / <Bildordner> / [map.png, player.png]
3. Bilddateien sollten ausschließlich im (_nicht-animierten_) **GIF-** Format vorliegen. Das **PNG** -Format ist für komplexe Grafiken zu verwenden.
4. Programmdateien sind ihrer **enthaltenen Klasse deckungsgleich oder sinngemäß** benannt.
5. Packages mit Programmdateien enthalten jeweils _eine_ Initiationsdatei.



##Implementation##

1. Programmdateien enthalten maximal eine Klasse und ggf. mehrere globale Anweisungen und Funktionen im Bereich vor der Klassendefinition.
2. Programmdateien enthalten in der ersten Zeile eine Code-Page-Zuweisung.

    *Beispiel:* `# -*- coding: cp1252 -*-`

3. Alle Klassenattribute werden im Konstruktor initialisiert.
4. Ausführbare Programmdateien enthalten eine Startanweisung im Endbereich der Datei.

    *Beispiel:* `if __name__ == __main__: # Anweisung #`

5. Initiationsdateien enthalten nur Anweisungen, die zur Initialisierung des Packages wichtig sind.

##Programmierungssyntax:##

1. Jegliche Bezeichner (Methoden-, Attribut-, Parameter-, Variablen- und Objekt-) sind in **englischer Sprache** zu wählen und sind ihrem Zweck **sinngemäß**. Der Bezeichner beginnt mit einem **kleinen Buchstaben oder einem Unterstrich**. Bei zusammengesetzten Wörtern beginnt jedes **neue Wort mit einem großen Buchstaben**.

    *Beispiel:* `height; getHeight(); update()`

2. Klassenbezeichner beginnen als Sonderfall mit einem **großen Buchstaben**.
3. **Private** Methoden und Variablen werden durch **zwei Unterstriche am Anfang des Bezeichners** gekennzeichnet.
4. Bezeichner für Getter- und Setter-Methoden für einzelne Variablen sind aus den spezifischen Prefix gefolgt vom großgeschriebenen Variablennamen zusammengesetzt.

    *Beispiel:* `x; getX()`

5. Operatoren und Zuweisungen sind von **Leerzeichen** umgeben.

    *Beispiel:* `center = width / 2; NICHT: center=width/2`

6. Nach Aufzählungszeichen folgt ein **Leerzeichen**. 

    *Beispiel:* `[1, 2, 3]`
7. **Zwischen** (Klassen- und Methoden-) Definitionen und anderen Definitionen **Leerzeilen** zu setzen.

8.Kommentare im Quelltext erfolgen mithilfe von **Zeilenkommentaren**.

    *Beispiel:* `# Here this happens!`

9. print-Aufrufe werden als Funktionsaufrufe getätigt (Komptabilität mit Python 3). 
Hierzu wird `from __future__ import print_function` getätigt.

    *Beispiel:* `print("Hello World!")`

##Importordnung##

1. Importanweisungen werden normalerweise im Bereich zwischen Dateikopf und Programmanweisungen geschrieben.
2. Ausschließlich **benutzte Module werden importiert**.
3. from-import-Anweisungen sind vor anderen import-Anweisungen zu setzen.

##Dokumentation:##

1. Längere Anweisungsabfolgen können mithilfe von Zeilenkommentaren **gegliedert** werden.
2. Methoden-, Datei- und Klassendokumentation folgen den PEP 257 -– Docstring Conventions ( [https://www.python.org/dev/peps/pep-0257/](https://www.python.org/dev/peps/pep-0257/)).
3. Am Anfang jeglicher **Klassendeklarationen** liegt ein **abgesetzter Blockkommentar mit einer Beschreibung** der jeweiligen Klasse vor.

    *Beispiel:*

        class Board:

            """

            Managing multiple Player-objects and Drop-objects in a defined space.

            """

4. Am Anfang jeglicher **nicht-privaten Methodendeklarationen** liegt ein **nicht-abgesetzter Blockkommentar mit einer Beschreibung** der jeweiligen Methode vor.

    Diese Methodendokumentation setzt sich zusammen aus

      1. einer kurzen, prägnanten Beschreibung der Methodenzielsetzung und –funktionsweise,
      2. einer Aufzählung und Beschreibung mit Typisierung der Methodenparameter,
      3. einer Auszählung und Beschreibung mit Typisierung der Methodenrückgabewerte.

    Sind keine Methodenparameter bzw. Methodenrückgabewerte vorhanden wird ein &#39;-&#39; eingefügt,
    sind mehrere vorhanden werden diese einzeln, in auftretender Reihenfolge, zeilengetrennt angeführt. In Klassenmethoden        wird hierbei der self-Parameter nicht berücksichtigt.

    Dabei ergibt sich folgendes Format:

        """
        <Beschreibung der Methode>

        parameters:     <Typ: 1. Parameter>; <Beschreibung: 1. Parameter>

                        <Typ: 2. Parameter>; <Beschreibung: 2. Parameter>

        return values:  <Typ: 1. Rückgabe>; <Beschreibung: 1. Rückgabe>

                        <Typ: 2. Rückgabe>; <Beschreibung: 2. Rückgabe>
        """

    *Beispiel:*

        def getX():

              """

              Get the Board's x-coordinate of the Player-object.

              parameters:           -

              return values:        int x-coordinate

              """

              #Anweisungen

5. In **Initiationsdateien** erfolgt im Bereich, nachfolgend dem Importbereich, ein **abgesetzter Blockkommentar mit einer Beschreibung** des jeweiligen Packages.