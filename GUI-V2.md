Nach Beginn des Projektes kamen wir schnell zu dem Schluss, dass die Umsetzung doch anders besser funktioniert als ursprünglich angenommen. Nachdem wir uns dazu entschlossen haben, MVVM zu verwenden, wurde auch die GUI noch einmal angepasst. Deshalb gibt es eine GUI V2.

## Grundlegendes Konzept 

Grundlegend wollten wir immer noch dabei bleiben, dass es ein Main Window gibt, von dem man auf Unterfenster kommt. Der Aufbau sollte dabei simpel bleiben, um das Hauptaugenmerk erst mal bei den Funktionen zu belassen. Trotzdem sollten die Seiten übersichtlich bleiben. Mit diesen Ansprüchen sind wir auf folgendes Main Window gekommen:

<img src="https://github.com/user-attachments/assets/c0d69320-c9e4-466a-a4c7-ab5dc34f5629" alt="grafik" width="400"/>

Von diesem aus ist es Möglich Rezepte, Kategorien und Zutaten sich anzeigen zu lassen, wodurch man eine gute Übersicht erlangt, über das was einem zur Verfügung steht.

## Einzelnen Funktionen

Wenn Rezepte/Zutaten/Kategorien hinzugefügt werden sollen öffnet sich jeweils ein Unterfenster in welchem alle benötigeten Informationen abgefragt werden. Nach öffnen dieses ist es auch nicht mehr möglich am Main Window etwas zu machen. Die Abfrage sieht dann wie folgt aus (am Beispiel Rezepte):

<img src="https://github.com/user-attachments/assets/49f6504f-9e55-4b66-8b81-3f05de831888" alt="graphik" width="400"/>

Durch den selbst erstellten UserControll sehen die Fenster für Kategorien und Zutaten sehr ähnlich aus, und durch den grauen Platzhalter wird man noh einmal mehr aufmerksam gemacht mit welchem Inhalt das Feld gefüllt werden soll, so dass es zu weniger Fehleinträgen kommt.

Für die Zutaten gibt es das kleine Dreieck, welches ein Fenster öffnet in dem man noch einmal gesondert nach den Zutaten suchen kann (linkes Feld) und dazu noch eine Menge (rechtes Feld) eingeben kann. Auch hier haben wir das so gewählt weil wir uns dadurch erhoffen eine bessere Übersichtlichkeit für den Nutzer zu wahren.

<img src="https://github.com/user-attachments/assets/4172d767-22f7-4700-9569-41debf0e2bbf" alt="graphik" width="400"/>

## User Controlls 

Wir haben uns für zwei UserControls entschieden. Einmal für eine Eingabeleiste in den Add Fenstern, da diese alle gleich aufgebaut sind und uns somit mit möglichst wenig aufwand etwas einheitliches gegeben ist. 

<img scr="https://github.com/user-attachments/assets/237576b7-a056-40e2-ba54-c5ce50cb0098" alt="graphik" width="400"/>

Der Zweite User Control ist das kleine Dreieck welches auch vor allem in den Add Windows seine Anwendung, auch hier weil wir ihn öfter verbauen müssen, aber auch weil die implementierung der Funktion etwas ausführlicher ist und man sich somit eine Menge aufwand spart das darüber zu machen.

<img scr="https://github.com/user-attachments/assets/44c3b877-4f2c-4209-8a18-d5c5b0892dc7" alt="graphik" width="400"/>




