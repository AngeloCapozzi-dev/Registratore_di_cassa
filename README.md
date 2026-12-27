<img width="1362" height="851" alt="Screenshot 2026-12-27 033004" src="https://github.com/user-attachments/assets/9a1378f9-89c3-4279-acbd-ac329a4e63db" />

# Registratore di Cassa — Bakery POS

Applicazione di punto cassa (POS) per **panetteria / pasticceria**.
Il sistema è composto da tre parti:

- **App Android** (Kotlin + Jetpack Compose) — l'interfaccia di cassa usata dall'operatore.
- **Backend REST** (Python + FastAPI) — la logica applicativa e le API.
- **Database MySQL** — la persistenza di prodotti, scontrini, sessioni di cassa e utenti.

> Progetto dimostrativo / portfolio: mostra una catena completa app mobile → API → database.

---

## Funzionalità

- Login operatore con autenticazione **JWT** (password salvate con hash **bcrypt**).
- Catalogo prodotti a griglia, con barra delle **categorie**.
- **Carrello** con calcolo automatico di netto / IVA / lordo per ogni riga.
- **Chiusura scontrino** con pagamento in **contanti** o **carta**.
- **Apertura / chiusura sessione di cassa** con calcolo del fondo e delle differenze.
- **Report giornaliero** delle vendite (totale scontrini, incasso, contanti, carta).

---

## Architettura

```mermaid
flowchart LR
    A["App Android\n(Kotlin / Compose)"] -->|"HTTP REST + JWT"| B["Backend FastAPI\n(Python)"]
    B -->|"SQLAlchemy / PyMySQL"| C[("MySQL\nbakery_pos")]
```

- L'app Android chiama il backend su `http://10.0.2.2:8000/` (l'indirizzo `10.0.2.2` è l'alias di `localhost` visto dall'emulatore Android).
- Il backend espone API REST protette da token Bearer (tranne `POST /auth/token` e `POST /auth/users`).
- Il backend si collega a MySQL tramite SQLAlchemy e crea automaticamente le tabelle all'avvio se non esistono.

---

## Stack tecnologico

| Livello  | Tecnologie |
|----------|------------|
| Android  | Kotlin 1.9.24, Jetpack Compose (BOM 2024.06.00), Material 3, Retrofit 2.11, OkHttp 4.12, AGP 8.5.0, JDK 17, `minSdk 24`, `targetSdk 34` |
| Backend  | Python, FastAPI, Uvicorn, SQLAlchemy 2, PyMySQL, Passlib (bcrypt), python-jose (JWT), Pydantic |
| Database | MySQL 5.7+ / 8+ |

---

## Struttura del progetto

```
Registratore_di_cassa-main/
├── backend/                    # API REST (FastAPI)
│   ├── app/
│   │   ├── main.py             # avvio app + creazione tabelle + router
│   │   ├── db.py               # configurazione connessione al database
│   │   ├── models.py           # modelli SQLAlchemy (tabelle)
│   │   ├── schemas.py          # schemi Pydantic (request/response)
│   │   ├── security.py         # hashing password + creazione JWT
│   │   ├── deps.py             # dipendenze (sessione DB, utente corrente)
│   │   ├── crud/               # logica di accesso ai dati
│   │   └── routers/            # endpoint HTTP (auth, products, receipts, ...)
│   ├── schema.sql              # DDL delle tabelle
│   └── requirements.txt        # dipendenze Python
│
└── android/                    # App Android (Kotlin + Compose)
    └── app/src/main/java/it/ecfop/bakerypos/
        ├── BakeryPosApp.kt     # Application + ServiceLocator (Retrofit)
        ├── MainActivity.kt
        ├── data/               # Retrofit, DTO, repository
        ├── domain/model/       # modelli di dominio
        └── ui/                 # schermate (login, pos), viewmodel, tema
```

---

## Prerequisiti

- **Python 3.11 / 3.12** (consigliato)
- **MySQL** (in locale, oppure incluso in pacchetti come MAMP / XAMPP)
- **Android Studio** (con un emulatore o un dispositivo fisico)

---

## 1. Database

Crea il database e le tabelle eseguendo lo script `backend/schema.sql`:

```bash
mysql -u root -p < backend/schema.sql
```

In alternativa puoi importarlo da phpMyAdmin (MAMP) o MySQL Workbench.

Poi crea un utente tecnico per il backend (oppure usa l'utente `root`):

```sql
CREATE USER 'bakery_user'@'localhost' IDENTIFIED BY 'bakery_pass';
GRANT ALL PRIVILEGES ON bakery_pos.* TO 'bakery_user'@'localhost';
FLUSH PRIVILEGES;
```

---

## 2. Backend

Installa le dipendenze e avvia il server:

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

- Documentazione interattiva (Swagger UI): <http://localhost:8000/docs>
- La configurazione della connessione al database è in [`backend/app/db.py`](backend/app/db.py):

```python
DATABASE_URL = "mysql+pymysql://bakery_user:bakery_pass@localhost:8889/bakery_pos"
```

> La porta `8889` è quella di **MAMP**. Con un MySQL standard usa `3306`.

---

## 3. Creare un utente (operatore)

Non esistono utenti predefiniti: le password vanno create tramite l'API (vengono salvate come **hash bcrypt**, non in chiaro).

```bash
curl -X POST http://localhost:8000/auth/users \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin123", "role": "admin"}'
```

Credenziali di esempio: operatore **`admin`**, password **`admin123`**.
Il campo `role` accetta i valori `admin` oppure `cashier`.

---

## 4. App Android

1. Apri la cartella `android/` con Android Studio.
2. Avvia un emulatore (o collega un dispositivo).
3. Premi **Run**.

Nella schermata di login inserisci l'operatore e la password creati al punto 3.

> L'app puntella il backend all'indirizzo `http://10.0.2.2:8000/` (configurato in [`BakeryPosApp.kt`](android/app/src/main/java/it/ecfop/bakerypos/BakeryPosApp.kt)).
> Se usi un **dispositivo fisico**, sostituisci `10.0.2.2` con l'IP del PC nella rete locale.

---

## API principali

| Metodo | Endpoint | Descrizione | Auth |
|--------|----------|-------------|:----:|
| POST | `/auth/token` | Login, restituisce il token JWT | No |
| POST | `/auth/users` | Crea un nuovo operatore | No |
| GET  | `/products/` | Elenco prodotti attivi | Sì |
| POST | `/products/` | Crea un prodotto | Sì |
| POST | `/receipts/` | Crea uno scontrino (calcolo IVA + pagamenti) | Sì |
| POST | `/cash-sessions/open` | Apre una sessione di cassa | Sì |
| POST | `/cash-sessions/{id}/close` | Chiude una sessione di cassa | Sì |
| GET  | `/reports/daily?day=YYYY-MM-DD` | Report giornaliero delle vendite | Sì |

---

## Note

- Il segreto JWT (`SECRET_KEY`) in `security.py` è un placeholder: in produzione va sostituito con una variabile d'ambiente.
- Il progetto è a scopo dimostrativo.

---

## Licenza

Progetto distribuito a scopo dimostrativo / didattico.
