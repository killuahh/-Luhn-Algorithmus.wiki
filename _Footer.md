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

> `using namespace std;` 
>   
> `// Returns true if given card number is valid`

> `bool checkLuhn(const string& cardNo)` 
> `{` 
>     `int nDigits = cardNo.length();` 
  
>     `int nSum = 0, isSecond = false;` 
>     for (int i = nDigits - 1; i >= 0; i--) { 
>   
>         int d = cardNo[i] - '0'; 
>   
>         if (isSecond == true) 
>             d = d * 2; 
>   
>         // We add two digits to handle 
>         // cases that make two digits after 
>         // doubling 
>         nSum += d / 10; 
>         nSum += d % 10; 
>   
>         isSecond = !isSecond; 
>     } 
>     return (nSum % 10 == 0); 
> } 
>   
> // Driver code 

> int main() 
> { 
>     
>    string cardNo = "79927398713"; 

>     if (checkLuhn(cardNo)) 
>         printf("This is a valid card"); 
>     else
>         printf("This is not a valid card"); 

>     return 0; 
> }

