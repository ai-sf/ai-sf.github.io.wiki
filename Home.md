Ciao, in questo wiki troverai alcune informazioni di base su come aggiungere e modificare pagine e post sul nuovo sito dell'AISF. Il wiki è pensato per i membri del comitato esecutivo o delle sottocommissioni.

# Step iniziali

* Account github. Per editare il sito è necessario un account github. Se non ce l'hai per favore crealo prima di procedere.
* Permessi di edit. Il tuo account github deve essere abilitato all'editing. Chiedi a qualcuno della sottocommissione IT di farlo.

# Come funziona la piattaforma

Detto in modo brutale: [qui](https://github.com/ai-sf/ai-sf.github.io) c'è un insieme di file e cartelle su cui puoi giocare. Questi possono essere visti come codice sorgente da compilare per creare il sito. Se rispetti una certa sintassi (quella di [Jekyll](http://jekyllrb.com/)) Github Pages provvede a generare le pagine html e renderle disponibili sul nostro sito http://ai-sf.it. 

Volendo approfondire un po': utilizzando Jekyll e Github pages si possono creare siti web statici il cui host è Github pages con indirizzi del tipo `nomedelsito.github.io`. Github di per sè è una piattaforma di condivisone di dati e codice ottimizzata per lavorare in collaborazione a progetti di vario genere. Ogni utente ha i suoi repositories (progetti) e il nostro è il sito dell'AISF. Siccome noi volevamo che il sito fosse `ai-sf.it` o simili e non `sito.github.io` abbiamo "associato" il nome che volevamo all'indirizzo IP del sito github.
Informatica a parte, lavorare sul sito è per lo più intuitivo grazie alla suddivisione in cartelle e consiglio di confrontare su due tab diverse nel navigatore il sito e le cartelle per capirne l'organizzazione.

Per i geek: maggiori informazioni sulla documentazione di Jekyll e Github Pages. Il dominio ai-sf.it dell'AISF è agganciato a Github Pages con un A record, cioè una modifica del DNS. Il sottodominio www invece appartiene al server Aruba, e il quasi-mirror tra gli indirizzi ai-sf.it e www.ai-sf.it viene ottenuto con htaccess e redirects statici.

# Si, ma come modifico pagine e post?

Vedi pagine in barra laterale.

# Sintassi e librerie

In generale come sintassi si usa un misto di Markdown e HTML5. Per le pagine viene usata la libreria css [Materializecss](http://www.materializecss.com). 