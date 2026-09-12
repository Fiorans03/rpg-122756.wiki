# Architettura e Design Pattern

## 🏗️ Architettura a Strati

Il progetto è organizzato in un'architettura a strati che separa nettamente le responsabilità. Ogni strato ha un ruolo ben definito e comunica solo con lo strato immediatamente inferiore:

**UI Layer** (MainFX, ThemeManager) → Solo presentazione grafica JavaFX

**Game Layer** (GameEngine, CombatSystem, NavigationManager, MapLayoutBuilder) → Logica di gioco

**Model Layer** (Alchemist, Monster, Item, Room, Dungeon, Inventory) → Dominio puro

**Persistence Layer** (SaveManager, JsonSaveManager, GameState) → Salvataggio dati

**Vantaggio**: il Model e il Game Layer sono completamente indipendenti da JavaFX. Questo permette di sostituire l'UI (es. con una versione web o mobile) senza toccare la logica di gioco.

## 🎯 Principi SOLID Applicati

### Single Responsibility Principle (SRP)
Ogni classe ha una singola ragione per cambiare:
- `CombatSystem` si occupa **solo** di combattimento
- `NavigationManager` si occupa **solo** di navigazione
- `MapLayoutBuilder` si occupa **solo** di costruzione mappe
- `MainFX` si occupa **solo** di UI

### Open/Closed Principle (OCP)
- `PotionEffect.EffectType` (enum) permette di aggiungere nuovi tipi di effetto senza modificare il codice esistente
- `ThemeManager` permette di aggiungere nuovi temi senza modificare le classi esistenti
- `SaveManager` (interfaccia) permette nuove implementazioni (XML, database) senza toccare il codice

### Liskov Substitution Principle (LSP)
- `Alchemist` e `Monster` implementano entrambi `Combatant` e sono intercambiabili nel `CombatSystem`
- `Ingredient` e `Potion` estendono `Item` e sono intercambiabili nell'inventario

### Interface Segregation Principle (ISP)
- `Combatant` ha solo 7 metodi essenziali per il combattimento
- `SaveManager` ha solo 2 metodi (`save`, `load`)
- Nessuna interfaccia "grasso" con metodi non utilizzati

### Dependency Inversion Principle (DIP)
- `GameEngine` dipende dall'interfaccia `SaveManager`, non da `JsonSaveManager`
- `CombatSystem` non dipende da classi concrete di entità, ma dall'interfaccia `Combatant`

## 🔧 Design Pattern Utilizzati

### Strategy Pattern
`PotionEffect` implementa il pattern Strategy: ogni tipo di effetto (HEAL, DAMAGE, BUFF, POISON, ecc.) è un comportamento diverso che viene applicato dal `CombatSystem` in modo uniforme.

### Builder Pattern
`MapLayoutBuilder` e `DungeonBuilder` seguono il pattern Builder: costruiscono oggetti complessi (mappe, dungeon) passo dopo passo.

### State Pattern (implicito)
`MainFX` gestisce stati diversi (esplorazione, combattimento, overlay) attraverso variabili booleane e metodi dedicati.

### Observer Pattern (implicito)
Il sistema di messaggi (`GameEngine.addMessage()` → `MainFX.updateDialog()`) funziona come un semplice sistema di notifica.

### MVC Pattern
- **Model**: `Alchemist`, `Monster`, `Dungeon`, `Inventory`
- **View**: `MainFX` (rendering JavaFX)
- **Controller**: `GameEngine`, `CombatSystem`, `NavigationManager`

## 📦 Organizzazione dei Package

Il progetto è suddiviso nei seguenti package, ognuno con una responsabilità chiara:

**model/entities/** → Entità combattenti (Alchemist, Monster, ActiveEffect, Combatant)

**model/items/** → Oggetti e ingredienti (Item, Ingredient, Potion, PotionEffect)

**model/crafting/** → Sistema alchemico (Recipe, RecipeDatabase, AlchemyBook)

**model/world/** → Struttura del dungeon (Room, DungeonLevel, Dungeon, Direction)

**game/combat/** → Logica combattimento (CombatSystem)

**game/engine/** → Coordinatore (GameEngine)

**game/world/** → Navigazione e mappe (NavigationManager, MapLayoutBuilder, DungeonBuilder)

**persistence/api/** → Interfacce (SaveManager)

**persistence/impl/** → Implementazioni (JsonSaveManager)

**root** → UI (MainFX, ThemeManager, TileConstants)