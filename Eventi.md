# Aggiungere un evento
Ogni evento è identificato da un file in `_posts/eventi/` con un nome del tipo data+nome+estensione, come `2014-08-10-ICPS.md` (la data è da riferirsi all'inizio dell'evento e non alla creazione dell'articolo).

Ogni file è composto da un'intestazione, in cui vengono specificati dei tag, e da un corpo testo che contiene la descrizione dell'evento.

## L'intestazione
L'intestazione inizia con tre trattini e finisce con tre trattini. Al suo interno devono essere specificati `layout` e `categories` e alri tag a seconda della categoria scelta. Esempio di intestazione:

    ---
    layout: event
    categories: eventonazionale
    title:  "ICPS 2015"
    startingdate: 2015-08-12
    endingdate: 2015-08-17
    place: Zagreb
    cover: /img/photos/2015-ICPS/group01.jpg
    gallery: 2015-ICPS
    site: http://icps2015.unizg.hr/en/
    
    ---

## Due tipi di evento possibili
Identifichiamo due categorie di eventi: `eventonazionale` ed `eventolocale`.
L'assegnazione a una o all'altra categoria dovrebbe essere semplice e chiara e viene fatta nell'intestazione del file. La scelta dell'una o dell'altra categoria determina in quale parte del sito l'evento apparirà e quali altri tag possono essere specificati nell'intestazione del file.

### `eventonazionale`
* L'evento appare nella sezione _Grandi eventi passati_ in `/eventi/`. 
* Ad ogni evento viene creata una pagina dedicata con il testo della descrizione e una gallery di foto. 
* Un esempio di intestazione è dato da quella sopra:
  * `title`, `startingdate`, `endingdate` e `place` sono autoesplicativi; 
  * `cover` si riferisce all'immagine da al path da mettere come copertina in `/eventi/`; 
  * `gallery` è il pattern di ricerca utilizzato per scegliere quali foto aggiungere alla gallery (purtroppo la selezione delle foto funziona così: jekyll itera su tutti i file statici che ci sono sul sito e noi scegliamo quelli il cui path contenga la stringa indicata); 
  * `site` si riferisce al portale (se esiste) o alla pagina di riferimento dell'evento. Ricordarsi di indicare `http://` all'inizio.

### `eventolocale`
* L'evento appare nella prima parte di `/eventi/`. Ad ogni evento è associata una linea. 
* La descrizione deve essere breve perché apparirà in una finestra modale. Per un report/commento approfondito sull'evento è consigliabile creare un vero e proprio post del blog.

Riportiamo un esempio di intestazione contenente tutti i campi possibili:

     ---
    layout: event
    categories: eventolocale
    title:  "International School Day"
    CL: Bari
    locandina:
    gallery:
    report:
    facebook:
    link: 
    
    ---

**Poi completo l'intestazione e spiego i vari link**