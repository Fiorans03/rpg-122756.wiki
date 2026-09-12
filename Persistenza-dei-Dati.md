# Persistenza dei Dati

## 🎯 Strategia

Il progetto utilizza il formato **JSON** come meccanismo di persistenza, attraverso la libreria **Gson** (Google JSON).

## 🏛️ Architettura della Persistenza

La persistenza è gestita attraverso il pattern **Dependency Inversion**. Il `GameEngine` dipende dall'interfaccia astratta `SaveManager` (nel package `persistence/api/`), non dalla sua implementazione concreta. Questo permette di sostituire il meccanismo di salvataggio senza modificare il resto del codice.

**Flusso delle dipendenze:**

**GameEngine** (dipende dall'interfaccia)

↓

 usa

**SaveManager** (interfaccia in `persistence/api/`)

↓
 
implementa

**JsonSaveManager** (implementazione concreta in `persistence/impl/`)

## 📝 Struttura del File di Salvataggio

Ogni partita viene salvata in un file `.json` nella cartella `saves/`. La struttura del file contiene:

- **alchemist**: tutte le statistiche del giocatore (nome, HP, AP, ATT, DEF, livello, XP), inventario completo e debolezze scoperte
- **discoveredIngredients**: lista degli ingredienti conosciuti per il libro alchemico
- **currentLevelIndex**: indice del livello corrente del dungeon
- **currentRoomId**: identificativo della stanza corrente

## 🔧 Implementazione

### Salvataggio
Il metodo `save()` utilizza `Gson` per serializzare l'oggetto `GameState` in formato JSON e lo scrive su file tramite `FileWriter`. La configurazione `setPrettyPrinting()` rende il JSON leggibile per il debugging.

### Caricamento
Il metodo `load()` legge il file JSON tramite `FileReader` e lo deserializza in un oggetto `GameState` usando `Gson.fromJson()`. In caso di errore (file corrotto o inesistente), il metodo restituisce `null`.

## 📁 Organizzazione dei File

- I salvataggi sono memorizzati nella cartella `saves/` (creata automaticamente se non esistente)
- Ogni salvataggio ha un nome personalizzabile dall'utente tramite `TextInputDialog`
- L'estensione `.json` viene aggiunta automaticamente se mancante
- Prima della sovrascrittura di un file esistente, viene richiesta conferma all'utente tramite `Alert.CONFIRMATION`
- Il caricamento avviene tramite `ChoiceDialog` che mostra tutti i salvataggi disponibili

## 🔄 Cosa Viene Salvato

**Alchemist** → Tutte le statistiche, inventario, livello, XP, debolezze scoperte
**discoveredIngredients** → Ingredienti conosciuti per il libro alchemico
**currentLevelIndex** → Livello corrente del dungeon
**currentRoomId** → Stanza corrente

## ⚠️ Cosa NON Viene Salvato

- **Posizione mostri/item nelle stanze**: viene rigenerata al caricamento tramite `MapLayoutBuilder`
- **Timer di respawn dei boss**: i boss rispawnano secondo i tempi predefiniti
- **Stato degli effetti attivi**: veleni, buff e debuff vengono resettati

## 🚀 Estendibilità

Grazie all'interfaccia `SaveManager`, è possibile estendere il sistema di persistenza in diverse direzioni senza modificare il codice esistente:

1. **Cambiare formato**: implementare `XmlSaveManager`, `YamlSaveManager`, ecc.
2. **Salvataggio cloud**: implementare `CloudSaveManager` con API REST
3. **Crittografia**: implementare `EncryptedSaveManager` che wrappa un altro `SaveManager` (pattern Decorator)
4. **Salvataggi automatici**: aggiungere un `AutoSaveManager` con timer

Nessuna di queste modifiche richiederebbe cambiamenti al `GameEngine` o al `MainFX`, grazie al principio di **Dependency Inversion**.