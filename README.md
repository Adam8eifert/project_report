# 📊 Power BI Report – Customer & Sales Analysis

Tento repozitář obsahuje Power BI projekt zaměřený na analýzu zákazníků, prodeje a kanálů distribuce (E-shop vs. Pobočky).

---

## 📂 Struktura repozitáře
- `project_report.pbix` – hlavní Power BI report
- `/data/` – složka s CSV soubory použitými pro načtení dat
- `README.md` – tento popis projektu

---

## 📝 Popis reportu
Report obsahuje několik stránek:

1. **Úvodní stránka** – přehled hlavních KPI (Revenue, Počet zákazníků, Noví zákazníci).
2. **Dashboard** – vizualizace prodeje podle kanálů (E-shop / Pobočka), mapa poboček a trendy.
3. **Zákazníci** – demografická analýza zákazníků (věk, pohlaví, noví vs. stávající).
4. **Detailní data** – tabulkový přehled transakcí s možností filtrování a mikrografy.

---

## 🔧 Jak otevřít projekt
1. Stáhni si repozitář (`Clone` nebo `Download ZIP`).
2. Otevři soubor `project_report.pbix` v aplikaci **Power BI Desktop**.
3. Pokud chceš obnovit data:
   - Ujisti se, že složka `/data/` je ve stejném umístění.
   - V Power Query zkontroluj, že cesty k CSV souborům sedí.  
     (Pokud ne, bude potřeba upravit zdroje dat na nové cesty.)

---

## 📈 Použitá data
Data jsou uložena v CSV souborech ve složce `/data/`.  
Obsahují například:
- `customer.csv` – seznam zákazníků (jméno, pohlaví, datum registrace, region)
- `sales.csv` – informace o prodejích (datum, cena, množství, kanál)
- `store.csv` – seznam poboček
- `product.csv` – produkty
- další podpůrné tabulky (orders, orderrows, currencyexchange, date …)

⚠️ Data slouží **pouze k demonstračním účelům**.

---

## 💡 Poznámky
- Projekt je v **češtině**, ale obsahuje i některé **business termíny v angličtině** (Revenue, Customer Count…), které jsou v BI běžně používané.
- Pokud otevřeš jen `.pbix` a neupravíš cesty k CSV, uvidíš **vizualizace s daty uloženými uvnitř souboru**.

---

## 👤 Autor Adam Seifert
Vytvořeno jako cvičný projekt v Power BI.  
