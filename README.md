# Testy UI Playwright + TypeScript — wyszukiwanie podmiotu gospodarczego po numerze REGON/NIP/KRS

## Krótki opis projektu

Projekt prezentuje automatyczne testy UI wykonane w frameworku Playwright z użyciem TypeScript.  
Testy weryfikują wyszukiwanie podmiotów gospodarczych w publicznej wyszukiwarce REGON.  

Zakres projektu obejmuje:
- przypadki pozytywne i negatywne,
- testowanie formularzy wyszukiwania,
- walidację komunikatów UI,
- Page Object Model (POM),
- dane testowe oddzielone od logiki testów,
- nowoczesny stack QA Automation: Playwright + TypeScript.

---

# Testy UI podmiotów gospodarczych w Playwright i TypeScript

Automatyczne testy UI dla polskiej wyszukiwarki podmiotów gospodarczych REGON zbudowane z użyciem:

- Playwright
- TypeScript
- Page Object Model (POM)

Projekt początkowo koncentrował się na walidacji wyszukiwania podmiotów gospodarczych za pomocą numerów REGON poprzez interfejs webowy.
Z czasen dodano przypadki testowe dla wyszukiwania po NIP oraz dla wyszukiwania po KRS.

---

## Testowana aplikacja

Publiczna wyszukiwarka REGON:

[Wyszukiwarka REGON](https://wyszukiwarkaregon.stat.gov.pl/appBIR/index.aspx)

---

# Najważniejsze fakty

- Testy UI end-to-end w Playwright
- Architektura testów oparta na TypeScript
- Negatywne scenariusze testowe
- Implementacja wzorca Page Object Model
- Reużywalne przepływy (flows) i asercje
- Testy sterowane danymi (Data-driven tests)
- Raportowanie HTML
- Gotowość do integracji z CI w GitHub Actions

---

# Przegląd architektury

Projekt wykorzystuje architekturę warstwową:

### Warstwa | Odpowiedzialność
- **Tests** - Definiowanie scenariuszy biznesowych
- **Flows** - Wykonywanie reużywalnych akcji biznesowych
- **Assertions** - Walidacja oczekiwanego zachowania
- **Pages** - Logika interakcji z interfejsem UI
- **Data** - Zbiory danych testowych
- **Fixtures** - Wstrzykiwanie zależności (Dependency injection)

# Przykładowy scenariusz

### Przepływ negatywnego wyszukiwania REGON:

1. Otwórz stronę internetową REGON
2. Wprowadź nieprawidłowy numer REGON
3. Kliknij przycisk wyszukiwania
4. Zweryfikuj komunikat błędu w UI:
   np. "REGON ma 9 lub 14 znaków", "Nie znaleziono podmiotu"

## Technologie
| Technologia | Przeznaczenie |
| :--- | :--- |
| Playwright | Automatyzacja UI |
| TypeScript | Silne typowanie |
| Node.js | Środowisko uruchomieniowe |
| HTML Reporter | Raportowanie testów |
| GitHub Actions | CI/CD |

## Instalacja
Sklonuj repozytorium:
```bash
git clone https://github.com/piotrapl/playwright-typescript-entities-ui-tests.git
```
Zainstaluj zależności:
```bash
npm install
```
Zainstaluj przeglądarki Playwright:
```bash
npx playwright install
```

## Jak uruchomić testy
- Uruchom wszystkie testy:
```bash
npx playwright test
```
- Uruchom testy negatywne:
```bash
npx playwright test tests/negative
```
- Uruchom konkretny plik, np.:
```bash
npx playwright test tests/negative/regon.negative.spec.ts
```

## Raport HTML

Wygeneruj i otwórz raport HTML z Playwright:

```bash
npx playwright show-report
```

## Przykładowy kod testu
```typescript
test(`REGON negative search`, async ({ negativeFlow }) => {
  const result = await negativeFlow.searchInvalid(
    'regon',
    '123456789'
  );

  await result.assert();
});
```

## Wykorzystane kluczowe koncepcje Playwright

### Page Object Model (POM)
Lokatory i akcje UI są oddzielone od logiki testów.

### Fixtures jako Dependency Injection
Reużywalne obiekty są wstrzykiwane bezpośrednio do testów.

### Synchronizacja Async/Await
Nowoczesna obsługa operacji asynchronicznych w Playwright.

### Testy sterowane danymi (Data-Driven Testing)
Wiele zestawów danych wykonywanych w pętlach.

### Locator API
Niezawodna i czytelna obsługa elementów interfejsu UI.

### CI/CD
Projekt jest przygotowany pod pipeline'y GitHub Actions.

### To repozytorium demonstruje:

- skalowalną architekturę Playwright,
- nowoczesne praktyki TypeScript,
- łatwe w utrzymaniu automatyczne testy UI,
- separację odpowiedzialności (separation of concerns) w automatyzacji testów.
