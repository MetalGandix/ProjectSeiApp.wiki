
***

**CASI D'USO AMMINISTRATORE**

***

* **LOGIN**
1. L'amministratore preme il pulsante "Login"
2. Il sistema mostra la pagina del login
3. L'amministratore inserisce email e password
4. L'amministratore preme il pulsante "Accedi"
5. Il sistema controlla che le credenziali inserite corrispondano ad un utente registrato
6. Il sistema effettua il login dell'amministratore
7. Il caso d'uso termina

5.a. Le credenziali inserite non corrispondono ad un utente registrato
1. jump to 2



* **LOGOUT**
1. L'amministratore vuole effettuare il logout dal sistema
2. L'amministratore preme il pulsante "Logout"
3. Il sistema fa uscire l'amministratore dal sistema
4. Il caso d'uso termina

* **INSERIRE DATI NEL DATABASE**
1. L'amministratore entra nella pagina per inserire nuovi dati
2. L'amministratore inserisce dei dati (parametri per le formule e schede descrittive associate ai codici)
3. L'amministratore preme il pulsante "Inserisci"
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
4. L'amministratore preme il pulsante "Rimuovi"
5. Il sistema aggiorna il database
6. Il caso d'uso termina



***

**CASI D'USO UTENTE**
***

* **REGISTRAZIONE**
1. L'utente preme il pulsante "Registrazione"
2. L'utente accede alla pagina di registrazione
3. L'utente compila i campi per la registrazione
4. L'utente preme il pulsante "Registrati"
5. Il sistema controlla che i dati inseriti nei campi siano validi
6. Il sistema crea un nuovo account
7. Il caso d'uso termina

5.a I dati inseriti non sono validi
1. Il sistema mostra i campi non validi
2. jump to 2.



* **LOGIN**
1. L'utente preme il pulsante "Login"
2. Il sistema mostra la pagina del login
3. L'Utente inserisce email e password
4. L'Utente preme il pulsante "Accedi"
5. Il sistema controlla che le credenziali inserite corrispondano ad un utente registrato
6. Il sistema effettua il login dell'utente
7. Il caso d'uso termina

5.a. Le credenziali inserite non corrispondono ad un utente registrato
1. Il sistema chiede di inserire email e password
2. Jump to 2.



* **LOGOUT**
1. L'utente vuole effettuare il logout dal sistema
2. L'Utente preme il pulsante "Logout"
3. Il sistema fa uscire l'utente dal sistema
4. Il caso d'uso termina

* **INDIVIDUAZIONE DEGLI INTERVENTI SU UN EDIFICIO**
1. L'utente preme il pulsante "Individuazione degli interventi"
2. Il sistema mostra la pagina
3. L'utente riempie i campi di input, secondo le sue esigenze, grazie all'aiuto di menù a tendina
4. L'utente preme il pulsante "Conferma"
5. Il sistema cerca un riscontro dei dati nel database
6. Il sistema mostra i codici associati a tutti gli interventi suggeriti
7. L'utente seleziona un codice
8. Il sistema mostra la scheda descrittiva del codice selezionato
9. Il caso d'uso termina

* **CALCOLO DELLE CLASSI DI VULNERABILITA' E RISCHIO**
1. L'utente preme il pulsante "Calcolo delle classi di vulnerabilità e rischio"
2. Il sistema mostra la pagina
3. L'utente riempie i campi di input, secondo le sue esigenze, grazie all'aiuto di menù a tendina
4. L'utente preme il pulsante "Conferma"
5. Il sistema procede al calcolo
6. Il sistema mostra il punteggio totale
7. L'utente vede il risultato e preme il pulsante "Prosegui"
8. Il sistema mostra la pagina per il calcolo della classe di vulnerabilità
9. L'utente riempie i campi di input, secondo le sue esigenze, grazie all'aiuto di menù a tendina
10. L'utente preme il pulsante "Conferma"
11. Il sistema procede al calcolo
12. Il sistema mostra i risultati finali
13. Il caso d'uso termina

* **CALCOLO DEI COSTI DI INTERVENTO**
1. L'utente preme il pulsante "Calcolo dei costi di intervento"
2. Il sistema mostra la pagina
3. L'utente riempie i campi di input, secondo le sue esigenze, grazie all'aiuto di menù a tendina
4. Il sistema procede al calcolo di alfa e beta
5. Il sistema mostra il valore di alfa e beta
6. L'utente vede il risultato e preme il pulsante "Prosegui"
7. Il sistema procede al calcolo successivo
8. Il sistema mostra i risultati finali
9. Il caso d'uso termina
