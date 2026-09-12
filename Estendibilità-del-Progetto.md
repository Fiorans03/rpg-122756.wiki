# Estendibilità del Progetto

Il progetto è stato progettato fin dall'inizio per essere facilmente estendibile in più direzioni, grazie all'architettura a strati e all'applicazione dei principi SOLID.

## 🆕 Aggiungere Nuovi Livelli del Dungeon

Per aggiungere un nuovo livello (es. "Rovine Antiche" con stanze 10-12), è sufficiente intervenire su classi specifiche, senza toccare il resto del progetto:

1. **Creare le stanze** in `MapLayoutBuilder` aggiungendo tre nuovi metodi: `initializeRoom10()`, `initializeRoom11()`, `initializeRoom12()`.

2. **Aggiungere il tema** in `ThemeManager.getThemeForRoom()` con una nuova condizione (es. `if (room >= 10 && room <= 12) return "ROVINE";`).

3. **Definire i colori** per il nuovo tema nei metodi `getWallColor()`, `getFloorColor()`, `getObstacleColor()` di `ThemeManager`.

4. **Aggiungere pool di mostri e item** nei metodi `getMonsterPoolForRoom()` e `getItemPoolForRoom()` di `MapLayoutBuilder`.

5. **Aggiungere la navigazione** tra le nuove stanze nei metodi `handleDoor()` e `handleHiddenDoor()` di `NavigationManager`.

6. **Creare il boss** del nuovo livello nel metodo `createBossForRoom()` di `MapLayoutBuilder`.

7. **Definire il tempo di respawn** del boss in `getBossRespawnMinutes()`.

**Nessuna modifica** è richiesta a `GameEngine`, `CombatSystem` o `MainFX`.

## 🐉 Aggiungere Nuovi Mostri

Per aggiungere un nuovo mostro:

1. Creare un'istanza di `Monster` specificando statistiche (HP, attacco, difesa), XP reward, drop possibili, debolezza e resistenza.
2. Aggiungerla al pool appropriato in `MapLayoutBuilder.getMonsterPoolForRoom()`.
3. Eventualmente aggiungere un nuovo elemento nel metodo `getElementEmoji()` di `MainFX` per mostrare l'emoji dell'elemento.

## 🧪 Aggiungere Nuove Pozioni e Ricette

Per aggiungere una nuova pozione:

1. **Nuova ricetta**: aggiungere in `RecipeDatabase.initializeRecipes()` creando un nuovo oggetto `Potion` con il relativo `PotionEffect` e registrandolo nel `possibleRecipes` con il valore target.

2. **Nuovo tipo di effetto**: se la pozione ha un effetto non ancora esistente:
   - Aggiungere un nuovo valore all'enum `PotionEffect.EffectType`
   - Gestire il nuovo caso nel metodo `CombatSystem.usePotion()`
   - Se l'effetto ha durata (buff/debuff/veleno): gestire in `ActiveEffect` e nel metodo `tickEffects()` di `Alchemist` e `Monster`

## 🎨 Aggiungere Nuovi Temi Visivi

Per aggiungere un nuovo tema visivo:

1. Aggiungere il tema in `ThemeManager.getThemeForRoom()` con il range di stanze corrispondente.
2. Definire i colori in tutti i metodi `get___Color(String theme)` di `ThemeManager`.
3. Aggiungere il messaggio tematico per gli ostacoli nel metodo `MainFX.handleMove()`.

## 📱 Portare il Gioco su Altre Piattaforme

L'architettura a strati permette di sostituire **solo il layer UI**, mantenendo invariati Model e Game Layer:

**Versione Web** → Sostituire `MainFX` con un frontend React/Vue/Angular ed esporre `GameEngine` tramite API REST (Spring Boot). Model e Game Layer rimangono invariati.

**Versione Mobile (Android)** → Sostituire `MainFX` con Jetpack Compose. Model e Game Layer rimangono invariati.

**Versione Console/Testuale** → Sostituire `MainFX` con una UI testuale basata su `Scanner` e `System.out`. Model e Game Layer rimangono invariati.

**Versione Multiplayer** → Aggiungere un layer di networking sopra `GameEngine`. Model e Game Layer rimangono invariati.

Questo è possibile perché `GameEngine`, `CombatSystem`, `NavigationManager` e tutte le classi del Model non hanno alcuna dipendenza da JavaFX.

## 🔌 Integrare Nuove Funzionalità

### Sistema di Achievement
Creare una nuova classe `AchievementManager` che viene notificata da `GameEngine` degli eventi rilevanti (vittorie, level up, ricette scoperte). Nessuna modifica alle classi esistenti è necessaria.

### Sistema di Quest
Creare una classe `QuestManager` che si integra con `GameEngine` per tracciare il progresso delle missioni, con una UI dedicata in `MainFX`.

### Sistema di NPC e Dialoghi
Creare una classe `NPC` (che può implementare `Combatant` se combattente, o una nuova interfaccia dedicata) e un `DialogSystem` per gestire i dialoghi. Aggiungere un nuovo tile `TILE_NPC` in `TileConstants`.

### Sistema Meteo/Tempo
Creare una classe `WeatherSystem` che viene aggiornata da `GameEngine` ad ogni turno, con `ThemeManager` che modifica i colori in base alle condizioni meteo.

## 🧩 Test e Qualità

Il progetto include **46 test JUnit 5** che coprono le classi principali:

- **RecipeDatabaseTest** (5 test) → verifica il database delle ricette
- **NavigationManagerTest** (7 test) → verifica la navigazione tra stanze e i respawn boss
- **CombatSystemTest** (4 test) → verifica la logica di combattimento
- **AlchemistTest** (10 test) → verifica la progressione e le statistiche del giocatore
- **MonsterTest** (7 test) → verifica la logica dei mostri
- **InventoryTest** (8 test) → verifica il sistema inventario
- **AlchemyBookTest** (5 test) → verifica il libro alchemico

Ogni nuova funzionalità dovrebbe essere accompagnata da test corrispondenti per garantire la **non-regressione** del codice esistente.