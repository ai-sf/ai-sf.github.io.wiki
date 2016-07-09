## Creare Articoli per il Sito
***


Gli articoli in Jekyll constano di due parti:
* una *front matter*, o *intestazione*
* un *body*, o corpo

L'intestazione viene inserita ad inizio articolo, preceduta e seguita da tripli trattini (*dashes*), e consta di multiple righe nella forma `variabile: valore`. Queste variabili conterranno, tra le altre cose, titolo e autore dell'articolo.

Il corpo segue l'intestazione, ed è l'articolo vero e proprio. Non necessita di particolari segni di riconoscimento, e la formattazione avviene tramite Markdown, che permette in maniera molto semplice di gestire paragrafi, titoli, grassetti, italici e altre finezze tipografiche. Se avete mai usato LaTeX, Reddit, un forum, o avete scritto pagine in HTML non è difficile scrivere articoli per l'AISF.

Un articolo avrà quindi circa quest'aspetto:

    ---
    layout: post
    title:  "Titolo dell'Articolo"
    date:   2015-07-01 13:33:04
    author: Giulio Pasqualetti
    categories: blog categoria1 categoria2 categoria3
    tags: tag1 tag2 tag3
    thumbnail: immaginearticolo.png
    ---
    Fu la conclusione e l'appuntamento di ieri, che noi dovessimo in questo giorno discorrere, quanto piú distintamente e particolarmente per noi si potesse, intorno alle ragioni naturali e loro efficacia, che per l'una parte e per l'altra sin qui sono state prodotte da i fautori della posizione Aristotelica e Tolemaica e da i seguaci del sistema Copernicano.

È consigliabile prendere uno degli articoli già esistenti come punto di riferimento iniziale, soprattutto per l'intestazione.

### Cheatsheet per il body

Il body dell'articolo, come già detto, si scrive in Markdown. In sintesi:
* Per le intestazioni usare # o ## a inizio riga
* Per i link la sintassi è `[nome link](http://www.ai-sf.it)`
* Per le immagini: è necessario caricarle in qualche sottocartella di /img/. Per immagini generiche si consiglia /img/blog/, oppure in /img/photos/ per foto di eventi. La sintassi per incorporare l'immagine è `![](/img/percorso/nomeimmagine)`
* Per i file pdf o simili conviene caricarli sull'ownCloud, e usare il link condiviso

Si rimanda a [questo](http://daringfireball.net/projects/markdown/syntax) per maggiori informazioni sul Markdown.