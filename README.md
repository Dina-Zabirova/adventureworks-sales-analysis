# Försäljningsanalys – AdventureWorks2025

## Om projektet

Projektet är en inlämningsuppgift inom databaser och SQL. Syftet är att analysera försäljningsdata från AdventureWorks2025 med hjälp av SQL och Python.

### G-delen

- Försäljning per produktkategori.
- Försäljning per månad.
- Försäljning och antal unika kunder per region.
- Kontroll av analysresultat och förklaring av indexering.

### VG-delen

- Återanvändbar rapportfunktion med parameteriserade SQL-frågor.
- Jämförelse av försäljning per produktkategori mellan två tidsperioder.
- Hantering av perioder utan försäljning.
- Kontroll av rapporternas resultat.

## Teknisk miljö

- Python
- Microsoft SQL Server
- ODBC Driver 18 for SQL Server
- SQLAlchemy
- Pandas
- Matplotlib
- Jupyter Notebook

## Installation och körning

1. Klona repot.
2. Skapa en virtuell Pythonmiljö och aktivera den.
3. Installera beroenden med `pip install -r requirements.txt`.
4. Återställ `AdventureWorks2025.bak` i SQL Server.
5. Öppna `analys.ipynb`.
6. Anpassa anslutningsinställningarna till den lokala SQL Server-miljön.
7. Kör samtliga celler i notebooken.

Databasens backupfil ingår inte i repot utan tillhandahålls separat i kursmaterialet.

## Projektfiler

- `analys.ipynb` – analyser, SQL-frågor, visualiseringar, kontroller och slutsatser.
- `requirements.txt` – projektets Pythonberoenden.
- `.gitignore` – filer och mappar som undantas från versionshantering.
- `README.md` – projektbeskrivning och körinstruktioner.