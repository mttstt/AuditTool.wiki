### To Do List

- salvare nella collection l'id dell'auditor. va poi fatta visualizzato il nome resuperandolo
- autenticazione tramite single sign-on (l'utente appartiene ad un gruppo ad?);
- aggiungere una pagina di indicatori grafici (anche farlocchi) per il mointoraggio
- aggiungere allegato pingcastle.
- tutto in inglese
- bug button ambito
- multi banca

Attività di sviluppo in corso:

*	LOW - Aggiungere alla Dashboard libreria documentazione utile (TDB, audit compliance)
* 	LOW - BUG: quando si preme sul tasto stampa non deve essere caricata la pagina di dettaglio della carenza.
*	LOW	- All in english language for more visibility
*	LOW - Verifica assenza di buchi nella numerazione delle verifiche. (CONTROLLO preliminare per diamante verde)
* 	MEDIUM - Verifica assegnazione dell'esito per ciascuna verifica (CONTROLLO preliminare per diamante verde)
*	MEDIUM - Verifica assenza di buchi nella numerazione delle carenze (CONTROLLO preliminare per diamante verde)
*	MEDIUM - Verificare che ogni verifica FAIL sia stata indirizzata ad una carenza (CONTROLLO preliminare per diamante verde)
* 	LOW - bypassare la fase di insert anche per gli audit di filiale
*	LOW - creare variabili di sessioni persistenti (ad es: activityId)
*	LOW - meccanismo di upload automatico delle carenze Car.sci
*	MEDIUM - analizzare impostazione test di filiale
*	LOW - In caso di elminazione di oggetti a cascata vanno eliminati quelli non più necessari
*	LOW - utilizzare lo skeen office 2013 per ckeditor
* 	MEDIUM - bug mancata aggregazione dati importati processo -sottoprocesso.
*	MEDIUM - rivedere la sezione VALUTAZIONE (si deve richiedere la valutazione per ciascun rischio esaminato)
*	LOW - Migliorare layout di stampa. Integrare la componente server JSreport direttamente nell'AuditTool  
*	LOW - funzionalità di ricerca delle attività
*	LOW - pubblicare in docs indicazioni sullo svolgimento dei test.
*	LOW - arrichire funzionalità dell'admin per:
        -	eliminare/aggiungere/modificare elementi delle librerie
        
 
 ### Possibile migliorie (Chiara)
 
 *	Possibilità di inserire in autonomia la normativa interna.

 
### Analisi funzionale Audit profilazione utenti

 Fonti dati:

- Inquadramento del personale in tempo reale (nome cognome e unità organizzativa)
- Struttura della Banca (unità organizzative e loro relazione)
- Active Directory (nome utente, enable, ultimo accesso, groups,...)

Verifiche da implementare:
- tempestivo inquadramento del personale in una u.o.
- completezza delle informazioni (num. tel., indirizzo mail, ...)
- tempestiva disabilitazione AD del personale dimesso