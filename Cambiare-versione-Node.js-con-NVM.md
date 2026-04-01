Questa guida rapida spiega come gestire e switchare tra diverse versioni di Node.js su Windows utilizzando **nvm-windows**.

> 💡 **Attenzione:** Esegui sempre il tuo terminale (Prompt dei comandi o PowerShell) come **Amministratore**. In caso contrario, il comando di *use* potrebbe fallire a causa della mancanza di permessi per modificare i symlink di sistema.

## 🛠️ Comandi Principali

### 1. Visualizzare le versioni locali
Controlla quali versioni di Node.js sono già installate e disponibili sul tuo computer:
```bash
nvm list
```

### 2. Installare una nuova versione
Scarica e installa una versione specifica. Puoi sostituire `20.12.2` con il numero della versione desiderata, oppure usare `lts` per ottenere l'ultima versione Long Term Support:
```bash
nvm install 20.12.2
```

### 3. Effettuare lo Switch
Attiva la versione che intendi utilizzare per il tuo progetto attuale:
```bash
nvm use 20.12.2
```

### 4. Verificare l'operazione
Assicurati che il sistema stia ora puntando alla versione corretta:
```bash
node -v
```

---

## 📌 Comandi Extra Utili

Ecco una tabella riassuntiva di altri comandi che potrebbero tornarti utili:

| Comando | Descrizione |
|---|---|
| `nvm list available` | Mostra l'elenco completo di tutte le versioni di Node.js scaricabili online. |
| `nvm uninstall <versione>` | Rimuove dal sistema una versione specifica (es. `nvm uninstall 18.16.0`). |
| `nvm version` | Mostra la versione del gestore nvm-windows attualmente installata. |