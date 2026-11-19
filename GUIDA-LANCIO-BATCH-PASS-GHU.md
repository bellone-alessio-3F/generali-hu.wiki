<html>
<body>
<!--StartFragment--><h1><span>Wiki: lanciare un batch PASS su GHU</span></h1><h2><span>Indice</span></h2><ul><li><p><a href="#introduzione"><span>Introduzione</span></a></p></li><li><p><a href="#lancio-su-un-ambiente-airflow"><span>Lancio su un ambiente (Airflow)</span></a></p></li><li><p><a href="#quando-serve-una-cr"><span>Quando serve una CR</span></a></p></li><li><p><a href="#lancio-in-locale-ide"><span>Lancio in locale (IDE)</span></a></p></li><li><p><a href="#configurazione-del-file-env"><span>Configurazione del file </span><code><span>.env</span></code></a></p></li><li><p><a href="#leggere-i-log"><span>Leggere i log</span></a></p></li><li><p><a href="#regole-su-db-condivisi-e-credenziali"><span>Regole su DB condivisi e credenziali</span></a></p></li><li><p><a href="#errori-frequenti"><span>Errori frequenti</span></a></p></li><li><p><a href="#finestra-di-estrazione-vuota"><span>Finestra di estrazione vuota</span></a></p></li><li><p><a href="#limiti-del-lancio-in-locale"><span>Limiti del lancio in locale</span></a></p></li></ul><div><hr></div><h2><span>Introduzione</span></h2><p><span>Un batch PASS su GHU può essere lanciato in due modalità:</span></p><ol start="1"><li><p><strong><span>In locale</span></strong><span>, direttamente dall'IDE, tramite un </span><code><span>main</span></code><span>.</span></p></li><li><p><strong><span>Su un ambiente</span></strong><span>, tramite Airflow.</span></p></li></ol><p><span>Le due modalità utilizzano lanciatori differenti e prevedono modalità diverse di configurazione dei parametri.</span></p><h3><span>Differenze tra lancio locale e lancio su ambiente</span></h3>
Caratteristica | In locale | Su un ambiente
-- | -- | --
Chi lo lancia | Sviluppatore, dall'IDE (Run o Debug) | Airflow, tramite schedulazione o Trigger
Lanciatore | StartBatchInShell | BatchExecutorImpl
Origine dei parametri | File .env (properties) | Variabili d'ambiente impostate dal DAG
Formato parametro | Environment.Abilita_scrittura.Value=0 | Abilita_scrittura=0
Dove sono i log | Cartelle indicate nel file .env | Portale Azure, Batch accounts
Docker | Non necessario | Non applicabile

