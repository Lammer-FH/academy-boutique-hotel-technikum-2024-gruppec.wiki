# Einzelne Files in Branch pushen

Wir haben uns darauf geeinigt, dass wir einzelne Komponenten commiten/pushen und nicht alle files. Jemand muss einen eigenen Branch generieren, um die Komponenten einzubinden. 

* Beitrag vom 03.11.24 (Tamara): Einzelne files pushen hat bei mir nicht einwandfrei funktioniert, evtl. etwas falsch gemacht?


***

# Pull in eigenen Feature Branch funktioniert nicht?

Ich habe versucht den aktuellen Stand aus dem usecase2 Branch in meinen Feature Branch zu pullen und es ergab nur Fehlermeldungen.

Mein Lösungsweg: 

**1. Wechsle zu deinem Branch:**

 ``git checkout roomView/tamara``

**2. Hole die neuesten Änderungen aus dem Remote-Repository:**

``git fetch origin``

**3. Setze meinen Branch auf denselben Stand wie usecase2:**

``git reset --hard origin/usecase2``

Dies setzt roomView/tamara lokal auf exakt denselben Stand wie usecase2 und überschreibt dabei alle bisherigen lokalen Änderungen in roomView/tamara.

**4. Pushe den aktualisierten Stand von roomView/tamara zum Remote-Repository:**

``git push -f origin roomView/tamara``

**Achtung!**

Dieser Befehl überschreibt den Remote-Branch roomView/tamara mit dem aktuellen Stand von usecase2. Stelle sicher, dass keine wichtigen Änderungen in roomView/tamara verloren gehen, die du behalten möchtest.

**Ergebnis:**

Nach diesen Schritten sind roomView/tamara und usecase2 exakt identisch, sowohl lokal als auch remote.
