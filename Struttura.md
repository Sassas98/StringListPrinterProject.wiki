# Struttura dell'applicazione

## Componenti principali

- Classe principale (App)
- Gestione input
- Gestione stato applicazione
- Modello dati Pokémon

---

## Stati
MENU → DETTAGLIO → MENU

---

Loop principale
```java
while (running) {
    if (stato == MENU) {
        mostraMenu();
        gestisciInputMenu();
    } else {
        mostraDettaglio();
        gestisciInputDettaglio();
    }
}
```
[!NOTE]
Non usare più loop annidati, ma un unico loop con stato

---

# 🎮 Comandi.md

```markdown
