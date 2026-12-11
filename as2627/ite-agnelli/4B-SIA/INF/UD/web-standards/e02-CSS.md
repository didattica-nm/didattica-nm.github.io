# Esercizi di CSS / parte 1

## Consegna generale

1. **Crea una cartella diversa per ogni esercizio, chiamandola `"<COGNOME>_<NOME>_css<numero-esercizio>"`** (*sostituisci con le informazioni corrette*), e inserisci in ciascuna due file: `index.html` e `style.css`.
2. Copia in `index.html` il modello qui sotto e inserisci nel `body` l'HTML di ogni esercizio.
3. Scrivi le regole in `style.css`, salva e ricarica la pagina nel browser.

> L'utilizzo di `Visual Studio Code` come ambiente di sviluppo, munito dell'estensione di `Live Server` e con l'opzione di salvataggio automatico abilitata velocizza lo sviluppo - risparmiando il salvataggio continuo delle modifiche. 

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Esercizi CSS</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- incolla qui l'HTML dell'esercizio -->
</body>
</html>
```

> Consegnare una cartella `zip` contenente tutte le cartelle degli esercizi svolti.

---
## Testo

### E#01. Il peso del carattere (font-weight)

```html
<h1>La mia ricetta preferita</h1>
<p class="leggero">Pronta in 20 minuti.</p>
<p class="importante">Contiene glutine.</p>
```

- Imposta il titolo con peso normale (400).
- Rendi `.leggero` sottile (300) e `.importante` in grassetto.

Per vedere il peso 300 serve un font che lo includa: se non noti differenze, è normale.

### E#02. Il corsivo (font-style)

```html
<p class="citazione">La semplicità è la chiave.</p>
<p>Questa parola è <em>speciale</em>.</p>
```

- Metti `.citazione` in corsivo.
- Togli il corsivo predefinito al tag `em`.

### E#03. Maiuscole e minuscole (text-transform)

```html
<h2>offerte della settimana</h2>
<p class="nome">mario rossi</p>
<p class="email">MARIO@ESEMPIO.IT</p>
```

Senza modificare l'HTML, mostra il titolo tutto maiuscolo, il nome con le iniziali maiuscole e l'email tutta minuscola.

### E#04. I colori (color)

```html
<h1>Semaforo</h1>
<p class="rosso">Fermati</p>
<p class="giallo">Attenzione</p>
<p class="verde">Vai</p>
```

- Colora `.rosso` usando un nome di colore.
- Colora `.giallo` con un codice esadecimale.
- Colora `.verde` con `rgb()`.

### E#05. Sottolineature (text-decoration)

```html
<a href="#">Vai al sito</a>
<p class="vecchio">Prezzo: 50 €</p>
<p class="nuovo">Prezzo: 30 €</p>
```

- Togli la sottolineatura al link e falla ricomparire al passaggio del mouse.
- Barra il prezzo vecchio.
- Sottolinea il prezzo nuovo con una linea ondulata verde.

---
## Liste e spaziature

### E#06. Gli elenchi (list-style)

```html
<ul class="spesa">
  <li>Pane</li>
  <li>Latte</li>
</ul>
<ol class="passi">
  <li>Accendi il forno</li>
  <li>Inforna</li>
</ol>
<ul class="menu">
  <li>Home</li>
  <li>Contatti</li>
</ul>
```

- Usa dei quadratini per `.spesa`.
- Numera `.passi` con lettere maiuscole.
- Togli i punti elenco e il rientro a `.menu`.

### E#07. Lo spazio esterno (margin)

```html
<div class="box">Primo</div>
<div class="box">Secondo</div>
```

- Dai ai box una larghezza di 200px e un colore di sfondo.
- Centrali orizzontalmente nella pagina.
- Lascia 30px in verticale tra l'uno e l'altro.

### E#08. Lo spazio interno (padding)

```html
<button>Iscriviti</button>
<div class="avviso">Hai un nuovo messaggio.</div>
```

- Dai al bottone 10px sopra e sotto, 24px ai lati.
- Dai ad `.avviso` uno sfondo chiaro e 20px su tutti i lati, tranne 40px a sinistra.

---
## Bordi e tabelle

### E#09. I bordi (border)

```html
<div class="a">Bordo pieno</div>
<div class="b">Bordo tratteggiato</div>
<div class="c">Solo a sinistra</div>
```

- `.a`: bordo continuo nero di 2px, con angoli arrotondati.
- `.b`: bordo tratteggiato rosso di 3px.
- `.c`: solo un bordo sinistro blu di 6px.
- Aggiungi a tutti un po' di padding e margin.

### E#10. La prima tabella

Usa questo HTML anche per l'esercizio 11.

```html
<table>
  <caption>Voti del primo quadrimestre</caption>
  <thead>
    <tr><th>Studente</th><th>Materia</th><th>Voto</th></tr>
  </thead>
  <tbody>
    <tr><td>Anna</td><td>Storia</td><td>8</td></tr>
    <tr><td>Luca</td><td>Inglese</td><td>7</td></tr>
    <tr><td>Sara</td><td>Scienze</td><td>9</td></tr>
    <tr><td>Marco</td><td>Arte</td><td>6</td></tr>
  </tbody>
</table>
```

- Dai un bordo di 1px alla tabella e a tutte le celle.
- Elimina il doppio bordo.
- Aggiungi 8px di padding alle celle e rendi la tabella larga il 100%.

### E#11. Una tabella più leggibile

- Dai all'intestazione uno sfondo scuro e testo bianco.
- Colora in grigio chiaro le righe pari del `tbody`.
- Evidenzia la riga sotto il mouse.
- Centra la colonna dei voti e metti il titolo (`caption`) in grassetto.

### E#12. Sfida finale: la scheda prodotto

```html
<div class="card">
  <h2>zaino da trekking</h2>
  <p class="prezzo"><span>80 €</span> 59 €</p>
  <ul>
    <li>Capacità 30 litri</li>
    <li>Impermeabile</li>
  </ul>
  <a href="#">Acquista ora</a>
</div>
```

- La card è larga 300px, centrata, con bordo, angoli arrotondati e 20px di padding.
- Il titolo ha le iniziali maiuscole.
- Il vecchio prezzo è grigio e barrato; quello nuovo è grande e in grassetto.
- L'elenco non ha punti e il link sembra un bottone.
