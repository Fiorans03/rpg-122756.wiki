# Architettura e Design Pattern

## 🏗️ Architettura a Strati

Il progetto è organizzato in un'architettura a strati che separa nettamente le responsabilità:
┌─────────────────────────────────────────┐
│ UI Layer (MainFX, ThemeManager) │ ← Solo presentazione
├─────────────────────────────────────────┤
│ Game Layer (GameEngine, CombatSystem, │ ← Logica di gioco
│ NavigationManager, MapLayoutBuilder) │
├─────────────────────────────────────────┤
│ Model Layer (Alchemist, Monster, │ ← Dominio puro
│ Item, Room, Dungeon, Inventory) │
├─────────────────────────────────────────┤
│ Persistence Layer (SaveManager, │ ← Salvataggio
│ JsonSaveManager, GameState) │
└─────────────────────────────────────────┘