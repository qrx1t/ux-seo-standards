# 🎯 Raport Audytu UX, Dostępności i SEO: Sklep "Kitsune Manga & Figurki"

> **Metodologia:** Audyt ekspercki oparty o dedykowaną **Personę użytkownika**, przejście przez **pełną ścieżkę użytkownika (User Journey)** oraz weryfikację według **zbiorczej checklisty 90 punktów kontrolnych** (8 obszarów UX + SEO) opracowanej w Bazie Wiedzy.

---

## 1. Persona Użytkownika

```
┌────────────────────────────────────────────────────────────────────────┐
│  👤 TOMASZ KAMIŃSKI (23 lata) – Student i Kolekcjoner Otaku            │
│  📍 Warszawa | 📱 iPhone 14 (Mobile Safari) & 💻 Laptop (Windows 11)   │
├────────────────────────────────────────────────────────────────────────┤
│  • Biegłość cyfrowa: Bardzo wysoka (Digital Native, social media, zakupy online)
│  • Ograniczenia i kontekst: 
│    - Przegląda sklep głównie wieczorami na smartfonie (obsługa jedną ręką / kciukiem).
│    - Lekki astygmatyzm – wysoka wrażliwość na zbyt małe czcionki i słaby kontrast.
│    - Często nawiguje po stronach na laptopie przy użyciu klawiatury (skróty, Tab).
│  • Motywacje i Cele:
│    1. Chce kupić najnowszy tom mangi "Chainsaw Man" (tom 12) oraz figurkę "Power 1/7".
│    2. Zależy mu na 100% autentyczności (obawia się chińskich podróbek tzw. bootlegów).
│    3. Zwraca uwagę na stan pudełek (Mint Box Condition – pancerne pakowanie).
│    4. Chce skorzystać z darmowej dostawy do Paczkomatu (próg 250 zł) i zapłacić BLIKiem.
│  • Frustracje i Obawy:
│    - Ukryte koszty dostawy doliczane na ostatnim kroku.
│    - Brak jasnej informacji o dacie premiery przedsprzedaży (pre-order).
│    - Skomplikowane formularze wymagające obowiązkowego zakładania konta.
│    - Niewidoczny fokus klawiatury i zablokowane okna modalne.
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Zaplanowana Ścieżka Użytkownika (User Journey Map)

Ścieżka Tomasza została zaplanowana w taki sposób, aby przetestować **100% dostępnych ekranów, modułów i stanów aplikacji**:

```mermaid
flowchart LR
    E1["Krok 1:<br/>Strona Główna<br/>& Hero"] --> E2["Krok 2:<br/>Wyszukiwarka<br/>& Podpowiedzi"]
    E2 --> E3["Krok 3:<br/>Katalog & Filtry<br/>Fasetowe"]
    E3 --> E4["Krok 4:<br/>Karta Produktu<br/>& Modal"]
    E4 --> E5["Krok 5:<br/>Koszyk Boczny<br/>& Próg Dostawy"]
    E5 --> E6["Krok 6:<br/>Tunel Kasy<br/>(Checkout)"]
    E6 --> E7["Krok 7:<br/>FAQ & Sekcja<br/>Anty-Bootleg"]
