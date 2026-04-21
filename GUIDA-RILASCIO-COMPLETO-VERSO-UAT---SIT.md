> [!IMPORTANT]
> **Nota sulle nomenclature:**
> Gli esempi di seguito si riferiscono all'ambiente **UAT**. Per rilasci in **SIT**, effettuare le seguenti sostituzioni:
> * `test1` → `test2`
> * `dev1` → `dev2`
> * `iiab-deploy-passplatform-uat` → `iiab-deploy-passplatform-sit`
> * `UAT` → `SIT`

---

## 1. Pull Request
L'obiettivo è allineare gli ambienti ed eseguire il merge del codice verso i branch di test.

1.  **Creazione PR:** Eseguire pull request da `devX` a `testX`.
    * **Titolo PR:** `Release gg/mm/aaaa`
    * **Repository coinvolti:**
        * `iiab-hu-insurance`
        * `iiab-hu-portal`
        * `iiab-hu-db`
        * `iiab-hu-pass-platform-batch`
2.  **Approvazione:** Approvare e completare le PR. In caso di conflitti, confrontarsi con **Luis**.
3.  **Monitoraggio:** Verificare l'avvio e l'esito delle pipeline automatiche post-merge.

## 2. Stop Commit
* Comunicare ufficialmente lo **STOP ai commit** per l'ambiente `HU devX` (Chiusura ambiente).

## 3. Test
* Notificare ai tester che possono procedere con i **test di non regressione (NRT)**.

## 4. Chiusura Versioni (Rimozione SNAPSHOT)

### 4.1 iiab-hu-db
* Eseguire la pipeline: `iiab-hu-db-release`
* **Branch:** `testX`

### 4.2 iiab-hu-portal
1.  Effettuare il checkout sul branch `testX`.
2.  Eseguire il comando Maven (sostituendo la versione con quella definita nel POM ma senza suffisso `-SNAPSHOT`):
    ```bash
    mvn versions:set -DgenerateBackupPoms=false -DnewVersion="[VERSION]" --settings ~/.m2/[SETTINGS].xml
    ```
3.  **Commit:** `Release version [VERSION]`
4.  **Push:** Il push avvierà automaticamente la pipeline.

### 4.3 iiab-gel (Verifica RGI)
* Controllare nel POM di `hu-insurance` se è presente una versione `SNAPSHOT`.
* **Se necessario:**
    1.  Comunicare **STOP commit GEL** [version].
    2.  Eseguire pipeline: `iiab-gel-insurance-release` (es. branch `1.17.x`).

### 4.4 iiab-gel-ins-batch (Solo se GEL eseguito)
1.  Attendere il completamento della pipeline GEL.
2.  Aggiornare nel POM la property `<iiab-gel-pass-platform.version>` (rimuovere SNAPSHOT).
3.  **Commit & Push** e attendere la pipeline automatica.
4.  Eseguire pipeline: `iiab-gel-pass-platform-batch-release`.
5.  *Manovra di emergenza:* Se non parte, lanciare manualmente `iiab-gel-ins-batch`.
6.  Comunicare la **riapertura dei commit GEL**.

### 4.5 iiab-hu-insurance
1.  **Se GEL è stato aggiornato:**
    * Aggiornare `<iiab-gel.version>` nel POM.
    * **Commit:** `Update gel vr. [version]`
2.  **Sempre:**
    * Eseguire pipeline: `iiab-hu-insurance-release` e attendere il termine.
    * Eseguire pipeline: `iiab-hu-insurance` con i seguenti parametri:
        * **Tag:** `v/x.x.x`
        * **Flag:** Attivare `Publish artifacts` e `Bypass Kiuwan`.

### 4.6 iiab-hu-pass-platform-batch
1.  Attendere il termine di `iiab-hu-insurance`.
2.  Checkout su branch `testX`.
3.  **Se GEL è stato aggiornato:** Aggiornare versioni di `iiab-gel-pass-platform-batch`, `iiab-gel-pass-platform` e `iiab-affiliate-pass-platform`.
4.  **Commit & Push**.
5.  Eseguire pipeline: `iiab-hu-pass-platform-batch-release`.
6.  *Manovra di emergenza:* Se necessario, lanciare manualmente `iiab-hu-pass-platform-batch-ci`.

## 5. Riapertura Commit
* Comunicare la **riapertura dei commit** per `HU devX`.

## 6. Deploy

### 6.1 Verifiche Preliminari
* Verificare che tutti i commit siano andati a buon fine.
* Comunicare la versione definitiva ad **Alexandra**.

### 6.2 Pipeline di riferimento
* **UAT:** `iiab-deploy-passplatform-uat`
* **SIT:** `iiab-deploy-passplatform-sit`

### 6.3 Configurazione Pipeline
* **Branch:** `main` (sia per UAT che SIT).
* **Resources:** Inserire le versioni chiuse negli step precedenti (db, portal, insurance).

### 6.4 Stage Intermedi (Test / NRT)
*Se il deploy non è immediato:*
* Eseguire gli step: `Prepare` -> `HelmDiff_core_testX` -> `TEST X`.
* Attendere l'esito dei tester.

### 6.5 Stage di Deploy Ambiente
* Eseguire `HelmDiffCore_ambiente`.
* Selezionare l'ambiente target (`UAT` o `SIT`).

### 6.6 Esecuzione
* Lanciare la pipeline, approvare il deploy e attenderne la fine.

### 6.7 Batch
* Approvare la pipeline `iiab-hu-pass-platform-batch-cd-uat / sit`.
* *Manovra di emergenza:* Se non parte, lanciare manualmente (branch `main`).

### 6.8 Comunicazioni
* Notificare **l'inizio** del rilascio.
* Notificare **la fine** del rilascio.

## 7. Rilascio Risorse PASS (Se richiesto)

### 7.1 Dump
1.  Pipeline: `pass-db-cfg-dump`
2.  **Branch:** `main` | **Environment:** `devX`
3.  Attendere il completamento.

### 7.2 Import
1.  Pipeline: `pass-db-cfg-import-X`
2.  **Configurazione:**
    * **Branch:** `main`
    * **Stage:** Selezionare ambiente (`UAT`/`SIT`)
    * **Resources:** Selezionare **SOLO** il dump generato al punto 7.1.

## 8. JIRA
* Seguire la procedura standard per la creazione della release su Jira.

## 9. Allineamento DEV

### 9.1 Repository Portal
Aggiornare alla nuova versione SNAPSHOT (es. da `1.14.19` a `1.14.20-SNAPSHOT`):
```bash
mvn versions:set -DgenerateBackupPoms=false -DnewVersion="[VERSION+1]-SNAPSHOT" --settings ~/.m2/[SETTINGS].xml
```

### 9.2 Allineamento Branch (testX -> devX)
Eseguire le Pull Request di ritorno da testX a devX per i seguenti repo:

iiab-hu-insurance

iiab-hu-db

iiab-hu-portal

iiab-hu-pass-platform-batch