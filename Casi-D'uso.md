
***

**CASI D'USO AMMINISTRATORE**

***

* **LOGIN**
1. L'amministratore inserisce email e password
2. L'amministratore preme il pulsante accedi
3. Il sistema controlla che le credenziali inserite corrispondano ad un utente registrato
4. Il sistema effettua il login dell'amministratore

3.a. Le credenziali inserite non corrispondono ad un utente registrato
1. Il caso d'uso termina.



* **LOGOUT**
1. L'amministratore vuole effettuare il logout dal sistema
2. Il sistema fa uscire l'amministratore dal sistema
3. Il caso d'uso termina

* **INSERIRE DATI NEL DATABASE**
1. L'amministratore entra nella pagina per inserire nuovi dati
2. L'amministratore inserisce dei dati (parametri per le formule e schede descrittive associate ai codici)
3. L'amministratore preme il tasto inserisci
4. Il sistema controlla se i dati sono già presenti nel database
5. Il sistema inserisce i nuovi dati nel database
6. Il sistema manda un messaggio di conferma
7. Il caso d'uso termina

4.a I dati sono già presenti nel database
1. Il sistema manda un messaggio di notifica
2. Il caso d'uso termina


* **RIMUOVERE DATI NEL DATABASE**
1. L'amministratore accede alla pagina del database
2. L'amministratore cerca il dato che vuole rimuovere
3. L'amministratore seleziona il dato
4. L'amministratore preme il tasto rimuovi
5. Il sistema aggiorna il database
6. Il caso d'uso termina



***

**CASI D'USO UTENTE**
***

* **REGISTRAZIONE**
1. L'utente accede alla pagina di registrazione
2. L'utente compila i campi per la registrazione
3. L'utente preme il pulsante registrati
4. Il sistema controlla che i dati inseriti nei campi siano validi
5. Il sistema crea un nuovo account
6. Il caso d'uso termina

4.a I dati inseriti non sono validi
1. Il sistema mostra i campi non validi
2. jump to 1.



* **LOGIN**
1. L'Utente inserisce email e password
2. L'Utente preme il pulsante accedi
3. Il sistema controlla che le credenziali inserite corrispondano ad un utente registrato
4. Il sistema effettua il login dell'utente
5. Il caso d'uso termina

3.a. Le credenziali inserite non corrispondono ad un utente registrato
1. Il sistema chiede di inserire email e password
2. Jump to 1.



* **LOGOUT**
1. L'utente vuole effettuare il logout dal sistema
2. Il sistema fa uscire l'utente dal sistema
3. Il caso d'uso termina

* **INDIVIDUAZIONE DEGLI INTERVENTI SU UN EDIFICIO**
1. L'utente preme il pulsante Individuazione degli interventi
2. Il sistema mostra la pagina
3. L'utente riempie i campi di input, secondo le sue esigenze, grazie all'aiuto di un menù a tendina
4. L'utente preme il tasto conferma
5. Il sistema cerca un riscontro dei dati nel database
6. Il sistema mostra i codici associati a tutti gli interventi suggeriti
7. L'utente seleziona un codice
8. Il sistema mostra la scheda descrittiva del codice selezionato
9. Il caso d'uso termina

* **CALCOLO DELLE CLASSI DI VULNERABILITA' E RISCHIO**
* **CALCOLO DEI COSTI DI INTERVENTO**