```

---

## 3. Szczegółowy Audyt Krok po Kroku (Weryfikacja Checklisty)

### 📍 KROK 1: Strona Główna & Hero Banner (First Impression & Trust)
* **Zadanie Persony:** Tomasz wchodzi do serwisu, ocenia profesjonalizm, szuka informacji o autentyczności i sprawdza premierę tygodnia.
* **Badane ekrany / komponenty:** Pasek ogłoszeń (Announcement Bar), Nagłówek (Header), Hero Banner z figurką Power 1/7, kafelki zaufania (*100% Oryginały*, *Pancerne Paczki*).
* **Weryfikacja z checklisty:**
  * ✔️ **[1.1] Logo:** Logo Kitsune w lewym górnym rogu jest wyraziste i natychmiast zauważalne.
  * ✔️ **[2.1] Nagłówek H1:** Na stronie występuje dokładnie jeden `<h1>` (*"Twoje Centrum Mangi, Light Novel i Kolekcjonerskich Figurek Anime"*).
  * ✔️ **[8.1/8.9] Zaufanie:** Doskonała ekspozycja sygnałów E-E-A-T (oficjalna licencja Good Smile Company, informacja o hologramach).
  * ❌ **[1.1 Naruszenie] Odnośnik logo:** Zastosowano `href="#"` wraz z `onclick="window.scrollTo(...)"` zamiast semantycznego linku `href="/"`. Na ewentualnych podstronach uniemożliwi to powrót na domenę główną.
  * ❌ **[6.5 Naruszenie] Skip link:** Brak linku ominięcia nawigacji (*Skip to content*) dla użytkowników klawiatury.

---

### 📍 KROK 2: Wyszukiwarka Wewnętrzna (Search & Discovery)
* **Zadanie Persony:** Tomasz chce szybko sprawdzić dostępność mangi, wpisując hasło w polu wyszukiwarki.
* **Badane ekrany / komponenty:** Pole `#search-input`, ikona lupy, przycisk czyszczenia `#clear-search`.
* **Weryfikacja z checklisty:**
  * ✔️ **[5.1] Ekspozycja pola:** Pole wyszukiwania jest stale widoczne w nagłówku desktopowym i mieści ponad 50 znaków.
  * ✔️ **[5.1] Dynamiczny filtr:** Wyszukiwanie natychmiast filtruje siatkę produktów w czasie rzeczywistym.
  * ❌ **[5.2 Naruszenie] Brak podglądu Autocomplete (Typeahead):** Wpisanie frazy filtruje od razu siatkę poniżej, ale nie wyświetla pływającego okna sugestii (dropdownu) z miniaturami 3-4 produktów i sugerowanymi kategoriami.
  * ❌ **[5.3 Naruszenie] Brak tolerancji literówek (Fuzzy Search):** Wpisanie hasła z literówką (np. *"chainsav"* zamiast *"chainsaw"*) natychmiast czyści całą listę i wyświetla stan pusty.

---

### 📍 KROK 3: Katalog Produktów i Filtry Fasetowe (Faceted Navigation)
* **Zadanie Persony:** Tomasz przechodzi do katalogu, zaznacza kategorię "Mangi", filtruje po wydawcy "Waneko" i sprawdza status magazynowy.
* **Badane ekrany / komponenty:** Panel boczny `.faceted-sidebar`, kontrolki kategorii, marki, dostępności, suwak ceny `#price-slider`, sorter `#sort-select`, stan pusty `#empty-state`.
* **Weryfikacja z checklisty:**
  * ✔️ **[5.5] Liczniki produktów:** Filtry pokazują dokładną liczbę sztuk obok każdej opcji (np. *Mangi (2)*).
  * ✔️ **[5.6] Żetony aktywnych filtrów:** Nad siatką dynamicznie generowane są pigułki aktywnych filtrów z możliwością ich szybkiego usunięcia (1-click delete).
  * ✔️ **[5.4] Stan pusty (0 results):** Gdy filtry wyzerują wyniki, serwis nie pokazuje pustego tła, lecz przyjazny komunikat i przycisk *"Wyczyść wszystkie filtry"*.
  * ❌ **[2.2 Naruszenie] Hierarchia nagłówków w sidebarze:** Tytuł *"Filtry Produktów"* to znacznik `<h3>`, a grupy filtrów to `<h4>`, podczas gdy sekcja nie posiada nadrzędnego `<h2>`. Stanowi to błąd hierarchii semantycznej (H1 ➔ H3).
  * ❌ **[5.5 Naruszenie] Brak multi-select w kategoriach:** Wybór kategorii zrealizowano za pomocą kontrolek `<input type="radio">`, co uniemożliwia jednoczesne przeglądanie np. Mang ORAZ Light Novel.

---

### 📍 KROK 4: Karta Produktu i Modal Szczegółów (PDP)
* **Zadanie Persony:** Tomasz klika w mangę *"Chainsaw Man – Tom 12"*, chce zapoznać się ze specyfikacją techniczną, wybrać wariant (edycja standardowa vs z obwolutą alternatywną) i dodać produkt do koszyka.
* **Badane ekrany / komponenty:** Karta produktu w siatce, okno modalne `#product-modal`, selektor wariantów `.variant-card`, specyfikacja techniczna, podgląd danych ustrukturyzowanych Schema.org JSON-LD.
* **Weryfikacja z checklisty:**
  * ✔️ **[7.1/7.7] Wybór wariantów:** Doskonały, interaktywny wybór wariantów z dynamiczną aktualizacją ceny i opisu dodatków.
  * ✔️ **[9.8] Mikrodane Schema.org:** Wdrożone pełne dane ustrukturyzowane typu `Product` i `Offer` (cena, waluta PLN, stan magazynowy, ISBN).
  * ❌ **[6.8 Naruszenie] Brak Focus Trap w modalu:** Po otwarciu okna modalnego fokus klawiatury nie zostaje zablokowany wewnątrz. Naciskanie klawisza `Tab` powoduje przeskakiwanie po elementach strony w tle pod przyciemnioną nakładką.
  * ❌ **[6.1/6.8 Naruszenie] Klawisz ESC:** Naciśnięcie klawisza `Escape` nie zamykało modala w początkowej wersji kodu.