<p><span>Se la finestra di estrazione è vuota, è possibile:</span></p><ul><li><p><span>Aumentare il valore di </span><code><span>Durata_periodo</span></code><span>.</span></p></li><li><p><span>Utilizzare un ambiente differente.</span></p></li></ul><p><strong><span>Nota:</span></strong><span> non esiste un parametro che permetta di limitare il lancio a un numero specifico di polizze.</span></p><div><hr></div><h2><span>Limiti del lancio in locale</span></h2><p><span>Il lancio locale è utile per verificare alcuni aspetti del batch, ma non permette di testare l'intero processo di elaborazione delle polizze.</span></p><h3><span>Cosa si può verificare</span></h3><p><span>In locale è possibile verificare:</span></p><ul><li><p><span>La corretta lettura dei parametri.</span></p></li><li><p><span>I blocchi di validazione eseguiti all'avvio.</span></p></li><li><p><span>La query di estrazione con i valori passati.</span></p></li><li><p><span>Il numero di polizze estratte.</span></p></li></ul><h3><span>Cosa NON si può verificare</span></h3><p><span>Non è possibile verificare l'effettiva elaborazione delle singole polizze.</span></p><p><span>Durante il caricamento del contratto, la cache dei prodotti cerca un container CDI, ma non riesce a trovarlo.</span></p><p><span>L'errore rilevato è:</span></p><pre><code><span>Unable to locate CDIProvider</span></code></pre><p><span>Il problema dipende dalla configurazione del classpath del launcher:</span></p><ul><li><p><span>Sono presenti soltanto le API CDI.</span></p></li><li><p><span>Nei POM del batch HU non è presente un'implementazione CDI come Weld.</span></p></li></ul><h3><span>Attenzione allo stato finale</span></h3><p><span>Anche in presenza di questo problema, il batch può terminare con stato:</span></p><pre><code><span>FINISHED_OK</span></code></pre><p><span>Il thread di elaborazione può infatti terminare in errore, mentre il batch restituisce comunque uno stato finale positivo.</span></p><p><span>Di conseguenza, si può ottenere:</span></p><ul><li><p><span>Batch: </span><code><span>FINISHED_OK</span></code><span>.</span></p></li><li><p><span>Polizze estratte: maggiore di 0.</span></p></li><li><p><span>Polizze elaborate: 0.</span></p></li></ul><p><span>Non bisogna quindi considerare </span><code><span>FINISHED_OK</span></code><span> come garanzia dell'avvenuta elaborazione delle polizze.</span></p><h3><span>Possibile soluzione</span></h3><p><span>Per abilitare l'elaborazione completa anche in locale sarebbe necessario aggiungere un container CDI per i test, ad esempio </span><code><span>weld-se</span></code><span> in scope </span><code><span>test</span></code><span>.</span></p><p><span>Si tratta però di una nuova dipendenza, la cui introduzione deve essere valutata e approvata dal TL.</span></p><p><span>Sugli ambienti il container CDI dovrebbe essere presente (informazione dedotta, non verificata).</span></p><p><strong><span>Conclusione:</span></strong><span> per verificare l'elaborazione effettiva delle polizze è necessario eseguire il batch su un ambiente tramite Airflow.</span></p><div><hr></div><h2><span>Fonti e note</span></h2><p><span>Le informazioni riportate in questa guida derivano da:</span></p><ul><li><p><span>Call del 18/11/2026 con Luis Echeverria e Antonio Leon Sframeli.</span></p></li><li><p><span>Codice del repository </span><code><span>iiab-hu-pass-platform-batch</span></code><span>.</span></p></li><li><p><span>Verifiche sul bytecode effettuate con Copilot.</span></p></li><li><p><span>Esecuzioni locali effettuate il 19/11/2026.</span></p></li><li><p><span>Esecuzioni effettive su </span><code><span>dev3</span></code><span> e </span><code><span>dev1</span></code><span>.</span></p></li></ul><p><span>Le informazioni non verificate direttamente sono indicate come dedotte.</span></p><p><span>Ultimo aggiornamento: 19/11/2026.</span></p><!--EndFragment-->
</body>
</html># Wiki: lanciare un batch PASS su GHU

## Indice

