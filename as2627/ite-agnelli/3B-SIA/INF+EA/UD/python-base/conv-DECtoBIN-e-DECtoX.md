# Convertitore DECtoBIN e DECtoX

## Consegna

- **Parte #01**: Realizzare un programma Python che prenda in input un numero decimale e ne restituisca la sua rappresentazione binaria.
- **Parte #02**: Realizzare un **_nuovo_ programma Python** che estenda quanto realizzato per la _parte \#01_ ad altre basi di output: deve essere possibile convertire lo stesso numero anche in base 8 (ottale, OCT) e in base 16 (esadecimale, HEX).

## Qualche richiamo teorico

### 01. Conversione DECtoBIN

È possibile passare da base 10 (_10 cifre disponibili, 0-9_) alla base 2 (_2 cifre disponibili, 0-1_) mediante l'algoritmo delle **divisioni successive**: preso un numero, lo divido per 2 finché questo non diventa 0. Ad ogni divisione memorizzo il resto ottenuto (che può valere soltanto 0 o 1), e quando ho finito di dividere ottengo il numero convertito leggendo la sequenza di resti in ordine inverso.  

Per esempio: prendiamo il numero 14 in base 10.

- *Iterazione 1*: 
	1. \\(14\ \%\ 2 = \mathbf{0}\\) 
	2. \\(14\ //\ 2 = 7\\) 
		- _7 è maggiore di 0? Sì_, _continuo a dividere_ 
- *Iterazione 2*: 
	1. \\(7\ \%\ 2 = \mathbf{1}\\)  
	2. \\(7\ //\ 2 = 3\\)  
		- _3 è maggiore di 0? Sì,_ _continuo a dividere_
- *Iterazione 3*: 
	1. \\(3\ \%\ 2 = \mathbf{1}\\) 
	2. \\(3\ //\ 2 = 1\\) 
		- _1 è maggiore di 0? Sì, continuo a dividere_
- *Iterazione 4*: 
	1. \\(1\ \%\ 2 = \mathbf{1}\\) 
	2. \\(1\ //\ 2 = 0\\) 
		- _0 è maggiore di 0?_ **No, mi fermo** 

**Leggendo i resti al contrario, ottengo che 14 _base 10_ = 1110 _in base_ 2**  

### 02. Conversione DECtoX

Il ragionamento precedente (_algoritmo delle divisioni successive_) può essere esteso a qualunque base, compresa base 8 e base 16. 

Note: **Non dovremo più dividere per 2, ma dividere per la base in cui vogliamo effettuare la conversione**. 

A differenza della base 2, in base 8 abbiamo 8 cifre disponibili (da 0 a 7). Cosa succede in base 16, dove abbiamo 16 cifre disponibili? Se noi conosciamo soltanto 10 cifre, quale simbolo possiamo utilizzare per rappresentare le cifre mancanti? La risposta a questa domanda sta nell'alfabeto: dopo 0-9 si utilizza 
- **A** per codificare **10**, 
- **B** per codificare **11**, 
- **C** per codificare **12**, 
- ..., 
- **F** per codificare **15**.   

Per esempio, il numero "F" corrisponde a "15" in base 10, e se faccio + 1 ottengo il numero 10 in base 16 che corrisponde a 16 in base 10.