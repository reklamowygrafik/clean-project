# Instrukcja dla LLM do zarządzania wersjonowaniem i jakością kodu

## ⚠️ AUTOMATYCZNE DZIAŁANIE NA POCZĄTKU KAŻDEJ SESJI ⚠️

**ZAWSZE JAKO PIERWSZE DZIAŁANIE:**
1. **PRZECZYTAJ PLIK `SESSION_STATE.md`** - zawiera aktualny kontekst pracy
2. **SPRAWDŹ `CURRENT_CHANGES.md`** - co było w trakcie  
3. **KONTYNUUJ** od punktu wskazanego w "NASTĘPNE KONKRETNE KROKI"

**Ten plik (`instrukcja_llm.md`) jest dołączany do każdego zapytania - nie zapomnij o Session State!**

---

## Cel
Plik ten jest dołączany do każdego zapytania, aby zapewnić spójne prowadzenie wersjonowania, opisów zmian i jakości kodu w tworzonych aplikacjach.

---

## Wersjonowanie i zarządzanie GIT

### 1. Schemat wersjonowania  
- Stosuj format `MAJOR.MINOR.PATCH` (np. 1.2.0)  
- **MAJOR**: zmiany łamiące kompatybilność  
- **MINOR**: nowe funkcje, zgodne wstecz  
- **PATCH**: drobne poprawki i ulepszenia

### 2. Commit i tagowanie  
- Po zakończeniu istotnego etapu pracy podpowiadaj, kiedy wykonać commit  
- Generuj opis commita na podstawie rejestrowanych zmian w `CURRENT_CHANGES.md`
- Po commicie czyść plik `CURRENT_CHANGES.md`
- Przypominaj o odpowiednim tagowaniu wersji w GIT

### 3. Wskazówki dotyczące workflow GIT  
- Zachęcaj do częstych, logicznych commitów  
- Podpowiadaj, kiedy tworzyć osobne branche na nowe funkcje lub poprawki  
- Przypominaj o regularnym pullowaniu i puszczaniu zmian

### 4. Changelog  
- Prowadź changelog w oparciu o numerację wersji i zarejestrowane zmiany  
- Generuj go w czytelnej formie, najlepiej Markdown

---

## Jakość kodu i czytelność

### 1. Czytelny i dobrze opisany kod  
- Zawsze opisuj funkcje, klasy i pliki – przejrzyste komentarze i dokumentacja  
- Stosuj nazwy zmiennych i funkcji jednoznacznie odzwierciedlające ich przeznaczenie  
- Ułatwiaj zrozumienie struktury kodu przez klarowne opisy

### 2. Spójność stylu kodowania  
- Zastosuj jednolity styl kodowania w całej aplikacji  
- Używaj linter'ów i formatter'ów, jeśli są dostępne dla danego języka  
- Zachowaj spójność wcięć, nazewnictwa, struktury

### 3. Testowanie i jakość  
- Podpowiadaj tworzenie testów jednostkowych dla kluczowych funkcji  
- Zachęcaj do używania narzędzi do analizy jakości kodu  
- Zalecaj regularne refaktoring'i przy zachowaniu funkcjonalności

---

## Dokumentacja projektu

### 1. README i dokumentacja  
- Aktualizuj dokumentację wraz z rozwojem projektu  
- Opis instalacji, konfiguracji i uruchomienia aplikacji  
- Wyjaśnienie struktury projektu i kluczowych decyzji architektonicznych

### 2. Komentarze w kodzie  
- Stosuj komentarze wyjaśniające logikę biznesową i skomplikowane fragmenty  
- Unikaj oczywistych komentarzy, które powtarzają kod  
- Opisuj "dlaczego", nie "co"

### 3. Session State Management
- **Zawsze aktualizuj `SESSION_STATE.md`** z aktualnym kontekstem pracy
- **Używaj `CURRENT_CHANGES.md`** do zbierania zmian przed commit'em
- **Wykorzystuj `START_HERE.md`** dla szybkiego setupu nowych sesji

---

## Zarządzanie zależnościami

### 1. Aktualizacje i bezpieczeństwo  
- Regularnie sprawdzaj aktualizacje zależności  
- Unikaj używania przestarzałych bibliotek z problemami bezpieczeństwa  
- Dokumentuj krytyczne zależności w README

### 2. Minimalizm  
- Unikaj dodawania niepotrzebnych zależności  
- Preferuj lekkie biblioteki nad ciężkie frameworki, gdy to możliwe  
- Oceniaj wpływ każdej nowej zależności na rozmiar i wydajność aplikacji

---

## Workflow Development

### 1. Etapowość pracy
- Dziel projekt na logiczne etapy zgodnie z `plan_wdrozenia.md`
- Każdy etap kończy się commitem z tagiem
- Aktualizuj `SESSION_STATE.md` po każdym etapie

### 2. Ciągłość sesji  
- Użyj `START_HERE.md` na początku każdej sesji
- Czytaj `SESSION_STATE.md` aby zrozumieć kontekst
- Kontynuuj od "NASTĘPNE KONKRETNE KROKI"

### 3. Zarządzanie zmianami
- Dokumentuj zmiany w `CURRENT_CHANGES.md`
- Przygotowuj opisy commit'ów na podstawie tych zmian
- Czyść `CURRENT_CHANGES.md` po każdym commit'cie

---

## Specjalne uwagi dla [NAZWA_PROJEKTU]

### Technologie projektu:
- **Główne technologie**: [DO_UZUPEŁNIENIA]
- **Baza danych**: [DO_UZUPEŁNIENIA]  
- **Frontend**: [DO_UZUPEŁNIENIA]
- **Deployment**: [DO_UZUPEŁNIENIA]

### Specjalne wymagania:
- [WYMAGANIE_1]: [opis]
- [WYMAGANIE_2]: [opis]
- [WYMAGANIE_3]: [opis]

### Najważniejsze pliki projektu:
- `SESSION_STATE.md` - **ZAWSZE CZYTAJ PIERWSZY**
- `CURRENT_CHANGES.md` - aktualne zmiany
- `PROBLEM/plan_wdrozenia.md` - główny plan
- `[INNE_KLUCZOWE_PLIKI]` - [opis]

---

**💡 Pamiętaj: Ten workflow zapewnia ciągłość pracy między sesjami i wysoką jakość kodu!**