---

### 📍 KROK 5: Koszyk Boczny (Slide-in Cart Drawer)
* **Zadanie Persony:** Tomasz klika *"Dodaj do koszyka"*. Chce sprawdzić, ile brakuje mu do darmowej dostawy (próg 250 zł) i zobaczyć podsumowanie.
* **Badane ekrany / komponenty:** Wysuwany panel `#cart-drawer`, pasek postępu `#shipping-progress`, lista pozycji, selektor ilości `+` / `-`, przycisk usuwania.
* **Weryfikacja z checklisty:**
  * ✔️ **[5.7] Natychmiastowy feedback:** Koszyk wysuwa się automatycznie po dodaniu produktu, pokazując miniaturę, nazwę i wybrany wariant.
  * ✔️ **[5.10] Pasek darmowej dostawy:** Dynamiczny pasek postępu precyzyjnie kalkuluje brakującą kwotę (np. *"Brakuje Ci 225,01 zł do darmowej dostawy!"*).
  * ✔️ **[5.8] Trwałość koszyka:** Dane koszyka zapisują się w pamięci podręcznej i nie giną po odświeżeniu strony.
  * ❌ **[3.1 Naruszenie] Kontrast przycisku usuwania:** Ikona kosza / usuwania pozycji ma zbyt niski kontrast w niektórych stanach podświetlenia.

---

### 📍 KROK 6: Tunel Zakupowy i Finalizacja (Checkout Flow)
* **Zadanie Persony:** Tomasz klika duży zielony przycisk *"Przejdź do kasy &rarr;"*, aby wybrać Paczkomat InPost, wpisać adres i zapłacić BLIKiem.
* **Badane ekrany / komponenty:** Przycisk `#checkout-btn`.
* **Weryfikacja z checklisty:**
  * 🚨 **[4.1-4.10 BŁĄD KRYTYCZNY / BLOCKER]:** 
    * Kliknięcie przycisku powoduje jedynie wywołanie krótkiego powiadomienia Toast: *"🎉 Zamówienie testowe złożone! Dziękujemy za zakupy w Kitsune!"*.
    * **W sklepie całkowicie brakuje formularza zamówienia (Checkout):** nie ma pól adresu dostawy, wyboru Paczkomatu/kuriera, wyboru metody płatności (BLIK/P24), ani walidacji danych w locie!
    * To najpoważniejszy błąd w całym audycie z perspektywy biznesowej i konwersyjnej.

---

### 📍 KROK 7: Sekcje Zaufania, FAQ i Stopka (E-E-A-T & Footer)
* **Zadanie Persony:** Tomasz zjeżdża na dół strony, by przeczytać o rozpoznawaniu podróbek (sekcja Anty-Bootleg), sprawdzić zasady zwrotów i dane rejestrowe firmy.
* **Badane ekrany / komponenty:** Sekcja `#anty-bootleg`, akordeon FAQ, stopka `.site-footer`, plakietki płatności `.payment-badges`.
* **Weryfikacja z checklisty:**
  * ✔️ **[8.8] Transparentność firmy:** Stopka zawiera pełne dane podmiotu (NIP, REGON, informacja o oficjalnym partnerstwie).
  * ✔️ **[6.10] Semantyka akordeonu FAQ:** Zastosowano natywne tagi HTML5 `<details>` i `<summary>`, co gwarantuje pełną dostępność z klawiatury bez zbędnego kodu JS.
  * ❌ **[3.1 Naruszenie] Kontrast w stopce:** Szary tekst pomocniczy w stopce (`.company-legal small`) posiada kontrast ok. 3.2:1 na ciemnym tle, co nie spełnia normy WCAG 1.4.3 AA (wymagane min. 4.5:1).

---

## 4. Rejestr Błędów UX / Dostępności z Wagami (Severity Matrix)

