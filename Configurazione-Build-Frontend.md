## Configurazione Build Frontend (Angular/NPM)

### 1. Risoluzione Errori di Autenticazione (Errore 401)
Se durante i comandi `npm` ricevi errori di autorizzazione (401) o fallisce il download dai registry Azure/RGI, è necessario configurare l'autenticazione tramite VSTS.

**Passaggi per l'autenticazione:**
1. Dalla cartella principale del progetto, installa il tool globalmente:
   ```bash
   npm install -g vsts-npm-auth --registry [https://registry.npmjs.com](https://registry.npmjs.com) --always-auth false
   ```
2. Posizionati all'interno della cartella `angular` (es. `passportal-client/src/main/angular`) ed esegui:
   ```bash
   vsts-npm-auth -config .npmrc
   ```
   *(Se Visual Studio dà errore, usa il comando alternativo: `vsts-npm-auth -F -C .npmrc` con l'utenza e3xxxx)*
3. **Importante:** Se l'errore persiste, assicurati di ripulire o eliminare eventuali file `.npmrc` vecchi presenti nella tua home utente (`C:/Users/tuoUtente`).

**Casi specifici file .npmrc:**
Se l'errore 401 continua, inserisci manualmente queste righe nel file `.npmrc` (sotto la cartella angular) e rilancia `vsts-npm-auth`:
```ini
@rgi:registry=[https://pkgs.dev.azure.com/GeneraliInsuranceInABox/iiab-rgi-bridge/_packaging/iiab-rgi-bridge/npm/registry/](https://pkgs.dev.azure.com/GeneraliInsuranceInABox/iiab-rgi-bridge/_packaging/iiab-rgi-bridge/npm/registry/)
always-auth=true
```

### 2. Configurazione dei Registry
Assicurati di avere i registry corretti impostati. Dalla cartella `angular`, lancia i seguenti comandi:
```bash
npm config set registry [https://rgiregistrynp.ad.rgigroup.com:8443/repository/npm-group](https://rgiregistrynp.ad.rgigroup.com:8443/repository/npm-group)
npm config set @rgi:registry [https://rgiregistry.ad.rgigroup.com:8443/repository/npm-group/](https://rgiregistry.ad.rgigroup.com:8443/repository/npm-group/)
npm config set @generaligroup [https://pkgs.dev.azure.com/GeneraliInsuranceInABox/iiab-gel/_packaging/iiab-gel/npm/registry/](https://pkgs.dev.azure.com/GeneraliInsuranceInABox/iiab-gel/_packaging/iiab-gel/npm/registry/)
```

### 3. Installazione Dipendenze e Build
Assicurati di essere posizionato nella cartella root del client Angular (es. `.../src/main/angular`).

**Installazione base:**
```bash
npm install
```
*Se l'installazione base fallisce su pacchetti specifici, forza il registry in linea:*
* Per repo RGI: `npm install --@rgi:registry=https://rgiregistry.ad.rgigroup.com:8443/repository/npm-group`
* Per repo Azure: `npm install --@rgi:registry=https://pkgs.dev.azure.com/GeneraliInsuranceInABox/iiab-rgi-bridge/_packaging/iiab-rgi-bridge/npm/registry/`

**Esecuzione della Build:**
```bash
npm run build
# In alternativa, se richiesto da specifici progetti legacy:
npm run build:legacy
```

### 4. Avvio dell'Applicazione (Serve)
Dopo aver completato l'installazione (i passaggi precedenti vanno eseguiti **solo la prima volta**), puoi avviare il server locale. L'app sarà disponibile all'indirizzo `http://localhost:4200/`.

Scegli lo script in base al contesto o alla country su cui stai lavorando:
```bash
npm run serve         # Avvio standard
npm run serve-local   # Puntamento a un'istanza PASS locale
npm run serve-dev1    # Avvio specifico per ambiente dev1
npm run serve-si-dev3 # Avvio specifico per test Slovenia (SI) o Croazia (HR)
```

---

### Workflow Rapido: PASS PORTAL HU (Ungheria)
1. Clona/Scarica il progetto da Azure DevOps (`iiab-hu-portal`).
2. La prima volta, posizionati nella root folder `.\AS\GeneraliHU\PassPortal_HU\iiab-hu-portal` ed esegui:
   ```bash
   mvn clean -U install
   # (Se fallisce per dipendenze Azure, usa: mvn clean -U install -PazureRepo --settings ~/.m2/settings-azure.xml)
   ```
3. Spostati nella directory Angular: `.\AS\GeneraliHU\PassPortal_HU\iiab-hu-portal\iiab-hu-passportal-client\src\main\angular`.
4. Installa i pacchetti NPM:
   ```bash
   npm i
   ```
5. Avvia il portale in locale (puntando a backend locale):
   ```bash
   npm run serve-local
   ```
6. Apri il browser all'indirizzo: `http://localhost:4200/`