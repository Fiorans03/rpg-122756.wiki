# Responsabilità delle Classi

Il progetto segue il principio di **Single Responsibility (SRP)**: ogni classe ha una responsabilità ben definita e circoscritta.

## 🎭 Entità di Dominio (`model/entities/`)

| Classe | Responsabilità |
|--------|----------------|
| `Alchemist` | Rappresenta il giocatore: statistiche (HP, AP, ATT, DEF), inventario, effetti attivi, progressione (livello, XP), debolezze scoperte |
| `Monster` | Rappresenta un nemico: statistiche, drop, debolezza, resistenza, flag boss, effetti attivi |
| `ActiveEffect` | Effetto temporaneo applicato a un'entità (buff, debuff, veleno) con durata |
| `Combatant` (interfaccia) | Contratto per entità combattenti: espone solo i metodi necessari al combattimento |

## 🎒 Sistema Oggetti (`model/items/`)

| Classe | Responsabilità |
|--------|----------------|
| `Item` | Classe base per tutti gli oggetti (nome, descrizione, valore, quantità) |
| `Ingredient` | Estende `Item`: rappresenta un ingrediente alchemico |
| `Potion` | Estende `Item`: rappresenta una pozione con costo AP ed effetto |
| `PotionEffect` | Descrive l'effetto di una pozione (tipo, magnitudine, durata, elemento) |
| `Inventory` | Gestisce l'inventario con capacità limitata e operazioni add/remove/clear |

## 🧪 Crafting (`model/crafting/`)

| Classe | Responsabilità |
|--------|----------------|
| `Recipe` | Rappresenta una ricetta: nome, valore target, pozione risultante, ingredienti suggeriti |
| `RecipeDatabase` | Database di tutte le 16 ricette possibili, accessibile per valore |
| `AlchemyBook` | Ricette scoperte dal giocatore e ingredienti conosciuti |

## 🌍 Mondo di Gioco (`model/world/`)

| Classe | Responsabilità |
|--------|----------------|
| `Room` | Singola stanza: descrizione, uscite, mostro, item a terra, stato "cleared" |
| `DungeonLevel` | Singolo livello: collezione di stanze, stanza iniziale e boss |
| `Dungeon` | Gestisce l'intera struttura del dungeon e la posizione corrente del giocatore |
| `Direction` (enum) | Direzioni cardinali per il movimento |

## ⚙️ Logica di Gioco (`game/`)

| Classe | Responsabilità |
|--------|----------------|
| `CombatSystem` | **Solo** logica di combattimento: calcolo danni, uso pozioni, risoluzione vittoria, effetti a turni |
| `GameEngine` | Coordinatore dello stato di gioco: tiene insieme Alchemist, Dungeon, AlchemyBook, CombatSystem, SaveManager |
| `NavigationManager` | Gestisce la navigazione tra stanze: porte, porte nascoste, conferma boss, messaggi tematici |
| `MapLayoutBuilder` | Costruisce le mappe delle 9 stanze (layout, mostri, item, boss) e gestisce il respawn |
| `DungeonBuilder` | Costruisce il dungeon iniziale (backend model, indipendente dalla UI) |

## 💾 Persistenza (`persistence/`)

| Classe | Responsabilità |
|--------|----------------|
| `GameState` | DTO puro con tutti i dati da serializzare (Alchemist, ingredienti, livello, stanza) |
| `SaveManager` (interfaccia) | Contratto per la persistenza: `save()` e `load()` |
| `JsonSaveManager` | Implementazione JSON con Gson |

## 🎨 Interfaccia Utente

| Classe | Responsabilità |
|--------|----------------|
| `MainFX` | **Solo** UI JavaFX: rendering, overlay, input utente, orchestrazione chiamate al model |
| `ThemeManager` | Mappa stanze a temi visivi e restituisce colori per ogni tipo di tile |
| `TileConstants` | Costanti per i tipi di tile (muro, pavimento, albero, porta, mostro, boss, item) |