| ID | Ekran / Komponent | Opis błędu | Kategoria | Waga błędu | Rekomendowany Fix |
|:---:|---|---|:---:|:---:|---|
| **BUG-01** | **Koszyk ➔ Kasa** | **Brak tunelu checkoutu:** Przycisk "Przejdź do kasy" wyświetla toast zamiast formularza dostawy i płatności. | Formularze / Konwersja | 🔴 **KRYTYCZNY (Blocker)** | Wdrożyć modal lub podstronę checkoutu z 2-etapowym formularzem (Dane + Dostawa/Płatność) i walidacją inline wg Baymard. |
| **BUG-02** | **Katalog (Sidebar)** | **Zaburzona hierarchia nagłówków:** Przeskok z H1 (hero) do H3 w sidebarze bez nadrzędnego H2. | Struktura / SEO | 🟠 **POWAŻNY (Major)** | Zmienić `<h3>Filtry Produktów</h3>` na `<h2>` lub dodać sekcję nadrzędną z nagłówkiem H2. |
| **BUG-03** | **Karta Produktu (Modal)** | **Brak Focus Trap w modalu:** Klawisz Tab wyprowadza fokus klawiatury na elementy ukryte pod modalem. | Dostępność (WCAG 2.2) | 🟠 **POWAŻNY (Major)** | Dodać nasłuch zdarzenia `keydown` blokujący klawisz Tab wewnątrz modala i zamykający okno klawiszem `Escape`. |
| **BUG-04** | **Katalog (Filtry)** | **Radio zamiast checkboxów w kategoriach:** Brak możliwości multi-selectu kategorii (np. Mangi + LN). | Funkcjonalność / UX | 🟠 **POWAŻNY (Major)** | Zamienić `<input type="radio">` na `<input type="checkbox">` z dynamiczną tablicą filtrów w stanie aplikacji. |
| **BUG-05** | **Wyszukiwarka** | **Brak tolerancji na literówki (Fuzzy Search):** Błąd w jednej literze skutkuje pustą stroną 0 wyników. | Funkcjonalność | 🟡 **ŚREDNI (Medium)** | Wdrożyć prosty algorytm Levenshteina lub normalizację stringów w funkcji `matchesSearchQuery()`. |
| **BUG-06** | **Nawigacja główna** | **Logo jako pusty hash:** `href="#"` z funkcją JS scrollTo zamiast standardowego linku `href="/"`. | Nawigacja | 🟡 **ŚREDNI (Medium)** | Zmienić na `<a href="/" class="brand-logo">` z zachowaniem płynnego scrollowania tylko na stronie głównej. |
| **BUG-07** | **Dostępność globalna** | **Brak Skip Linka:** Użytkownik klawiatury musi wcisnąć Tab kilkanaście razy przed wejściem w treść. | Dostępność (WCAG 2.4.1) | 🟡 **ŚREDNI (Medium)** | Dodać na samym początku `<body>` ukryty link `<a href="#katalog" class="skip-link">Przejdź do katalogu</a>`. |
| **BUG-08** | **Stopka & Pasek góry** | **Niedostateczny kontrast drobnych tekstów:** Teksty informacyjne w stopce mają kontrast poniżej 4.5:1. | Czytelność (WCAG 1.4.3) | 🟢 **DROBNY (Minor)** | Zwiększyć jasność czcionki tekstów pomocniczych w CSS (`color: #a1a1aa` na `#d4d4d8`). |

---

## 5. Propozycje Konkretnych Poprawek Kodowych (Ready-to-use Fixes)

### Fix 1: Implementacja Pełnego Modalu Checkoutu (dla BUG-01)
```html
<!-- Nowy komponent tunelu zamówienia z walidacją inline -->
<div class="checkout-modal" id="checkout-modal" role="dialog" aria-modal="true" aria-labelledby="checkout-title">
  <div class="checkout-content">
    <h2 id="checkout-title">Finalizacja zamówienia (Zakup bez rejestracji)</h2>
    <form id="checkout-form" novalidate>
      <div class="form-group">
        <label for="cust-name">Imię i nazwisko *</label>
        <input type="text" id="cust-name" name="name" autocomplete="name" required>
        <span class="error-msg" id="name-error">Wpisz imię i nazwisko</span>
      </div>
      <div class="form-group">
        <label for="cust-email">Adres e-mail (do powiadomień i faktury) *</label>
        <input type="email" id="cust-email" name="email" autocomplete="email" required>
        <span class="error-msg" id="email-error">Podaj poprawny adres e-mail (np. jan@domena.pl)</span>
      </div>
      <div class="form-group">
        <label for="cust-phone">Numer telefonu (dla kuriera / powiadomień SMS) *</label>
        <input type="tel" id="cust-phone" name="phone" autocomplete="tel" inputmode="numeric" required>
        <span class="error-msg" id="phone-error">Wpisz 9-cyfrowy numer telefonu</span>
      </div>
      <div class="shipping-methods">
        <h3>Wybierz metodę dostawy</h3>
        <label class="radio-card"><input type="radio" name="shipping" value="paczkomat" checked> Paczkomaty InPost (13,99 zł / Gratis od 250 zł)</label>
        <label class="radio-card"><input type="radio" name="shipping" value="courier"> Kurier DPD Pancerne Pakowanie (16,99 zł)</label>
      </div>
      <div class="payment-methods">
        <h3>Wybierz szybką płatność</h3>
        <label class="radio-card"><input type="radio" name="payment" value="blik" checked> ⚡ BLIK (płatność kodem 6-cyfrowym)</label>
        <label class="radio-card"><input type="radio" name="payment" value="p24"> Przelewy24 / Szybki Przelew</label>
      </div>
      <button type="submit" class="btn btn-primary btn-block">Kupuję i płacę z obowiązkiem zapłaty</button>
    </form>
  </div>
</div>
```

