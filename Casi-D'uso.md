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
* **RIMUOVERE DATI NEL DATABASE**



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
* **CALCOLO DELLE CLASSI DI VULNERABILITA' E RISCHIO**
* **CALCOLO DEI COSTI DI INTERVENTO**