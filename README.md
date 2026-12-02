# DEAD DROP

### Dominio applicativo

A fine anno gli studenti fuorisede che lasciano la città si ritrovano con oggetti che non possono portare con sé (stendini, lampade, microonde, mobili), mentre chi arriva deve procurarseli. La piattaforma permette di cederli gratuitamente sotto forma di "pacchi": chi parte lascia il pacco in un punto prestabilito, chi arriva passa a ritirarlo.

**Utilità concreta:** a giugno e a settembre i fuorisede buttano o comprano cose che potrebbero passarsi. Qui gli oggetti girano gratis tra studenti e c'è meno spreco.

#### Glossario

- **Utente:** chiunque sia registrato alla piattaforma. Lo stesso utente può essere dropper in alcuni contratti e agente in altri.
- **Dropper:** l'utente che pubblica il contratto e lascia il pacco.
- **Agente:** l'utente che accetta il contratto e si impegna a ritirare il pacco.
- **Pacco:** l'oggetto o l'insieme di oggetti ceduti.
- **Contratto:** l'offerta pubblicata dal dropper per cedere un pacco.

#### Contenuto di un contratto

Informazioni pubbliche, visibili a tutti gli utenti:

- titolo e descrizione;
- categoria (ad esempio arredamento, elettrodomestici, cucina);
- una o più foto;
- città e zona approssimativa (ad esempio "Settore Ippodromo").

Informazioni riservate, visibili solo al dropper e all'agente che ha accettato il contratto:

- indirizzo esatto del punto di deposito (sotto forma di coordinate geografiche);
- orario indicativo in cui il dropper lascerà il pacco in quel punto.

Alla pubblicazione il sistema genera un **codice monouso** composto da quattro parole alfanumeriche separate da trattini (ad esempio "CORVO-LIMONE-67-NEBBIA"). Il codice è visibile solo al dropper, che lo scrive sul pacco.

#### Ciclo di vita di un contratto

Un contratto può trovarsi in uno di questi stati: **Disponibile**, **Accettato**, **Ritirato**, **Scaduto**, **Rimosso**.

1. **Pubblicazione.** Il contratto è Disponibile e visibile a tutti per 72 ore. Se nessuno lo accetta entro questo termine, diventa Scaduto. Finché è Disponibile, il dropper può modificarlo o annullarlo; un contratto annullato viene trattato come Scaduto.
2. **Accettazione.** Un contratto può essere accettato da un solo agente alla volta, e un utente non può accettare i propri contratti. Quando un agente lo accetta:
    - il contratto passa ad Accettato e non compare più tra quelli disponibili;
    - l'agente vede le informazioni riservate;
    - l'agente ha 24 ore per ritirare il pacco, anche se questo termine va oltre la scadenza del contratto.
3. **Deposito.** Quando lascia il pacco nel punto di deposito, il dropper carica sulla piattaforma una foto del pacco, come prova dell'avvenuto deposito. La foto resta associata al contratto ed è consultabile dall'amministratore.
4. **Ritiro.** L'agente conferma il ritiro inserendo sulla piattaforma il codice scritto sul pacco. Il contratto passa a Ritirato.
5. **Mancato ritiro.** Se l'agente non ritira il pacco entro 24 ore, oppure rinuncia prima, il ritiro risulta non andato a buon fine e l'agente perde l'accesso al contratto. A quel punto:
    - se è il primo mancato ritiro, il contratto torna Disponibile per altre 48 ore;
    - per i mancati ritiri successivi non c'è un nuovo prolungamento: il contratto torna Disponibile solo per il tempo che resta di quelle 48 ore, oppure diventa Scaduto se sono già trascorse.
6. **Scadenza e rimozione.** Un contratto Scaduto o Rimosso dall'amministratore diventa invisibile a tutti gli utenti, tranne il dropper, che può ancora vederlo nel proprio profilo. I dati restano salvati per le statistiche.

#### Sezione commenti

Dopo la prima accettazione, sotto il contratto compare una sezione commenti che funziona come una chat:

- il **dropper** può leggere tutti i messaggi e scriverne di nuovi;
- l'**agente** che ha attualmente accettato il contratto può leggere tutti i messaggi, compresi quelli degli agenti precedenti, e scriverne di nuovi;
- gli **agenti** che non hanno portato a termine il ritiro perdono l'accesso al contratto e alla chat, ma i loro messaggi restano salvati.

Gli altri utenti non vedono la sezione commenti.

#### Notifiche

La piattaforma avvisa gli utenti degli eventi principali:

- il dropper viene avvisato quando il contratto viene accettato, quando il pacco viene ritirato e quando arriva un nuovo messaggio;
- l'agente viene avvisato dei nuovi messaggi e dell'avvicinarsi della scadenza delle 24 ore.

### Utente

Si registra e accede con il proprio account. Può:

- visualizzare i contratti disponibili, filtrandoli per città e categoria ed eventualmente cercandoli per parole chiave;
- pubblicare contratti, inserendo le informazioni descritte sopra, e modificarli o annullarli finché sono disponibili;
- accettare i contratti di altri utenti, o rinunciare a un contratto accettato;
- accedere alla sezione commenti dei contratti accettati, secondo le regole descritte sopra;
- segnalare all'amministratore i contratti non consoni;
- consultare nel proprio profilo i contratti pubblicati (compresi quelli scaduti o rimossi) e i pacchi ritirati.

### Amministratore

Può:

- rimuovere contratti e utenti; quando un utente viene rimosso, vengono rimossi anche i suoi contratti ancora disponibili;
- gestire le segnalazioni, decidendo se rimuovere il contratto segnalato o archiviare la segnalazione;
- consultare le **statistiche degli utenti**: rapporto tra pacchi ritirati e pacchi accettati ma non ritirati, numero di contratti pubblicati;
- consultare le **statistiche di sistema**: numero di pacchi ritirati, filtrabili per città, fascia oraria del ritiro (ad esempio 10–12, 15–17), giorno, mese e anno.
- effettuare controlli periodici sui contratti, consultando le foto di deposito per verificare che i pacchi siano stati effettivamente lasciati;
	