 **Schritte**, die am Luhn-Algorithmus beteiligt sind
 Lassen Sie uns den Algorithmus an einem **Beispiel** verstehen:
 Betrachten wir das Beispiel einer **Kontonummer** "79927398713".

**Schritt 1 -**  Ausgehend von der äußersten rechten Ziffer verdoppeln Sie den Wert jeder zweiten Ziffer,

![](https://github.com/killuahh/-Luhn-Algorithmus/blob/master/gfgedit-300x60.png)

**Schritt 2 -** Wenn die Verdoppelung einer Zahl eine zweistellige Zahl ergibt, d.h. größer als 9 (z.B. 6 × 2 = 12), dann addieren Sie die Ziffern des Produkts (z.B. 12: 1 + 2 = 3, 15: 1 + 5 = 6), um eine einstellige Zahl zu erhalten.

![](https://github.com/killuahh/-Luhn-Algorithmus/blob/master/gfg3-3-300x81.png)

**Schritt 3 -** Nehmen Sie nun die Summe aller Ziffern.

![](https://github.com/killuahh/-Luhn-Algorithmus/blob/master/SummeZiffern.png)

**Schritt 4 -** Wenn das Gesamtmodulo 10 gleich 0 ist (wenn die Summe auf Null endet), dann ist die Zahl gemäß der Luhn-Formel gültig; andernfalls ist sie nicht gültig.

![](https://github.com/killuahh/-Luhn-Algorithmus/blob/master/gfg2-2-300x101.png)