- [[Introduzione](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#introduzione)](#introduzione)
- [[Lancio su un ambiente (Airflow)](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#lancio-su-un-ambiente-airflow)](#lancio-su-un-ambiente-airflow)
- [[Quando serve una CR](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#quando-serve-una-cr)](#quando-serve-una-cr)
- [[Lancio in locale (IDE)](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#lancio-in-locale-ide)](#lancio-in-locale-ide)
- [Configurazione del file `.env`](#configurazione-del-file-env)
- [[Leggere i log](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#leggere-i-log)](#leggere-i-log)
- [[Regole su DB condivisi e credenziali](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#regole-su-db-condivisi-e-credenziali)](#regole-su-db-condivisi-e-credenziali)
- [[Errori frequenti](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#errori-frequenti)](#errori-frequenti)
- [[Finestra di estrazione vuota](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#finestra-di-estrazione-vuota)](#finestra-di-estrazione-vuota)
- [[Limiti del lancio in locale](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#limiti-del-lancio-in-locale)](#limiti-del-lancio-in-locale)

---

## Introduzione

Un batch PASS su GHU può essere lanciato in due modalità:

1. **In locale**, direttamente dall'IDE, tramite un `main`.
2. **Su un ambiente**, tramite Airflow.

Le due modalità utilizzano lanciatori differenti e prevedono modalità diverse di configurazione dei parametri.

### Differenze tra lancio locale e lancio su ambiente

| Caratteristica | In locale | Su un ambiente |
|---|---|---|
| Chi lo lancia | Sviluppatore, dall'IDE (Run o Debug) | Airflow, tramite schedulazione o Trigger |
| Lanciatore | `StartBatchInShell` | `BatchExecutorImpl` |
| Origine dei parametri | File `.env` (properties) | Variabili d'ambiente impostate dal DAG |
| Formato parametro | `Environment.Abilita_scrittura.Value=0` | `Abilita_scrittura=0` |
| Dove sono i log | Cartelle indicate nel file `.env` | Portale Azure, Batch accounts |
| Docker | Non necessario | Non applicabile |

Le sezioni seguenti utilizzano come esempio il batch di quietanzamento `TaskQuietanzamentoHUExt` (US `CEEIIAB-35417`).

La procedura è stata verificata con lanci effettivi su `dev3` e `dev1` il 19/11/2026.

---

## Lancio su un ambiente (Airflow)

Su un ambiente il batch viene avviato tramite un DAG di Airflow.

È il DAG a decidere quale classe eseguire e con quali parametri. Il semplice rilascio del codice, da solo, non comporta l'esecuzione del batch.

### Procedura

1. Aprire Airflow dell'ambiente interessato.
2. Cercare il DAG relativo al batch.

   Per il quietanzamento:
   - DAG: `GEL_QuietanzamentoProduct`
   - DAG giornaliero che lo include: `GHU_SCHEDULE_DAILY_MAIN`

3. Premere **Trigger**. Si aprirà la maschera dei parametri, già valorizzata con i valori di default.
4. Modificare i parametri necessari.
5. Avviare il DAG.

Airflow mostra l'esito dei singoli passi, ma non i log applicativi completi.

Per consultare i log dettagliati, fare riferimento alla sezione [[Leggere i log](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#leggere-i-log)](#leggere-i-log).

### Passi del DAG del quietanzamento

Il DAG `GEL_QuietanzamentoProduct` contiene i seguenti passi:

- `notify-start`
- `TaskQuietanzamento`
- `TaskAvanzamentoPeriodoQuietanzamento`
- `end`
- `notify-failure`
- `notify-success`

### Modalità di passaggio dei parametri

I parametri arrivano al batch come variabili d'ambiente.

La convenzione utilizzata è:

- Il nome del parametro viene mantenuto.
- Gli spazi vengono sostituiti con `_`.
- Non viene utilizzato il prefisso `Environment.`.

Esempio:

| Parametro | Valore |
|---|---|
| `Abilita_scrittura` | `1` |
| `Numero_massimo_errori` | `0` |
| `Soglia_esito_ok` | `10` |

### Default del quietanzamento

I seguenti valori sono quelli osservati su `test1` il 18/11/2026.

| Parametro | Valore |
|---|---|
| `Compagnia` | `3` |
| `Durata_in` | `GG` |
| `Utilizzo_durata` | `DF` |
| `Durata_periodo` | `1` |
| `Abilita_scrittura` | `1` |
| `Forzatura` | `0` |
| `Numero_massimo_errori` | `0` |
| `Soglia_esito_ok` | `10` |
| `Livello_di_dettaglio_del_file_di_log` | `1` |

**Nota:** `Forzatura` non risulta essere un parametro di `TaskQuietanzamento`. Presumibilmente viene utilizzato dal passo successivo del DAG (informazione dedotta).

---

## Quando serve una CR

I DAG di Airflow non si trovano nel repository del batch: vengono gestiti dal team GOSP.

È necessario aprire una **Change Request (CR)** quando occorre modificare:

- La classe da eseguire, ad esempio utilizzare una nuova estensione HU al posto della classe standard.
- I parametri del batch.
  - Per ogni nuovo parametro devono essere indicati nome e valore di default.
- I valori di default di parametri già esistenti.

La persona che deve aprire la CR e la scelta tra creare un nuovo DAG o modificare quello esistente vanno concordate con il TL.

---

## Lancio in locale (IDE)

In locale il batch viene avviato tramite un `main` che richiama il lanciatore di prodotto.

Non sono necessari Docker né un ambiente applicativo avviato.

Sono sufficienti:

- Il modulo compilato.
- Un file `.env` correttamente configurato.
- Le cartelle di destinazione dei log già create.

### Lanciatore

Il lanciatore utilizzato è:

```java
it.rgi.batch.shell.StartBatchInShell.start(String[])
```

Il metodo riceve tre argomenti:

1. Nome completo della classe del task da eseguire.
2. Percorso del file `.env`.
3. Stringa `NO_USER_LOGGED`.

### Procedura

1. Compilare il modulo:

   ```text
   iiab-hu-pass-platform-batch-ext
   ```

2. Creare tutte le cartelle di destinazione dei log indicate nel file `.env`.

   Le cartelle devono esistere prima dell'avvio.

3. Copiare il file `.env` relativo al batch.

4. Configurare URL, username e password del database nel blocco `System.Jdbc.*`.

5. Verificare i parametri del task nella parte finale del file.

   **Attenzione:** se si utilizza un DB condiviso, mantenere:

   ```properties
   Environment.Abilita_scrittura.Value=0
   ```

6. Aprire la classe launcher nell'IDE e avviare il `main` tramite **Run** oppure **Debug**.

   È possibile inserire breakpoint per analizzare l'esecuzione.

   L'avvio può richiedere un po' di tempo.

7. Verificare l'esito:
   - Nella console dell'IDE.
   - Nel file `StandardOutput`.

### File del quietanzamento

I file utilizzati per il lancio locale del quietanzamento si trovano nel modulo `iiab-hu-pass-platform-batch-ext`.

| File | Percorso |
|---|---|
| `TaskQuietanzamentoHUExtLauncher.java` | `src/test/java/com/rgigroup/iiab/hu/batch/renewal/` |
| `quietanzamento.env` | `src/test/resources/envfiles/renewal/` |

Il launcher si trova nei sorgenti di test e il suo nome non termina con `Test`.

Di conseguenza:

- Non entra nel JAR.
- Non viene eseguito dalla build.
- Non incide sulla copertura dei test.

### Creare un launcher per un altro batch

Per lanciare un altro batch in locale è possibile copiare il launcher del quietanzamento e modificare:

- La classe del task.
- Il percorso del file `.env`.

Il codice principale da adattare è:

```java
StartBatchInShell.start(new String[] {
    MioTask.class.getName(),
    percorsoEnv,
    "NO_USER_LOGGED"
});
```

Nel repository esiste anche `BatchLaucher` (`com.rgigroup.iiab.hu.batch`), un involucro della stessa chiamata.

Attualmente è commentato perché, quando attivo, causava il fallimento della build. Chi lo utilizza deve decommentarlo esclusivamente in locale.

**Nota:** secondo le indicazioni ricevute, è possibile committare il launcher e il file `.env` del proprio batch, purché non contengano credenziali e la build rimanga verde.

---

## Configurazione del file `.env`

Il file `.env` è un file properties che contiene tre gruppi principali:

1. Connessione al database.
2. Percorsi dei log.
3. Parametri del task.

Non supporta variabili: ogni valore deve essere specificato per intero.

### 1. Connessione al DB

Il lancio locale legge esclusivamente il blocco:

```properties
System.Jdbc.*
```

Le chiavi `CONNECTION_URL`, `USER_NAME` e `PASSWORD` presenti all'inizio del file sono utilizzate per il lancio tramite Docker (informazione dedotta).

Configurazione:

```properties
System.Jdbc.ConnectionUrl=<JDBC_URL>
System.Jdbc.Username=<DB_USER>
System.Jdbc.Password=<DB_PASSWORD>
```

Sostituire i segnaposto con i valori reali esclusivamente nella copia locale del file.

**Attenzione:** se i segnaposto rimangono invariati, vengono interpretati come valori effettivi e la connessione al database fallisce.

### 2. Percorsi dei log

Esempio di configurazione:

```properties
System.Log.StandardOutput.FilePathName=C:/Temp/batch/output/StandardOutput.txt
System.Log.StandardError.FilePathName=C:/Temp/batch/output/StandardError.txt
System.Log.Riassunto.FilePathName=C:/Temp/batch/output/Riassunto.txt
BusinessLog.FolderPath=C:/Temp/batch/run/log
```

I percorsi devono utilizzare `/` come separatore.

I nomi dei file riportati sono solo esempi: è possibile utilizzare cartelle differenti, purché esistano prima dell'avvio.

**Attenzione:** ogni esecuzione sovrascrive i file generati dalla precedente.

Se si desidera conservare i log di un'esecuzione, copiarli prima di rilanciare il batch.

### 3. Parametri del task

Ogni parametro deve essere configurato utilizzando il seguente formato:

```properties
Environment.<nome>.Value=<valore>
```

Nel nome del parametro gli eventuali spazi devono essere sostituiti con `_`.

La convenzione è stata verificata sul bytecode di `PropertiesEnvironment.getParameterValue`.

Esempio di configurazione per il quietanzamento:

```properties
Environment.Compagnia.Value=3
Environment.Durata_in.Value=GG
Environment.Utilizzo_durata.Value=DF
Environment.Durata_periodo.Value=1
Environment.Abilita_scrittura.Value=0
Environment.Numero_massimo_errori.Value=0
Environment.Soglia_esito_ok.Value=10
Environment.Livello_di_dettaglio_del_file_di_log.Value=3
Environment.Simulation.Value=NO
#Environment.ExcludedProducts.Value=KE001
```

**Attenzione:**

- Un parametro scritto nel formato `Nome=Valore` non viene letto correttamente: risulta `null`, senza generare errori.
- I parametri booleani sono considerati veri esclusivamente quando il valore è esattamente `1`.
- Un parametro mancante viene considerato spento.
- Il nome e il tipo dei parametri di un batch possono essere verificati nel descrittore della classe del task, attraverso i metodi `getDeploymentDescriptor` e `getListaParametri`.

---

## Leggere i log

Il solo stato finale del batch non è sufficiente per verificare la corretta esecuzione.

È sempre necessario controllare:

- Quante polizze sono state estratte.
- Quante polizze sono state effettivamente elaborate.

Ad esempio, durante un'esecuzione locale su `dev1`, il batch si è concluso con stato `FINISHED_OK`, ma con:

- 1 polizza estratta.
- 0 polizze elaborate.

### In locale

I principali punti di verifica sono:

| File / Posizione | Contenuto |
|---|---|
| Console IDE | Output dell'esecuzione |
| `StandardOutput.txt` | Parametri letti, query eseguita con i valori passati e riepilogo finale |
| `StandardError.txt` | Eventuali eccezioni |

Un avviso relativo al percorso dei log compare a ogni esecuzione ed è innocuo.

### Codici del riepilogo del quietanzamento

Nel riepilogo finale del quietanzamento vengono utilizzati i seguenti codici:

| Codice | Significato |
|---|---|
| `PD2635` | Tempo di esecuzione |
| `PD2638` | Polizze estratte |
| `PD2639` | Polizze elaborate |

I significati sono stati verificati sul bytecode del metodo `riepilogo()`.

**Attenzione:** `PD2635` rappresenta il tempo di esecuzione, non il numero di polizze.

### Su un ambiente (Portale Azure)

Per consultare i log di un'esecuzione su ambiente:

1. Aprire [[Azure Portal](https://portal.azure.com/)](https://portal.azure.com) utilizzando l'utenza amministrativa, riconoscibile dal prefisso `a-`.

   Non tutti gli utenti dispongono dei permessi necessari.

2. Cercare **Batch accounts**.

3. Individuare l'account dell'ambiente interessato.

   I nomi seguono la convenzione:

   | Ambiente | Batch account |
   |---|---|
   | TEST | `baiabghutestpass001` |
   | SIT | `baiabghusitpass001` |
   | UAT | `baiabghuuatpass001` |

4. Aprire l'account e navigare in:

   ```text
   Features → Jobs
   ```

   In italiano:

   ```text
   Funzionalità → Processi
   ```

5. Filtrare i job utilizzando il nome del DAG recuperato da Airflow.

   Ad esempio:

   ```text
   GEL_Quietanzamento
   ```

   Il nome completo del job contiene anche data, ora e ambiente.

6. Aprire l'esecuzione più recente.

7. Aprire il task associato.

8. Verificare lo stato del task e consultare i file:

   ```text
   stdout.txt
   stderr.txt
   ```

   Generalmente gli errori applicativi si trovano in `stderr.txt`.

   Nei batch multi-thread possono essere presenti anche cartelle relative ai singoli step.

**Attenzione:** i log delle vecchie esecuzioni vengono cancellati. Se non sono più disponibili, è necessario rilanciare il batch.

---

## Regole su DB condivisi e credenziali

Il lancio locale utilizza un database che può essere condiviso con altri sviluppatori o processi.

Deve quindi essere trattato come un'operazione effettuata su un ambiente condiviso.

### 1. Mantenere la scrittura disabilitata

Per il quietanzamento utilizzare:

```properties
Environment.Abilita_scrittura.Value=0
```

Con questa configurazione vengono saltati il commit e il consolidamento dell'esito (verificato sul bytecode).

**Attenzione:** scrittura disabilitata non significa assenza totale di scritture.

Durante il run su `dev1`, il contatore globale degli ID (`PISYSIDS`) è avanzato. Il comportamento è probabilmente dovuto alla prenotazione di ID da parte del batch (informazione dedotta).

È quindi preferibile effettuare pochi run mirati anziché numerose esecuzioni ripetute.

### 2. Non modificare la data di elaborazione

La finestra di estrazione del quietanzamento parte dall'ultima data elaborata presente nella tabella:

```sql
PGELABORATIONDATE
```

Modificare questa data può alterare il comportamento del batch per tutti gli utilizzatori del database.

Non modificarla per effettuare prove locali.

### 3. Non committare credenziali

Il file `.env` presente nel repository deve contenere esclusivamente segnaposto.

Le credenziali reali devono rimanere nella copia locale del file, che non deve essere committata.

### 4. Non condividere credenziali

Non inserire mai credenziali in:

- Repository Git.
- Chat.
- Ticket.
- Documentazione.
- Prompt inviati ad assistenti AI.
- Output generati dagli assistenti AI che potrebbero riportarle.

**Nota:** nel repository è già presente il file `updateeurotax.env` che contiene credenziali in chiaro. Non deve essere utilizzato come riferimento per la gestione delle credenziali.

---

## Errori frequenti

Gli errori riportati nella tabella seguente sono stati riscontrati durante le esecuzioni del quietanzamento.

| Sintomo | Causa | Soluzione |
|---|---|---|
| Un parametro risulta `null` nel log, senza errori | Parametro scritto come `Nome=Valore` | Utilizzare `Environment.<nome>.Value=<valore>` |
| La connessione fallisce con un URL non valido | Il segnaposto `<JDBC_URL>` è rimasto nel file | Inserire i valori reali nel blocco `System.Jdbc.*` |
| `password authentication failed` | Valore errato in `System.Jdbc.Username` o `System.Jdbc.Password` | Ricontrollare singolarmente le tre proprietà JDBC |
| Il launcher non trova il file `.env` | File posizionato in una cartella diversa da quella attesa | Spostarlo in `envfiles/renewal/` oppure correggere il percorso |
| Errore durante l'apertura dei file di log | Le cartelle di destinazione non esistono | Creare le cartelle prima del lancio |
| `FINISHED_OK` ma 0 polizze estratte | Nessuna polizza presente nella finestra di estrazione | Verificare la finestra temporale e i dati del DB |
| Polizze estratte ma 0 elaborate, con `ExceptionInInitializerError` | Container CDI assente nell'esecuzione locale | Consultare la sezione [[Limiti del lancio in locale](https://github.com/bellone-alessio-3F/generali-hu/wiki/_new#limiti-del-lancio-in-locale)](#limiti-del-lancio-in-locale) |

---

## Finestra di estrazione vuota

Il batch di quietanzamento estrae le polizze che hanno la fine della copertura compresa tra:

- L'ultima data elaborata.
- La data precedente più `Durata_periodo`.

La data finale della finestra è esclusa e il periodo massimo è di 31 giorni.

### Verificare l'ultima data elaborata

Per controllare l'ultima data elaborata della compagnia 3, eseguire:

```sql
SELECT *
FROM PGELABORATIONDATE
WHERE IDCOMPANY = 3;
```

### Esempio: dati rilevati il 19/11/2026

| Ambiente | Ultima data elaborata | Polizze nella finestra |
|---|---|---|
| `dev3` | 26/08/2026 | 0 polizze con 1 giorno |
| `dev1` | 04/12/2027 | 1 polizza MTPL con almeno 13 giorni; nessuna CASCO entro 31 giorni |

Se la finestra di estrazione è vuota, è possibile:

- Aumentare il valore di `Durata_periodo`.
- Utilizzare un ambiente differente.

**Nota:** non esiste un parametro che permetta di limitare il lancio a un numero specifico di polizze.

---

## Limiti del lancio in locale

Il lancio locale è utile per verificare alcuni aspetti del batch, ma non permette di testare l'intero processo di elaborazione delle polizze.

### Cosa si può verificare

In locale è possibile verificare:

- La corretta lettura dei parametri.
- I blocchi di validazione eseguiti all'avvio.
- La query di estrazione con i valori passati.
- Il numero di polizze estratte.

### Cosa NON si può verificare

Non è possibile verificare l'effettiva elaborazione delle singole polizze.

Durante il caricamento del contratto, la cache dei prodotti cerca un container CDI, ma non riesce a trovarlo.

L'errore rilevato è:

```text
Unable to locate CDIProvider
```

Il problema dipende dalla configurazione del classpath del launcher:

- Sono presenti soltanto le API CDI.
- Nei POM del batch HU non è presente un'implementazione CDI come Weld.

### Attenzione allo stato finale

Anche in presenza di questo problema, il batch può terminare con stato:

```text
FINISHED_OK
```

Il thread di elaborazione può infatti terminare in errore, mentre il batch restituisce comunque uno stato finale positivo.

Di conseguenza, si può ottenere:

- Batch: `FINISHED_OK`.
- Polizze estratte: maggiore di 0.
- Polizze elaborate: 0.

Non bisogna quindi considerare `FINISHED_OK` come garanzia dell'avvenuta elaborazione delle polizze.

### Possibile soluzione

Per abilitare l'elaborazione completa anche in locale sarebbe necessario aggiungere un container CDI per i test, ad esempio `weld-se` in scope `test`.

Si tratta però di una nuova dipendenza, la cui introduzione deve essere valutata e approvata dal TL.

Sugli ambienti il container CDI dovrebbe essere presente (informazione dedotta, non verificata).

**Conclusione:** per verificare l'elaborazione effettiva delle polizze è necessario eseguire il batch su un ambiente tramite Airflow.

---

## Fonti e note

Le informazioni riportate in questa guida derivano da:

- Call del 18/11/2026 con Luis Echeverria e Antonio Leon Sframeli.
- Codice del repository `iiab-hu-pass-platform-batch`.
- Verifiche sul bytecode effettuate con Copilot.
- Esecuzioni locali effettuate il 19/11/2026.
- Esecuzioni effettive su `dev3` e `dev1`.

Le informazioni non verificate direttamente sono indicate come dedotte.

Ultimo aggiornamento: 19/11/2026.