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
<details> <summary>Struttura logica</summary>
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
</details>