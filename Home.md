# Brix V&S by nitrobrix.pl

### Aplikacja wyceniająca przedmioty LEGO® Star Wars™

*Marketplace z algorytmem wyceny zestawów i minifigurek na podstawie historycznych danych rynkowych*

![[Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![[FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![[PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![[Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![[Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![[SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)

**Praca inżynierska** · Uniwersytet WSB Merito Wrocław · Wydział Finansów i Zarządzania · Informatyka · 2026

</div>

---

## 📑 Spis treści

- [[O projekcie](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-o-projekcie)](#-o-projekcie)
- [[Problem i cel](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-problem-i-cel)](#-problem-i-cel)
- [[Jak działa wycena](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-jak-dzia%C5%82a-wycena)](#-jak-działa-wycena)
- [[Architektura](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-architektura)](#-architektura)
- [[Stos technologiczny](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-stos-technologiczny)](#-stos-technologiczny)
- [[Model danych](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-model-danych)](#-model-danych)
- [[Szybki start](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-szybki-start)](#-szybki-start)
- [[Struktura repozytorium](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-struktura-repozytorium)](#-struktura-repozytorium)
- [[Roadmapa](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-roadmapa)](#-roadmapa)
- [[Autor](https://claude.ai/chat/f769064c-554b-4c39-891c-004e807decf6#-autor)](#-autor)

---

## 🎯 O projekcie

**Brix V&S** (*Value & Sell*) to aplikacja webowa pełniąca rolę marketplace'u dla kolekcjonerów LEGO Star Wars, rozbudowana o **autorski algorytm wyceny** używanych i nowych zestawów oraz minifigurek.

Wycena używanych przedmiotów kolekcjonerskich jest dziś procesem żmudnym — wymaga ręcznego przeglądania danych z wielu źródeł (np. giełdy **BrickLink**). Brix V&S automatyzuje ten proces: pobiera uśrednione ceny transakcyjne, a następnie koryguje je o **rzeczywisty stan przedmiotu** — braki, uszkodzenia, brak pudełka czy instrukcji.

> [!NOTE]
> Projekt jest częścią pracy inżynierskiej. Zakres nie obejmuje produkcyjnej bramki płatności — nacisk położony jest na architekturę wyceny i listowania produktów.

---

## ❓ Problem i cel

| | |
|---|---|
| **🔬 Problem badawczy** | Czy zautomatyzowany algorytm, bazujący na danych transakcyjnych z ostatnich 6 miesięcy i słowniku deprecjacji stanu, generuje precyzyjne i akceptowalne rynkowo wyceny? |
| **🎯 Cel** | Zaprojektowanie, implementacja i weryfikacja aplikacji marketplace z algorytmem wyceny zestawów i minifigurek LEGO Star Wars. |
| **📏 Weryfikacja** | Porównanie wycen algorytmu z wyceną manualną na próbie rzeczywistych obiektów kolekcjonerskich. |

---

## 🧮 Jak działa wycena

```mermaid
flowchart LR
    A[📦 Przedmiot<br/>numer zestawu / figurki] --> B[🌐 Dane rynkowe<br/>BrickLink · 6 mies.]
    B --> C[💰 Cena bazowa<br/>średnia transakcyjna]
    A --> D[🔍 Ocena stanu<br/>wady · braki · kompletność]
    D --> E[📉 Słownik deprecjacji<br/>kary procentowe]
    C --> F{⚙️ Algorytm<br/>korekty}
    E --> F
    F --> G[✅ Wycena końcowa]
    G --> H[🛒 Ogłoszenie<br/>w marketplace]
```

### Czynniki korygujące wartość

| Kategoria | Przykłady | Charakter korekty |
|---|---|---|
| 🧩 **Kompletność** | brakujące elementy, brak minifigurki | kara procentowa |
| 🩹 **Uszkodzenia** | rysy, przebarwienia, pęknięcia, starte nadruki | kara wg słownika wad |
| 📦 **Pudełko** | brak / zniszczone pudełko | **zależna od roku wydania** — im starszy zestaw, tym wyższa kara |
| 📖 **Instrukcja** | brak / uszkodzona instrukcja | **zależna od roku wydania** |

> [!TIP]
> Wysokość kar wiekowych (pudełko, instrukcja) wyznaczana jest na podstawie danych rynkowych z BrickLink — porównania cen egzemplarzy kompletnych i niekompletnych z różnych roczników.

---

## 🏗️ Architektura

```mermaid
flowchart TB
    subgraph Client["🖥️ Klient"]
        UI[Frontend / Swagger UI]
    end

    subgraph Backend["⚙️ Backend · FastAPI"]
        API[REST API]
        ALG[Moduł wyceny]
        ETL[Import danych ETL]
    end

    subgraph Docker["🐳 Docker Compose"]
        DB[(PostgreSQL 15<br/>lego_db)]
        CACHE[(Redis 7<br/>cache)]
    end

    EXT[🌐 BrickLink]

    UI <--> API
    API --> ALG
    ALG <--> DB
    ALG <-.-> CACHE
    ETL --> DB
    ALG <-.-> EXT
```

---

## 🛠️ Stos technologiczny

| Warstwa | Technologia | Rola |
|---|---|---|
| Backend | **Python + FastAPI** | REST API, automatyczna dokumentacja (Swagger) |
| ORM | **SQLAlchemy** | mapowanie obiektowo-relacyjne |
| Baza danych | **PostgreSQL 15** | przechowywanie przedmiotów, wad, ogłoszeń |
| Cache | **Redis 7** | buforowanie cen rynkowych |
| Konteneryzacja | **Docker / Docker Compose** | powtarzalne środowisko uruchomieniowe |
| Źródło danych | **BrickLink** | historyczne ceny transakcyjne |

---

## 🗄️ Model danych

```mermaid
erDiagram
    MARKETPLACE_ITEM ||--o{ CONDITION_DEFECT : "może mieć"
    MARKETPLACE_ITEM {
        int id PK
        string item_number
        string name
        string type
        int release_year
        float base_price
        float final_price
    }
    CONDITION_DEFECT {
        int id PK
        string name
        string category
        float penalty_percent
    }
```

Dane początkowe ładowane są skryptem `data_import.py` z plików CSV (UTF-8, separator `;`):

| Plik | Zawartość |
|---|---|
| `damage_table.csv` | słownik wad i kar (deprecjacja stanu) |
| `PoF.csv` | katalog przedmiotów (zestawy, minifigurki) |

---

## 🚀 Szybki start

<details>
<summary><b>1. Sklonuj repozytorium</b></summary>

```bash
git clone https://github.com/PejaMetin2137/Brix-V-S-by-nitrobrix.pl.git
cd Brix-V-S-by-nitrobrix.pl
```
</details>

<details>
<summary><b>2. Uruchom bazę danych i cache (Docker)</b></summary>

```bash
docker compose up -d
```

Uruchamia kontenery `lego_marketplace_db` (PostgreSQL, port `5432`) oraz `lego_marketplace_redis` (Redis, port `6379`).
</details>

<details>
<summary><b>3. Przygotuj środowisko Pythona</b></summary>

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
pip install -r requirements.txt
```
</details>

<details>
<summary><b>4. Zaimportuj dane</b></summary>

```bash
python data_import.py
```
</details>

<details>
<summary><b>5. Uruchom API</b></summary>

```bash
uvicorn main:app --reload
```

| Adres | Opis |
|---|---|
| http://127.0.0.1:8000 | API |
| http://127.0.0.1:8000/docs | Swagger UI — interaktywna dokumentacja |
</details>

---

## 📂 Struktura repozytorium

```
brix_V-S/
├── main.py              # aplikacja FastAPI, endpointy
├── database.py          # połączenie z PostgreSQL, SessionLocal
├── models.py            # modele SQLAlchemy (MarketplaceItem, ConditionDefect)
├── data_import.py       # ETL — import danych z CSV
├── damage_table.csv     # słownik wad
├── PoF.csv              # katalog przedmiotów
├── docker-compose.yml   # PostgreSQL + Redis
├── requirements.txt
└── README.md
```

---

## 🗺️ Roadmapa

- [x] Modele danych i połączenie z bazą (SQLAlchemy + PostgreSQL)
- [x] Środowisko Docker (PostgreSQL, Redis)
- [x] Import danych ETL z plików CSV
- [x] Szkielet API (FastAPI)
- [ ] Moduł pobierania cen z BrickLink (dane z 6 miesięcy)
- [ ] Algorytm wyceny z karami zależnymi od roku wydania
- [ ] Endpoint `/evaluate` — wycena przedmiotu
- [ ] CRUD ogłoszeń marketplace
- [ ] Cache cen w Redis
- [ ] Testy: wycena algorytmiczna vs wycena manualna
- [ ] Frontend
- [ ] 🔮 *Kierunek rozwoju:* rozpoznawanie wad ze zdjęć (Computer Vision)

---

## 👤 Autor

| | |
|---|---|
| **Autor** | Mikołaj Suchodolski |
| **Uczelnia** | Uniwersytet WSB Merito Wrocław |
| **Kierunek** | Informatyka |
| **Opiekun** | dr inż. Natalia Piórkowska |
| **Rok** | 2026 |

---

<div align="center">

<sub>LEGO® jest znakiem towarowym grupy LEGO. Star Wars™ jest znakiem towarowym Lucasfilm Ltd. Projekt ma charakter edukacyjny i nie jest powiązany z tymi podmiotami ani przez nie wspierany.</sub>

</div>
