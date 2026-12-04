# Sicurezza

Se trovi una vulnerabilità (per esempio nella firma HMAC della telemetria, nella gestione dei segreti dei dispositivi o
nell'API), **non aprire una issue pubblica**: usa la funzione *Report a vulnerability* nella scheda **Security** del
repository GitHub. Indica cosa hai trovato, come riprodurlo e l'impatto possibile.

## Buone pratiche per chi installa AgroAI
- Non pubblicare mai il file `.env` né `config.h` del firmware: contengono chiavi e segreti.
- Cambia `API_SECRET` e `DEVICE_HMAC_SECRET` rispetto ai valori di esempio in `.env.example`.
- I dissuasori acustici fisici sono disattivati di default: vedi [docs/SAFETY.md](docs/SAFETY.md).