### Fix 2: Focus Trap i obsługa klawisza ESC w oknach modalnych (dla BUG-03)
```javascript
// Bezpieczne zarządzanie fokusem w modalu (WCAG 2.2)
function trapFocus(modalElement) {
  const focusableElements = modalElement.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const firstElement = focusableElements[0];
  const lastElement = focusableElements[focusableElements.length - 1];

  firstElement.focus();

  modalElement.addEventListener('keydown', function(e) {
    if (e.key === 'Escape') {
      closeProductModal();
    }
    if (e.key === 'Tab') {
      if (e.shiftKey) { // Shift + Tab
        if (document.activeElement === firstElement) {
          lastElement.focus();
          e.preventDefault();
        }
      } else { // Tab
        if (document.activeElement === lastElement) {
          firstElement.focus();
          e.preventDefault();
        }
      }
    }
  });
}
```

### Fix 3: Dodanie Skip Linka na początku witryny (dla BUG-07)
```html
<!-- Na samym początku <body> -->
<a href="#katalog" class="skip-to-content">Przejdź do przeglądania katalogu produktów</a>

<style>
.skip-to-content {
  position: absolute;
  top: -100px;
  left: 16px;
  background: var(--color-primary, #ff5722);
  color: #fff;
  padding: 12px 20px;
  font-weight: 700;
  z-index: 9999;
  border-radius: 0 0 8px 8px;
  transition: top 0.2s ease;
}
.skip-to-content:focus {
  top: 0;
  outline: 3px solid #fff;
}
</style>
```

---

## 6. Podsumowanie Oceny Dojrzałości UX Witryny

| Aspekt Audytu | Ocena punktowa (0–10) | Status | Komentarz audytora |
|---|:---:|:---:|---|
| **1. Nawigacja** | **8 / 10** | Bardzo dobry | Przejrzysty układ, świetny sticky header i mobilna belka dolna. Drobne poprawki linku logo. |
| **2. Struktura i układ** | **7 / 10** | Dobry | Bardzo dobry układ F-pattern i grid, jednak konieczne wyrównanie hierarchii H1-H3 w panelu filtrów. |
| **3. Treść i czytelność** | **8 / 10** | Bardzo dobry | Czytelna typografia (16px+), naturalne wyrównanie do lewej, bogate opisy SEO. Lekki tuning kontrastu w stopce. |
| **4. Formularze** | **2 / 10** | ⚠️ Wymaga wdrożenia | **Najsłabszy punkt serwisu.** Brak rzeczywistego formularza kasy z walidacją inline (wymaga wdrożenia Fix 1). |
| **5. Funkcjonalność i e-commerce** | **8 / 10** | Bardzo dobry | Świetny drawer koszyka, dynamiczny pasek darmowej dostawy i obsługa wariantów produktów. |
| **6. Dostępność (WCAG 2.2)** | **6 / 10** | Umiarkowany | Dobre podstawy semantyczne, ale brak focus trapu w modalu i brak skip linka obniżają zgodność z EAA. |
| **7. Estetyka i Spójność Marki** | **9 / 10** | Znakomity | Bardzo wysoka estetyka popkultury Otaku, spójny design tokens, świetne karty produktowe. |
| **8. Bezpieczeństwo i Zaufanie** | **9 / 10** | Znakomity | Wybitna ekspozycja poradnika Anty-Bootleg, hologramów, NIP/REGON i certyfikatów zaufania. |
| **9. SEO & Core Web Vitals** | **9 / 10** | Znakomity | Wzorcowe Schema.org JSON-LD (Organization, Product, FAQPage, Breadcrumbs), preloading hero i semantic tags. |
| **WYNIK CAŁKOWITY** | **66 / 90 (73.3%)** | **Dojrzały z 1 kluczową luką** | Serwis prezentuje się znakomicie; po wdrożeniu pełnego modułu kasy osiągnie ponad 90%. |
