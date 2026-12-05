# Esercizi introduttivi di HTML
### 01. Pagina "Chi sono - il mio curriculum vitae"

- **Obiettivo:** prendere confidenza con la gerarchia dei titoli e la formattazione del testo.
- **Consegna:** La pagina, di nome `chi-sono.html`, deve contenere queste **6 macrosezioni**, ciascuna in un proprio `section`, nell'ordine indicato:
#### 01.1  Intestazione

- Immagine del profilo, con l'attributo `alt`
- Nome e cognome del personaggio (è l'unico `h1` della pagina)
- Contatti inventati: città, email, telefono
- Almeno due collegamenti (per esempio sito personale e GitHub)
#### 01.2 Su di me

- Titolo della sezione
- Un paragrafo di presentazione di 2 o 3 frasi
#### 01.3 Istruzione e formazione

- Titolo della sezione
- **Due percorsi di studio**, ciascuno in un `article` con: periodo, titolo di studio, nome della scuola o università, breve descrizione degli argomenti
#### 01.4 Esperienze lavorative

- Titolo della sezione
- **Due esperienze**, ciascuna in un `article` con: nome dell'azienda, periodo, ruolo, breve descrizione
#### 01.5 Progetti

- Titolo della sezione
- **Due progetti**, ciascuno in un `article` con: data, nome, descrizione e un collegamento
#### 01.6 Competenze linguistiche

- Titolo della sezione
- Un `article` per la lingua madre
- Un `article` per una lingua straniera, con il livello (da A1 a C2) di ascolto, lettura, scrittura e parlato
 
#### Schema della pagina
 
```text
body
├── section      → Intestazione
├── section      → Su di me
├── section      → Istruzione e formazione
│   ├── article  → percorso 1
│   └── article  → percorso 2
├── section      → Esperienze lavorative
│   ├── article  → esperienza 1
│   └── article  → esperienza 2
├── section      → Progetti
│   ├── article  → progetto 1
│   └── article  → progetto 2
└── section      → Competenze linguistiche
    ├── article  → lingua madre
    └── article  → lingua straniera
```

### 02. La tua ricetta preferita

- **Obiettivo:** padroneggiare le liste puntate, numerate e annidate.
- **Consegna:** crea `ricetta.html` con:
    - Titolo del piatto (`<h1>`) e breve introduzione (`<p>`).
    - Una sezione **Ingredienti** realizzata con una lista non ordinata (`<ul>`). _Sfida extra:_ prova a inserire una sotto-lista annidata (es. ingredienti per la base e ingredienti per il condimento).
    - Una sezione **Procedimento** realizzata con una lista ordinata (`<ol>`), dove l'ordine dei passaggi è fondamentale.
        
### 03. Recensione con fonti

- **Obiettivo:** collegare risorse esterne e strutturare un piccolo articolo.
- **Consegna:** scrivi una breve recensione di un film, un libro o un videogioco (`recensione.html`) includendo:
    - Titolo e sottotitoli ben gerarchizzati (`<h1>`, `<h2>`, `<h3>`).
    - Una frase celebre tratta dall'opera racchiusa nel tag `<blockquote>`.
    - Una lista finale di 3 link esterni (`<a>` con attributo `href`) verso pagine di approfondimento (es. Wikipedia o IMDb), facendo in modo che si aprano in una nuova scheda.
        
### 04. Mini-enciclopedia illustrata

- **Obiettivo:** gestire le immagini, gli attributi obbligatori e i link cliccabili.
- **Consegna:** crea una pagina dedicata a 3 luoghi che vorresti visitare (o 3 animali/piatti) usando:
    - Per ogni elemento: un titolo `<h2>`, un'immagine `<img>` (puoi usare immagini salvate in locale o URL dal web) con gli attributi `src`, `alt` (descrittivo) e `width` per non farle apparire enormi.
    - Un breve paragrafo descrittivo sotto ogni foto.
    - _Sfida extra:_ rendi almeno una delle immagini cliccabile inserendo il tag `<img>` all'interno di un tag `<a>`.
        
### 05. Mini-sito multipagina

- **Obiettivo:** collegare più file HTML tra loro e usare i link interni alla pagina (ancore).
- **Consegna:** unisci gli esercizi precedenti in una stessa cartella e crea una homepage `index.html`:
    - In cima alla homepage, crea un menu di navigazione usando una `<ul>` con i link ai file `chi-sono.html`, `ricetta.html` e `recensione.html`.
    - Aggiungi un link "Torna alla Home" in fondo a ciascuna pagina secondaria.
    - Nella pagina più lunga, aggiungi un piccolo indice in alto che permetta di saltare direttamente a una sezione specifica usando gli attributi `id` e i link `href="#nome-sezione"`.