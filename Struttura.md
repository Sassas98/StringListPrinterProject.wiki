# Struttura dell'applicazione

## Componenti principali

- Classe principale (App)
- Gestione input
- Gestione stato applicazione
- Modello dati Pokémon

---

## Stati

```text
MENU → DETTAGLIO → MENU
```

---

Loop principale
<details> <summary>Struttura logica</summary>
while (running) {
    if (stato == MENU) {
        mostraMenu();
        gestisciInputMenu();
    } else {
        mostraDettaglio();
        gestisciInputDettaglio();
    }
}
</details>