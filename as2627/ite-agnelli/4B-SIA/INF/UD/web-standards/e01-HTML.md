# Esercizi introduttivi di HTML
### 1. Pagina "Chi sono"

- **Obiettivo:** prendere confidenza con la gerarchia dei titoli e la formattazione del testo.
- **Consegna:** crea un file `chi-sono.html` con:
    - Un titolo principale `<h1>` con il tuo nome. 
    - Un paragrafo introduttivo usando `<strong>` per evidenziare parole chiave ed `<em>` per dare enfasi.
    - Una linea orizzontale `<hr>` per separare le sezioni
    - Due sottotitoli `<h2>` (es. _La mia città_ e _Perché sto imparando l'HTML_) ciascuno con almeno due paragrafi `<p>`.
    - Una breve poesia o un indirizzo alla fine usando `<br>` per andare a capo senza cambiare paragrafo.
        
### 2. La tua ricetta preferita

- **Obiettivo:** padroneggiare le liste puntate, numerate e annidate.
- **Consegna:** crea `ricetta.html` con:
    - Titolo del piatto (`<h1>`) e breve introduzione (`<p>`).
    - Una sezione **Ingredienti** realizzata con una lista non ordinata (`<ul>`). _Sfida extra:_ prova a inserire una sotto-lista annidata (es. ingredienti per la base e ingredienti per il condimento).
    - Una sezione **Procedimento** realizzata con una lista ordinata (`<ol>`), dove l'ordine dei passaggi è fondamentale.
        
### 3. Recensione con fonti

- **Obiettivo:** collegare risorse esterne e strutturare un piccolo articolo.
- **Consegna:** scrivi una breve recensione di un film, un libro o un videogioco (`recensione.html`) includendo:
    - Titolo e sottotitoli ben gerarchizzati (`<h1>`, `<h2>`, `<h3>`).
    - Una frase celebre tratta dall'opera racchiusa nel tag `<blockquote>`.
    - Una lista finale di 3 link esterni (`<a>` con attributo `href`) verso pagine di approfondimento (es. Wikipedia o IMDb), facendo in modo che si aprano in una nuova scheda.
        
### 4. Mini-enciclopedia illustrata

- **Obiettivo:** gestire le immagini, gli attributi obbligatori e i link cliccabili.
- **Consegna:** crea una pagina dedicata a 3 luoghi che vorresti visitare (o 3 animali/piatti) usando:
    - Per ogni elemento: un titolo `<h2>`, un'immagine `<img>` (puoi usare immagini salvate in locale o URL dal web) con gli attributi `src`, `alt` (descrittivo) e `width` per non farle apparire enormi.
    - Un breve paragrafo descrittivo sotto ogni foto.
    - _Sfida extra:_ rendi almeno una delle immagini cliccabile inserendo il tag `<img>` all'interno di un tag `<a>`.
        
### 5. Mini-sito multipagina

- **Obiettivo:** collegare più file HTML tra loro e usare i link interni alla pagina (ancore).
- **Consegna:** unisci gli esercizi precedenti in una stessa cartella e crea una homepage `index.html`:
    - In cima alla homepage, crea un menu di navigazione usando una `<ul>` con i link ai file `chi-sono.html`, `ricetta.html` e `recensione.html`.
    - Aggiungi un link "Torna alla Home" in fondo a ciascuna pagina secondaria.
    - Nella pagina più lunga, aggiungi un piccolo indice in alto che permetta di saltare direttamente a una sezione specifica usando gli attributi `id` e i link `href="#nome-sezione"`.