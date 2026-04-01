## Configurazione Build Backend (Maven)

### 1. Modifiche Preliminari (Pre-Build)
Prima di lanciare le build, assicurati di aver sistemato i seguenti file:
* **Pom del jib:** Modifica l'argomento sostituendo l'underscore con il trattino.
  * *Da:* `<argument>${project.artifactId}_pass_1</argument>`
  * *A:* `<argument>${project.artifactId}-pass-1</argument>`
* **.ENV:** Verifica che le variabili relative al database (es. `PASS_DB_URL`, `DB_HOST`) puntino all'ambiente corretto (test1, dev1, ecc.).

### 2. Comandi di Build
> **Attenzione:** Tutti i comandi Maven richiedono l'utilizzo del file di settings specifico di Azure passando il parametro `--settings ~/.m2/settings-azure.xml`. Per le build complete sui repository `iiab-hu-insurance`, ricordati di **accendere la VPN Generali e spegnere il proxy**.

* **Build per scaricare le dipendenze Azure Insurance:**
  ```bash
  mvn clean -U install -P azureRepo,developer-env --settings ~/.m2/settings-azure.xml

* **Build per fare SOLO il deploy Azure Insurance (modulo jib):**
  ```bash
  mvn clean install -pl iiab-hu-pass-platform-jib -P azureRepo,developer-env --settings ~/.m2/settings-azure.xml

* **Build saltando i test (es. per PASS Platform HU):**
  ```bash
  mvn clean install -PazureRepo,developer-env --settings ~/.m2/settings-azure.xml -Dmaven.test.skip=true