# Smart Mars Colony — Backend 1.1.3 (Πανεπιστημιακό Project 2026–2027)

[![CI](https://github.com/train-cell/smart-mars-colony/actions/workflows/ci.yml/badge.svg)](https://github.com/train-cell/smart-mars-colony/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-OpenAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](docs/koino/openapi.json)
[![Tests](https://img.shields.io/badge/Tests-202_Passing_%7C_93.3%25_Cov-brightgreen?style=flat-square)](docs/backend/09-dokimes.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Discussions](https://img.shields.io/badge/GitHub-Discussions-6E5494?style=flat-square&logo=github)](https://github.com/train-cell/smart-mars-colony/discussions)

> **English summary:** Educational Python/FastAPI/SQLite simulation backend for a Mars colony across three subsystems — **Life Support**, **Resources & Greenhouses**, and **Rover Missions** — featuring deterministic physics models, Preview & Confirm atomic commands, idempotency keys, real-time scheduling, dust-storm scenarios, and full OpenAPI documentation (built for a 2026–2027 university HCI course).

Πανεπιστημιακό Python/FastAPI/SQLite backend για τα τρία υποσυστήματα της εργασίας εξαμήνου 2026–2027 (Smart Mars Colony): υποστήριξη ζωής, πόροι/θερμοκήπια και αποστολές rover. Αναπτύχθηκε στα πλαίσια του πανεπιστημιακού μαθήματος ως το επιχειρησιακό backend που υποστηρίζει τη διασύνδεση με το frontend UI και τις απαιτήσεις αλληλεπίδρασης ανθρώπου-υπολογιστή (HCI / Norman / HTA). Παρέχει μετρήσεις με προέλευση, φυσικές προβλέψεις, μόνιμες προεπισκοπήσεις (Preview & Confirm), επιβεβαιωμένες εντολές, πραγματικό χρονικό προγραμματισμό, συναγερμούς και κοινό σενάριο καταιγίδας.

## Εγκατάσταση και εκκίνηση

```sh
uv sync --frozen --extra dev
cp .env.example .env
uv run --frozen alembic upgrade head
uv run --frozen python -m scripts.arxika_dedomena
uv run --frozen uvicorn backend.app.main:efarmogi --host 127.0.0.1 --port 8000
```
Οι εντολές εκτελούνται από τη ρίζα του repository. Χρειάζεται Python ≥3.12. Το `uv.lock` κλειδώνει τις ακριβείς εκδόσεις· το `--frozen` αποτρέπει σιωπηλή ανανέωσή τους. Η εφαρμογή δεν κατασκευάζει πίνακες στην εκκίνηση: προηγείται υποχρεωτικά το Alembic. Η αρχικοποίηση δεδομένων είναι επαναλήψιμη και συμπληρώνει παλιά δεδομένα χωρίς διαγραφή. Το `--reset` διαγράφει τα δεδομένα της επιλεγμένης εκπαιδευτικής βάσης και προορίζεται μόνο για συνειδητή επαναφορά.


Έλεγχος: `http://127.0.0.1:8000/api/v1/ygeia`. Διαδραστική τεκμηρίωση: `/docs`, εναλλακτική `/redoc`, πλήρες συμβόλαιο `/openapi.json` και αποθηκευμένο `docs/koino/openapi.json`. Το `/health` είναι τεκμηριωμένη συμβατική ανακατεύθυνση προς το Greeklish endpoint υγείας.

## Ταυτότητα και βασική ροή

Κάθε προστατευμένη πράξη χρειάζεται `X-Id-Xristi`: `xristis_zwis`, `xristis_porwn`, `xristis_apostolwn`, `syntonistis`. Άγνωστος/ανενεργός ή απών χρήστης →401. Η κεφαλίδα `X-Rolos` δεν εκχωρεί ρόλους. Ο συντονιστής εγκρίνει κοινές αποφάσεις και μεταβιβάζει προσωρινά επιχειρησιακούς ρόλους με πεδίο και λήξη.

Ανάγνωση → προεπισκόπηση → ρητή επιβεβαίωση → ανάκτηση εντολής → βήμα χρόνου/έλεγχος αποτελέσματος. Το preview διατηρείται στη βάση 15min πραγματικού και προσομοιωμένου χρόνου, δεσμεύεται σε χρήστη/στόχο/στιγμιότυπο και καταναλώνεται μία φορά. Άλλαξαν οι είσοδοι;409 και νέα προεπισκόπηση. Επανάληψη με ίδιο `Idempotency-Key` και ίδιο αίτημα επιστρέφει ακριβώς την πρώτη απόκριση.

## Έλεγχοι

```sh
uv run --frozen pytest -q
uv run --frozen pytest --cov=backend/app --cov-branch --cov-report=term-missing
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen python -m scripts.elegxos_onomatodosias
uv run --frozen alembic check
```
Το `alembic check` ελέγχει την επιλεγμένη, ήδη αναβαθμισμένη βάση. Τα tests χρησιμοποιούν ιδιωτικές βάσεις μνήμης ή προσωρινά αρχεία και αντικαθιστούν και τη συνεδρία του lifespan. Δεν χρειάζονται υπάρχον προσωπικό αρχείο SQLite.


Η έκδοση αναπτύχθηκε με ανεξάρτητα αριθμητικά παραδείγματα και δοκιμές φυσικής εκτέλεσης (202/202 επιτυχείς δοκιμές, 93,3% συνδυασμένη κάλυψη και 76/76 HTTP checks παράδοσης). Τα ακριβή αποτελέσματα και η κάλυψη βρίσκονται στο [09-dokimes.md](docs/backend/09-dokimes.md). Ο οδηγός [εκκρεμοτήτων και ελέγχων](docs/backend/18-ekkremotites-kai-elegxoi.md) και το [CHANGELOG.md](CHANGELOG.md) περιγράφουν τις αναβαθμίσεις 1.1.1–1.1.3 και την πλήρη ολοκλήρωση όλων των απαιτήσεων. Η αναφορά του αρχικού audit είναι ιστορική· η κατάσταση της νέας έκδοσης τεκμηριώνεται στο [15-teliki-anafora.md](docs/backend/15-teliki-anafora.md).

## Δομή και παράδοση

```text
backend/app/api/v1/         δημόσια HTTP συμβόλαια
backend/app/ypiresies/      κανόνες και ατομικές εντολές
backend/app/prosomoiwsi/    χρόνος, νερό/ενέργεια, ζωή, κίνηση
backend/app/fysika_montela/ καθαρές μαθηματικές συναρτήσεις
backend/app/montela/        μοντέλα SQLAlchemy
backend/app/apothikes/      ερωτήματα βάσης
backend/tests/             μονάδες, ενοποίηση, σενάρια, συμβόλαια
migrations/                αρχικό σχήμα + ασφαλής αναβάθμιση
scripts/                   αρχικοποίηση, έλεγχοι και εξαγωγή
 docs/backend/             ελληνική τεχνική τεκμηρίωση
 docs/koino/               σύμβαση και ροές προς τη διεπαφή
```

Υπάρχουσα βάση: κρατήστε αντίγραφο SQLite πριν την αναβάθμιση, εκτελέστε `alembic upgrade head` και την επαναλήψιμη αρχικοποίηση, **χωρίς reset**. Η νέα μετανάστευση διορθώνει το παλιό `active_scenario`, προσθέτει τα νέα πεδία και συμφωνεί τις παλιές δεσμεύσεις άρδευσης. Διαδικασία/ανάκτηση: [03-vasi-dedomenwn.md](docs/backend/03-vasi-dedomenwn.md).

Η υλοποίηση είναι τοπική εκπαιδευτική προσομοίωση. Η επιλογή `X-Id-Xristi` δηλώνει λογαριασμό επίδειξης χωρίς κωδικό ή κρυπτογραφικό αποδεικτικό ταυτότητας. Οι αναγνώσεις είναι δημόσιες στην τοπική εγκατάσταση. Δεν παρέχεται δικτυακή αυθεντικοποίηση για δημόσια διάθεση. Η SQLite σειριοποιεί τις εγγραφές· οι χρόνοι προσομοίωσης εξελίσσονται μόνο με ρητή εντολή βήματος. Δεν υπάρχει πραγματική συσκευή, ραδιοζεύξη ή εξωτερική τηλεμετρία.

Τα φυσικά μοντέλα έχουν δηλωμένες εκπαιδευτικές παραδοχές. Τα τελικά διαγράμματα HTA/Norman, οι οθόνες, τα πραγματικά screenshots, οι δοκιμές με χρήστες, τα ονόματα ομάδας και η ομαδική υποβολή `ergasia1.zip` παραμένουν ευθύνη της ομάδας. Η ολοκλήρωση του backend δεν πιστοποιεί την ολοκλήρωση αυτών των παραδοτέων.

## Συνεισφορά & Κοινότητα / Contributing

- Δες το [CONTRIBUTING.md](CONTRIBUTING.md) για εγκατάσταση με `uv`, ελέγχους (`pytest`, `ruff`, `elegxos_onomatodosias`, `alembic check`) και κανόνες ονοματοδοσίας (default branch: `kyrio`).
- Άνοιξε [Issue](https://github.com/train-cell/smart-mars-colony/issues/new/choose) ή μπες στα [GitHub Discussions](https://github.com/train-cell/smart-mars-colony/discussions) για απορίες, προτάσεις σεναρίων ή frontend integration.
- Δες επίσης [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) και [SECURITY.md](SECURITY.md).

## Άδεια / License

Διατίθεται υπό την άδεια [MIT](LICENSE).
