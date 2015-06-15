**COMPONENTI GRUPPO:**

Ballabio Giulio (Capo progetto) , Pellizzer Luca  , Castelli Francesco (Vice) , Molteni Nicholas.

**STRUTTURA PROGETTO**

Interfaccia in MFC preferibile in C# 
file frigo.csv --> CODICE;NOME;SCADENZA;..... (esattamente ciò che viene letto dal QR)
file ListaDellaSpesa.csv --> contiene gli elementi che non sono presenti nel frigo e che si devono dunque comprare.
file whishList.csv   -->  NOME; QTàMINIMA   (elenco delle cose che devono essere presenti in frigo...altrimenti scatta l'allarme)
ci può stare un file log.csv con tutti i movimenti, in modo che si possa ricostruire quanti alimenti sono entrati/usciti in un periodo e fare calcoli sulla "dieta".

**FUNZIONI:**

Aggiungi / Elimina *
Ricerca Alimento *
Opzione Dieta
Ricette
Reset *
Reset liste *
Check: Se le scorte degli alimenti in frigo sono minori di quelle indicate nella WhishList ... 
appare un messaggio sul "display" del frigo appena tolgo l'ultimo oggetto
il frigo avvisa tramite messaggio vocale...
* obbligatorie 

Il display "sul" frigo (MFC su monitor):

Gestisce l'interfaccia Utente
E l'interfaccia web:

pagina html/css che impagina una tabella (per ora una riga demo) con gli alimenti presenti o da comprare compilata poi da uno script.