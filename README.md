# ecutbildning_DS26_individuell_inl-mningsuppgift_SQL
# Försäljningsuppföljning på AdventureWorks

Individuell inlämningsuppgift i SQL (EC Utbildning). Analys av försäljning per produktkategori, månad och region i AdventureWorks2025, samt en återanvändbar periodrapport (VG).

## Öppna
`Forsaljningsuppfoljning_AdventureWorks.ipynb`

## Förutsättningar
- SQL Server 2025 med databasen **AdventureWorks2025** återställd från `AdventureWorks2025.bak` (ingår inte i repot)
- ODBC Driver 18 for SQL Server
- Python 3 med paketen i `requirements.txt` (pandas, SQLAlchemy, pyodbc, matplotlib, jupyter)

## Installation
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install -r requirements.txt

## Anslutning
Fyll i fälten överst i anslutningscellen i notebooken:
- `server` – namnet på din SQL Server-instans (utan port)
- `port` – `None`, eller porten som heltal
- `auth` – `"windows"` för Windowsinloggning eller `"sql"` för SQL-inloggning (då även `username`)
- `trust_local_certificate` – `True` endast för en egen lokal server med självsignerat certifikat

Vid SQL-inloggning efterfrågas lösenordet dolt när cellen körs. Inget lösenord sparas i koden eller i repot.

## Köra
Kör alla celler uppifrån och ned (Restart Kernel → Run All).
ett arkiv för dataanalys över registrerade försäljning för det fiktiva företaget AdventureWorks. Detta är en del av Försäljningsuppföljning på AdventureWorks Individuell inlämningsuppgift.
