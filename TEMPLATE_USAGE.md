# 📋 INSTRUKCJA UŻYCIA TEMPLATE'U

## 🎯 Jak używać tego szablonu

### 1. Personalizacja plików

#### 1.1 Globalne zamiany w całym projekcie:
- `[NAZWA_PROJEKTU]` → Rzeczywista nazwa projektu
- `[AKTUALNA_DATA]` → Dzisiejsza data
- `[AUTOR]` → Twoje imię/nick
- `[EMAIL]` → Twój email

#### 1.2 Pliki do edytowania (w kolejności):

**START_HERE.md:**
- `[NAZWA_PROJEKTU]` → nazwa projektu
- `[AKTUALNY_ETAP]` → np. "1.1 - Analiza wymagań"
- `[NASTĘPNE_ZADANIA]` → np. "Przeczytanie dokumentacji"
- `[HASH]` → usunąć lub zmienić na "init"
- `[OPIS_COMMIT]` → np. "initial project setup"

**SESSION_STATE.md:**
- `[NAZWA_PROJEKTU]` → nazwa projektu
- `[DATA]` → dzisiejsza data
- `[NAZWA_ETAPU]` → np. "ETAP 1.1 - Analiza wymagań"
- `[LISTA_UKOŃCZONYCH_ETAPÓW]` → na początku "Podstawowy setup"
- `[AKTUALNY_ETAP]` → pierwszy etap z planu
- `[NASTĘPNY_ETAP]` → drugi etap z planu
- `[AKTUALNE_ZADANIE]` → pierwsze zadanie do wykonania
- `[TECHNOLOGIE]` → stack technologiczny
- `[ŚRODOWISKO]` → np. "Docker / Local / Hosting"

**PROBLEM/plan_wdrozenia.md:**
- Wypełnij zgodnie z specyfiką projektu
- Dostosuj etapy do realnych wymagań
- Zmień timeline'y na realistyczne
- Dodaj konkretne zadania zamiast placeholderów

**PROBLEM/instrukcja_llm.md:**
- `[NAZWA_PROJEKTU]` → nazwa projektu
- Sekcja "Specjalne uwagi" → dostosuj do technologii projektu

### 2. Inicjalizacja Git
```bash
git init
git add .
git commit -m "feat: initial project setup with template structure"
```

### 3. Pierwszy commit i tag
```bash
git tag -a v0.1.0 -m "Initial project setup"
```

## 🔧 Workflow pracy z template'em

### Rozpoczęcie nowego projektu:
1. **Zmień nazwę** katalogu na nazwę projektu (opcjonalnie)
2. **Znajdź i zamień** wszystkie placeholder'y
3. **Wypełnij** `PROBLEM/plan_wdrozenia.md` zgodnie z wymaganiami
4. **Stwórz** plik `PROBLEM/problem.txt` z opisem wymagań
5. **Zainicjalizuj** Git i stwórz pierwszy commit
6. **Rozpocznij** pracę używając `START_HERE.md`

### Podczas pracy:
1. **Zawsze** rozpoczynaj sesję od `START_HERE.md`
2. **Aktualizuj** `SESSION_STATE.md` po każdym etapie
3. **Używaj** `CURRENT_CHANGES.md` do zbierania zmian
4. **Commituj** regularnie z opisem z `CURRENT_CHANGES.md`
5. **Czyść** `CURRENT_CHANGES.md` po każdym commit'cie

## 📝 Przykład personalizacji

### Dla projektu "E-commerce Platform":
```
[NAZWA_PROJEKTU] → E-commerce Platform
[TECHNOLOGIE] → Node.js + React + MongoDB
[ŚRODOWISKO] → Docker + AWS
[AKTUALNY_ETAP] → 1.1 - Analiza wymagań sklepu
```

### Pierwsza sesja pracy:
1. Przeczytaj `START_HERE.md`
2. Sprawdź `SESSION_STATE.md`
3. Rozpocznij od "NASTĘPNE KONKRETNE KROKI"

## 🎯 Korzyści tego workflow:

### ✅ Ciągłość między sesjami
- Zawsze wiesz gdzie skończyłeś
- Szybki setup nowych sesji
- Kontekst pracy zawsze dostępny

### ✅ Wysoka jakość kodu
- Spójne konwencje
- Dokumentacja zmian
- Regularne commit'y

### ✅ Efektywna współpraca z AI
- AI zawsze ma aktualny kontekst
- Jasne instrukcje w `instrukcja_llm.md`
- Strukturalny workflow

## 🔄 Rozwijanie template'u

Jeśli znajdziesz usprawnienia, możesz:
1. Zaktualizować oryginalny template
2. Dodać nowe pliki pomocnicze
3. Ulepszyć workflow w `instrukcja_llm.md`

---

**💡 Pamiętaj: Ten template to żywy dokument - dostosowuj go do swoich potrzeb!**
