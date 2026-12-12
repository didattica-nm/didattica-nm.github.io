# Esercizi di CSS / parte 2

## 00. Preparazione

Warning: tutte le seguenti richieste fanno riferimento agli esercizi di HTML descritti alla corrispondente consegna, il cui link è raggiungibile [qui](e01-HTML.md).

- **Per ciascun file `.html`**, 
	- crea un file CSS per ogni pagina 
	- collegalo nel `head`, 
		- per esempio `<link rel="stylesheet" href="chi-sono.css">`.
- In `chi-sono.html` assegna alle sei `section` questi `id`: `intestazione`, `su-di-me`, `istruzione`, `esperienze`, `progetti`, `lingue`.
- Aggiungi le classi indicate nei singoli esercizi.
- Chiama `enciclopedia.html` la pagina dell'esercizio HTML#04, che non ha un nome nella consegna.

### Per la consegna

**Crea una cartella diversa per ogni esercizio, chiamandola `<COGNOME>_<NOME>_css<numero-esercizio>"`** (*sostituisci con le informazioni corrette*). 

Warning: Consegnare una cartella `zip` contenente tutte le cartelle degli esercizi svolti.

## E#01 - Curriculum: chi-sono.html

### 01. L'intestazione

Aggiungi `class="contatti"` al blocco dei contatti e `class="foto"` all'immagine.

- Il nome (`h1`) è tutto maiuscolo e blu scuro.
- I contatti sono in corsivo e grigi.
- La foto è larga 150px, rotonda, con un bordo di 4px.
- I collegamenti si sottolineano solo al passaggio del mouse.

### 02. Le sei sezioni

- Dai a ogni `section` 20px di padding e 30px di margine inferiore.
- Separa le sezioni con un bordo inferiore grigio.
- Rendi tutti gli `h2` maiuscoli, colorati e con peso 600.

### 03. Le schede di studio, lavoro e progetti

Aggiungi `class="periodo"` a periodi e date, `class="ruolo"` ai ruoli.

- Ogni `article` di `istruzione`, `esperienze` e `progetti` ha un bordo sinistro di 4px.
- Dai agli stessi `article` 16px di padding a sinistra e 20px di margine inferiore.
- Periodi e date sono piccoli, grigi e in corsivo.
- Il ruolo è in grassetto.

### 04. La tabella delle lingue

Nella lingua straniera, presenta i livelli con questa tabella (cambia i valori con i tuoi).

```html
<table>
  <thead>
    <tr><th>Abilità</th><th>Livello</th></tr>
  </thead>
  <tbody>
    <tr><td>Ascolto</td><td>B2</td></tr>
    <tr><td>Lettura</td><td>C1</td></tr>
    <tr><td>Scrittura</td><td>B1</td></tr>
    <tr><td>Parlato</td><td>B1</td></tr>
  </tbody>
</table>
```

- Bordi singoli e 8px di padding nelle celle.
- Intestazione scura con testo bianco.
- Righe pari con sfondo chiaro.
- Livelli centrati e in grassetto.

## E#02 - Ricetta: ricetta.html

### 05. Ingredienti e procedimento

- Il titolo ha le iniziali maiuscole e l'introduzione è in corsivo.
- La lista degli ingredienti usa i quadratini, la sotto-lista i cerchi vuoti.
- I passaggi sono numerati 01, 02, 03.
- Lascia 10px sotto ogni voce.

### 06. La tabella nutrizionale

Aggiungi questa tabella in fondo alla ricetta.

```html
<table>
  <caption>Valori per porzione</caption>
  <tr><th>Nutriente</th><th>Quantità</th></tr>
  <tr><td>Energia</td><td>350 kcal</td></tr>
  <tr><td>Proteine</td><td>12 g</td></tr>
  <tr><td>Grassi</td><td>9 g</td></tr>
</table>
```

- Metti solo linee orizzontali, senza bordi verticali.
- Allinea le quantità a destra.
- Dai alla tabella una larghezza di 300px.

## E#03 - Recensione: recensione.html

### 07. La citazione

- Il `blockquote` è in corsivo, con un bordo sinistro spesso e uno sfondo chiaro.
- Ha 20px di padding e un margine di 30px sopra e sotto, 0 ai lati.

### 08. Titoli e fonti

Aggiungi `class="fonti"` alla lista dei link.

- Distingui `h1`, `h2` e `h3` con colori e pesi diversi.
- Togli i punti elenco e il rientro alla lista delle fonti.
- Dai ai link una sottolineatura punteggiata, continua al passaggio del mouse.

## E#04 - Luoghi: enciclopedia.html

### 09. La galleria

- Gli `h2` sono maiuscoli.
- Ogni immagine ha una cornice: bordo di 1px e 8px di padding.
- Lascia 20px tra immagine e descrizione.
- L'immagine dentro un link cambia colore del bordo al passaggio del mouse.

## E#05 - Homepage e mini-sito

### 10. Il menu di navigazione

Metti `class="menu"` sulla lista in `index.html`.

- Togli punti elenco, margine e padding.
- Disponi le voci in orizzontale con `display: inline-block`.
- Ogni link sembra un bottone, con bordo, padding e senza sottolineatura.

### 11. L'indice interno

Nella pagina più lunga (di solito `chi-sono.html`) metti `class="indice"` sulla lista dell'indice.

- Racchiudila in un riquadro con bordo tratteggiato.
- Usa i numeri romani minuscoli.
- Scrivi le voci in maiuscoletto con `font-variant: small-caps`.

### 12. Torna alla Home

Aggiungi `class="home"` al link in fondo alle pagine secondarie.

- Il link è maiuscolo, in grassetto e senza sottolineatura.
- Un bordo superiore lo separa dal contenuto.