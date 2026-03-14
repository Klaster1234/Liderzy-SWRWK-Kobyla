# Prompt do Lovable — Stowarzyszenie Wspierania Rozwoju Wsi Kobyla

Poniższy prompt skopiuj i wklej do Lovable jako instrukcję wygenerowania strony. Załącz również pliki `hero-kobyla.jpg`, `logo-swrwk.png` i `logotypy-ue.jpg` z tego folderu.

---

## PROMPT START

Stwórz nowoczesną, responsywną, jednostronicową (single-page) stronę internetową dla **Stowarzyszenia Wspierania Rozwoju Wsi Kobyla** z gminy Kornowac (woj. śląskie). Strona ma być platformą informacyjną o działaniach stowarzyszenia i organizacji pozarządowych z terenu gminy, a także zawierać interaktywną mapę do zgłaszania zagrożeń przez mieszkańców.

Projekt jest dofinansowany z Funduszy Europejskich — **obowiązkowe** jest umieszczenie logotypów UE i hashtagów w stopce.

Użyj React + TypeScript + Tailwind CSS + shadcn/ui + Lucide React icons.

---

### KIERUNEK ESTETYCZNY: "VILLAGE HARMONY"

Styl: ciepły, naturalny, wspólnotowy. Strona ma oddawać ducha wiejskiej społeczności — bliskość natury, zieleń łąk i brzozowych gajów, drewno, tradycja połączona z nowoczesnością. Nie korporacyjna, ale profesjonalna i przystępna. Każda sekcja powinna budzić poczucie przynależności, zaufania i chęci zaangażowania się w życie gminy.

**KOLORYSTYKA (CSS variables):**
```
--forest-green: #2D5016       /* główny akcent — nagłówki, ikony, hover */
--meadow-green: #4A7C29       /* jaśniejsza zieleń — przyciski, linki */
--lime-accent: #7CB342        /* jasny akcent zielony — CTA, hover glow */
--bark-brown: #5D4037         /* ciemny brąz — tła ciemnych sekcji, footer */
--wood-brown: #795548         /* jaśniejszy brąz — karty na ciemnym tle */
--warm-cream: #FFF8E7         /* tło sekcji jasnych — ciepły kremowy */
--sand: #F5F0E8               /* alternatywne jasne tło */
--golden-wheat: #F9A825       /* akcent złoty — CTA przyciski, wyróżnienia */
--sunset-orange: #E65100      /* secondary akcent — alerty, ważne info */
--sky-blue: #1976D2           /* mapa, linki zewnętrzne */
--text-dark: #1B1B1B          /* tekst na jasnym tle */
--text-light: #FAF7F2         /* tekst na ciemnym tle */
```

**TYPOGRAFIA (Google Fonts):**
- **Nagłówki:** `Playfair Display` (700, 800) — elegancki, z charakterem, ale czytelny, nawiązuje do tradycji
- **Podtytuły / akcenty:** `Lora` (500, 600) — ciepły serif, świetnie łączy się z Playfair
- **Body text:** `Source Sans 3` (400, 600) — czytelny, profesjonalny, nowoczesny
- Hero H1: 48-64px (mobile: 32-40px), sekcja H2: 32-44px, body: 17px, line-height: 1.7

**EFEKTY I TEKSTURY:**
- Subtelna tekstura lnu/papieru overlay (opacity: 0.02) na jasnych sekcjach — naturalny, rękodzielniczy feel
- Delikatne cienie liści/natury jako dekoracyjne SVG elementy (opacity: 0.05) w rogach sekcji
- Kafelki z subtelnymi cieniami i border-radius 16px — zaokrąglone, miękkie, przyjazne
- Sekcje naprzemiennie: jasna (warm-cream) → ciemna (bark-brown) → jasna (sand) → ciemna
- Dekoracyjne separatory między sekcjami: fala SVG lub organiczna linia zamiast prostej kreski

**ANIMACJE (Intersection Observer, CSS transitions):**
- Staggered fade-in-up na kartach (każda z opóźnieniem 100ms)
- Subtelne parallax na elementach dekoracyjnych
- Przyciski CTA: hover → box-shadow glow (lime-accent z blur 15px), scale(1.02)
- Header: zmiana tła z transparent na forest-green po scrollu 100px (transition 300ms)
- Sekcje: fade-in z translate Y 30px → 0 (duration 600ms, ease-out)

---

### NAWIGACJA (Sticky Header)

- Transparent na starcie, zmienia się na `forest-green` (solid) po scrollu 100px
- Po lewej: logo stowarzyszenia `logo-swrwk.png` (załączone, 40px wysokości) + tekst **"SWRWK"** (Playfair Display, biały)
- Po prawej: menu nawigacyjne (linki: Start, O nas, Działania, Mapa zagrożeń, Organizacje, Galeria, Kontakt)
  - Linki: `text-light`, hover → `golden-wheat`, transition 200ms
  - Po kliknięciu: smooth scroll do odpowiedniej sekcji
- Skrajnie po prawej: przycisk CTA **"Zgłoś zagrożenie"** — tło golden-wheat, tekst bark-brown, font-weight 700, border-radius 8px, hover → glow
- Mobile: hamburger menu (ikona Menu z Lucide), drawer z ciemnym tłem (bark-brown), linki w kolumnie

---

### SEKCJA 1: HERO (pełny viewport, min-height: 100vh)

**Tło:**
- Zdjęcie `hero-kobyla.jpg` (załączone — scena "Brzozowy Gaj") — object-fit: cover, pełna szerokość i wysokość
- Overlay: gradient wielowarstwowy:
  - Warstwa 1: linear-gradient od `rgba(45,80,22,0.6)` do `rgba(45,80,22,0.3)` (góra do dołu)
  - Warstwa 2: radial-gradient od `rgba(124,179,66,0.1)` w lewym dolnym rogu (łuna natury)
- Subtelny parallax scroll na zdjęciu

**Treść (wycentrowana, max-width: 800px):**
- Logo stowarzyszenia `logo-swrwk.png` na górze (80px wysokości, białe tło z border-radius i cieniem)
- Mały tekst nad nagłówkiem: "STOWARZYSZENIE WSPIERANIA ROZWOJU WSI KOBYLA" — Lora, 14px, uppercase, letter-spacing 0.15em, kolor golden-wheat, z linią dekoracyjną po obu stronach
- **H1:** "Razem budujemy przyszłość naszej wsi" — Playfair Display 800, 48-64px, text-white, text-shadow duży
- **Podtytuł:** "Łączymy mieszkańców gminy Kornowac — informujemy, wspieramy, działamy wspólnie" — Source Sans 3, 20px, text-light, opacity 0.9
- **Dwa przyciski CTA obok siebie:**
  1. "Poznaj nasze działania" — tło golden-wheat, tekst bark-brown, padding 14px 36px, font-size 17px, border-radius 12px
  2. "Zgłoś zagrożenie" — outlined (border white/60%), tekst biały, hover: bg white/10%
- Pod przyciskami: mały tekst "Gmina Kornowac | woj. śląskie" — italic, opacity 0.6

**Scroll indicator:** na dole sekcji — animowana strzałka w dół (ChevronDown, bounce animation)

---

### SEKCJA 2: O NAS (tło: warm-cream)

**Nagłówek sekcji:**
- Mały tekst nad H2: "O STOWARZYSZENIU" — uppercase, letter-spacing, kolor forest-green, Lora
- **H2:** "Kim jesteśmy" — Playfair Display 700, 40px, kolor text-dark
- Podtytuł: "Stowarzyszenie Wspierania Rozwoju Wsi Kobyla to organizacja skupiająca aktywnych mieszkańców i lokalne NGO z terenu gminy Kornowac." — Source Sans 3, 18px, opacity 0.7

**Layout dwukolumnowy (55/45):**

**Lewa kolumna (55%):**
- Tekst akapitowy (Source Sans 3, 17px, line-height 1.8):

  "Nasze stowarzyszenie działa na rzecz rozwoju wsi Kobyla i całej gminy Kornowac. Skupiamy mieszkańców, którym zależy na przyszłości ich małej ojczyzny — organizujemy warsztaty, wydarzenia kulturalne, budujemy infrastrukturę rekreacyjną i dbamy o bezpieczeństwo lokalnej społeczności."

  "Współpracujemy z innymi organizacjami pozarządowymi z terenu gminy, tworząc sieć wsparcia i wymiany informacji. Razem możemy więcej — wspólnie realizujemy projekty, dzielimy się doświadczeniem i budujemy silną społeczność."

  "Wierzymy, że aktywni mieszkańcy to fundament rozwoju każdej wsi. Dlatego angażujemy się w inicjatywy, które łączą ludzi — od warsztatów wokalnych po budowę sceny plenerowej 'Brzozowy Gaj'."

- **Statystyki w rzędzie (3 kolumny):**
  - Duża liczba (Playfair Display 800, 44px, forest-green) + opis pod spodem (14px, text-dark/70%)
  - "2015" — "Rok założenia"
  - "12+" — "Zrealizowanych projektów"
  - "5" — "Organizacji partnerskich"

- Link do YouTube: przycisk "Nasz kanał YouTube" — ikona Youtube + tekst, outlined (border forest-green), hover: bg forest-green/10% — link: https://www.youtube.com/@KobylaRazem

**Prawa kolumna (45%):**
- Zdjęcie `hero-kobyla-2.jpg` (prace społeczne) — border-radius 16px, shadow-2xl
- Obrót o -2deg (transform rotate) dla dynamiki
- Pod zdjęciem: podpis "Wspólna praca na rzecz wsi" — italic, 14px, text-dark/50%

---

### SEKCJA 3: NASZE DZIAŁANIA (tło: bark-brown, tekst: text-light)

Ta sekcja dzieli się na dwie zakładki/karty: **"Aktualne projekty"** i **"Zrealizowane projekty"**.

**Nagłówek sekcji:**
- Mały tekst: "DZIAŁANIA" — uppercase, golden-wheat
- **H2:** "Co robimy dla naszej gminy" — Playfair Display 700, biały
- Podtytuł: "Realizujemy projekty, które zmieniają życie mieszkańców na lepsze."

**Przełącznik zakładek (tabs):** dwa przyciski — "Aktualne projekty" | "Zrealizowane projekty"
- Aktywna zakładka: bg golden-wheat, tekst bark-brown
- Nieaktywna: bg transparent, border white/30%, tekst white

**ZAKŁADKA 1 — Aktualne projekty:**

Grid 2 kolumny (1 na mobile). Każdy projekt to karta:
- bg wood-brown/30%, backdrop-blur, border white/10%, border-radius 16px, padding 28px
- Ikona Lucide w kole (48px, bg golden-wheat/20%, kolor golden-wheat) + nazwa projektu (Lora 600, 20px, biały)
- Opis projektu (Source Sans 3, 16px, text-light/80%)
- Badge ze statusem: "W realizacji" (bg lime-accent/20%, text lime-accent)
- Przycisk "Dowiedz się więcej →" — text golden-wheat, hover: underline

Przykładowe projekty:
1. Ikona `MapPin` — **"Mapa zagrożeń gminy Kornowac"** — "Interaktywna mapa umożliwiająca mieszkańcom zgłaszanie zagrożeń i niebezpiecznych miejsc na terenie gminy. Zgłoszenia trafiają bezpośrednio do urzędu gminy." — Status: W realizacji
2. Ikona `Music` — **"Warsztaty wokalne 'Kobyla Razem'"** — "Cykliczne warsztaty muzyczne integrujące mieszkańców gminy — śpiewamy razem, budujemy wspólnotę przez muzykę." — Status: W realizacji

**ZAKŁADKA 2 — Zrealizowane projekty:**

Grid 2 kolumny. Każdy projekt to karta:
- bg wood-brown/20%, border white/10%, border-radius 16px, padding 28px
- Ikona + nazwa + opis + rok realizacji
- Badge: "Zrealizowany" (bg forest-green/30%, text lime-accent)

Przykładowe projekty:
1. Ikona `Theater` — **"Scena plenerowa 'Brzozowy Gaj'"** — "Budowa drewnianej sceny plenerowej do organizacji wydarzeń kulturalnych, koncertów i festynów wiejskich." — Rok: 2021
2. Ikona `Users` — **"Warsztaty partycypacyjne 2025"** — "Dwudniowe warsztaty z udziałem mieszkańców i organizacji, podczas których wypracowano pomysły na rozwój gminy." — Rok: 2025

---

### SEKCJA 4: MAPA ZAGROŻEŃ (tło: warm-cream)

**To kluczowa, unikalna sekcja strony.**

**Nagłówek sekcji:**
- Mały tekst: "BEZPIECZEŃSTWO" — uppercase, sunset-orange
- **H2:** "Mapa zagrożeń gminy Kornowac" — Playfair Display 700
- Podtytuł: "Widzisz zagrożenie? Zgłoś je! Twoje zgłoszenie trafi do stowarzyszenia i urzędu gminy."

**Layout dwukolumnowy (60/40, na mobile kolumna):**

**Lewa kolumna (60%) — Mapa:**
- Osadzona mapa Google Maps (iframe embed) wycentrowana na gminie Kornowac
- Wymiary: 100% width, min-height 500px, border-radius 16px, shadow-xl
- Na mapie oznaczone piny ze zgłoszonymi zagrożeniami (pobierane z bazy Supabase)
- Każdy pin: kliknięcie otwiera popup z opisem zgłoszenia, kategorią i datą
- Kategorie pinów (różne kolory):
  - Czerwony: "Zagrożenie drogowe" (dziury, brak oświetlenia, niebezpieczne skrzyżowanie)
  - Pomarańczowy: "Zagrożenie środowiskowe" (dzikie wysypisko, zanieczyszczenie wody)
  - Żółty: "Uszkodzona infrastruktura" (złamane drzewo, uszkodzony chodnik)
  - Niebieski: "Inne"

**Prawa kolumna (40%) — Formularz zgłoszeniowy:**
- Kontener: bg white, border-radius 16px, shadow-xl, padding 28px, border-left 4px sunset-orange
- Tytuł: "Zgłoś zagrożenie" — Lora 600, 22px
- Pola formularza (shadcn/ui):
  - Kategoria zagrożenia — Select/dropdown z powyższych kategorii (wymagane)
  - Lokalizacja — input tekstowy (np. "ul. Główna przy sklepie", wymagane)
  - Opis zagrożenia — textarea, min 3 rzędy (wymagane)
  - Zdjęcie — opcjonalny upload zdjęcia (do Supabase Storage)
  - Imię zgłaszającego — input (opcjonalne — "Anonim" domyślnie)
  - Telefon kontaktowy — input (opcjonalne)
- Checkbox: "Wyrażam zgodę na przetwarzanie danych w celu obsługi zgłoszenia"
- Przycisk "Wyślij zgłoszenie" — tło sunset-orange, tekst biały, pełna szerokość, hover: glow
- Pod formularzem: tekst informacyjny: "Zgłoszenie zostanie przekazane do stowarzyszenia i urzędu gminy Kornowac. Nie publikujemy danych osobowych zgłaszających."

**Pod mapą — statystyki zgłoszeń (3 karty w rzędzie):**
1. Ikona `AlertTriangle` (sunset-orange) — **"12"** — "Aktywnych zgłoszeń"
2. Ikona `CheckCircle` (forest-green) — **"34"** — "Rozwiązanych zagrożeń"
3. Ikona `Clock` (sky-blue) — **"48h"** — "Średni czas reakcji"

---

### SEKCJA 5: ORGANIZACJE PARTNERSKIE (tło: bark-brown, tekst: text-light)

**Nagłówek sekcji:**
- Mały tekst: "WSPÓŁPRACA" — uppercase, golden-wheat
- **H2:** "Organizacje z naszej gminy" — Playfair Display 700, biały
- Podtytuł: "Współpracujemy z organizacjami pozarządowymi z terenu gminy Kornowac. Razem tworzymy silniejszą społeczność."

**Grid kart (3 kolumny desktop, 1 mobile):**

Każda karta organizacji:
- bg wood-brown/30%, backdrop-blur, border white/10%, border-radius 16px, padding 24px, text-center
- Placeholder na logo organizacji (kółko 80px, bg white/10%, ikona Building2)
- Nazwa organizacji — Lora 600, 18px, biały
- Krótki opis działalności — Source Sans 3, 15px, text-light/70%
- Link: "Odwiedź stronę →" lub "Zobacz na Facebooku →" — golden-wheat, hover: underline

Przykładowe organizacje (placeholdery):
1. **"Koło Gospodyń Wiejskich Kobyla"** — "Kultywowanie tradycji kulinarnych i rękodzielniczych wsi Kobyla."
2. **"Ochotnicza Straż Pożarna"** — "Na straży bezpieczeństwa mieszkańców gminy od pokoleń."
3. **"Stowarzyszenie Miłośników Kornowac"** — "Promocja walorów turystycznych i historycznych gminy."

**CTA pod gridiem:**
- Tekst: "Twoja organizacja działa na terenie gminy Kornowac? Skontaktuj się z nami — chętnie nawiążemy współpracę!"
- Przycisk: "Dołącz do sieci" — outlined (border golden-wheat, text golden-wheat), hover → fill

---

### SEKCJA 6: AKTUALNOŚCI (tło: sand)

- Mały tekst: "AKTUALNOŚCI" — uppercase, forest-green
- **H2:** "Co u nas słychać?" — Playfair Display 700
- Podtytuł: "Śledź nasze działania i dowiedz się, co dzieje się w gminie Kornowac."

**Grid 3 kolumny (1 na mobile):**

Każda karta:
- Białe tło, border-radius 16px, shadow-xl, overflow hidden
- Góra: placeholder na zdjęcie (aspect-ratio 16/9, szare tło z ikoną Image)
- Dół: padding 24px
  - Badge z datą: "15 marca 2026" — małe, bg forest-green/10%, text forest-green, border-radius full, font-size 12px
  - Tytuł: Lora 600, 20px
  - Opis: 2 zdania, Source Sans 3, 15px, opacity 0.7
  - Link "Czytaj więcej →" — forest-green, hover: underline

**3 przykładowe wpisy:**
1. "Warsztaty wokalne — nowa edycja!" — "Zapraszamy na kolejną edycję warsztatów wokalnych 'Kobyla Razem'. Spotkania w każdą sobotę w Domu Kultury."
2. "Mapa zagrożeń już działa" — "Uruchomiliśmy interaktywną mapę zagrożeń. Każdy mieszkaniec może zgłosić niebezpieczne miejsce w gminie."
3. "Podsumowanie warsztatów partycypacyjnych" — "Podczas dwudniowych warsztatów wypracowaliśmy pomysły na rozwój naszej gminy. Dziękujemy wszystkim uczestnikom!"

Przycisk na dole: **"Zobacz wszystkie aktualności →"** — outlined (border forest-green, text forest-green, hover: bg forest-green text white)

---

### SEKCJA 7: GALERIA (tło: bark-brown)

- Mały tekst: "GALERIA" — uppercase, golden-wheat
- **H2:** "Nasza wieś w obiektywie" — Playfair Display 700, biały

**Masonry-style grid (3 kolumny desktop, 2 tablet, 1 mobile):**
- 6 placeholderów na zdjęcia z różnymi aspect-ratio
- Każde zdjęcie: border-radius 12px, hover → scale(1.03) + overlay z ikoną Maximize (Lucide) + podpis
- Placeholder: bg wood-brown, border 1px dashed white/20%, ikona Camera centralna
- Efekt lightbox po kliknięciu (dialog/modal z powiększonym zdjęciem)

Podpisy placeholderów: "Brzozowy Gaj", "Warsztaty wokalne", "Spotkanie stowarzyszenia", "Festyn wiejski", "Prace społeczne", "Nasza wieś"

---

### SEKCJA 8: KONTAKT (tło: warm-cream)

- Mały tekst: "KONTAKT" — uppercase, forest-green
- **H2:** "Skontaktuj się z nami" — Playfair Display 700

**Layout dwukolumnowy (50/50, na mobile: kolumna):**

**Lewa kolumna — formularz:**
- Kontener: bg white, border-radius 16px, shadow-xl, padding 32px
- Pola (shadcn/ui Input/Select):
  - Imię i nazwisko (wymagane)
  - Email (wymagane)
  - Telefon (opcjonalne)
  - Temat — dropdown/select: "Chcę współpracować", "Chcę dołączyć do stowarzyszenia", "Propozycja projektu", "Zgłoszenie zagrożenia", "Inne"
  - Wiadomość — textarea, min 4 rzędy
- Przycisk "Wyślij wiadomość" — tło golden-wheat, tekst bark-brown, pełna szerokość, hover: glow

**Prawa kolumna — dane + mapa:**
- Ikona `MapPin` + Adres: "Stowarzyszenie Wspierania Rozwoju Wsi Kobyla, Kobyla, gmina Kornowac, woj. śląskie"
- Ikona `Mail` + Email: "kontakt@swrwk.pl"
- Ikona `Globe` + Strona: "www.swrwk.pl"
- Ikona `Youtube` + YouTube: "youtube.com/@KobylaRazem" — link: https://www.youtube.com/@KobylaRazem
- Placeholder na mapę: prostokąt 100% width, aspect-ratio 4/3, bg sand, border-radius 12px, ikona Map centralna, tekst "Google Maps"
- Wyróżniony blok na dole: bg forest-green/10%, border-left 4px lime-accent, padding 16px — **"Chcesz dołączyć do stowarzyszenia? Zapraszamy — każdy mieszkaniec może wnieść swój wkład w rozwój naszej wsi!"**

---

### STOPKA (Footer)

**Część 1 — Belka logotypów UE (OBOWIĄZKOWA):**
- Pełna szerokość, **białe tło**, padding 24px 0
- Wycentrowany obrazek: plik `logotypy-ue.jpg` (załączony) — max-width 700px, auto height
- Pod obrazkiem tekst: **"Projekt dofinansowany ze środków Unii Europejskiej w ramach Funduszy Europejskich dla Rozwoju Społecznego"** — Source Sans 3, 13px, text-dark/60%, text-center
- Hashtagi: **#FunduszeUE #FunduszeEuropejskie** — font-weight 600, text-dark/80%

**Część 2 — Footer właściwy (tło: #1A0E0A — ciemniejszy niż bark-brown):**
- **3 kolumny na desktop:**
  1. Logo (logo-swrwk.png, 50px) + "Stowarzyszenie Wspierania Rozwoju Wsi Kobyla" + krótki opis: "Łączymy mieszkańców gminy Kornowac — informujemy, wspieramy, działamy wspólnie." + ikony social media: YouTube (link: https://www.youtube.com/@KobylaRazem), Facebook — hover golden-wheat
  2. Nawigacja: linki do sekcji (Start, O nas, Działania, Mapa zagrożeń, Organizacje, Galeria, Kontakt)
  3. Kontakt: adres, email
- Separator: border-top 1px white/10%
- Copyright: "© 2026 Stowarzyszenie Wspierania Rozwoju Wsi Kobyla. Wszelkie prawa zastrzeżone." — text-center, 13px, opacity 0.5

---

### PANEL ADMINISTRACYJNY (dostępny pod /admin)

Stwórz pełny panel administracyjny dostępny po zalogowaniu pod adresem `/admin`. Panel ma pozwalać członkom stowarzyszenia zarządzać całą treścią strony bez wiedzy technicznej.

**LOGOWANIE:**
- Strona logowania: prosty formularz (email + hasło) na tle bark-brown z logo stowarzyszenia
- Użyj Supabase Auth (email/password) — stwórz tabelę `profiles` z rolami (admin, editor)
- Utwórz pierwsze konto administratora przy seedowaniu bazy:
  - Email: **partycypacje@klaster.org.pl**
  - Hasło: **Adrian11**
  - Rola: admin
- Po zalogowaniu: redirect do dashboardu
- Przycisk "Przypomnij hasło" z resetem przez email
- Zabezpieczenie: wszystkie trasy `/admin/*` chronione — bez logowania redirect do `/admin/login`

**DASHBOARD (strona główna panelu):**
- Sidebar nawigacja (bark-brown tło): Dashboard, Aktualności, Projekty, Mapa zagrożeń, Organizacje, Galeria, Wiadomości, Ustawienia
- Header z: nazwą zalogowanego użytkownika, przyciskiem "Wyloguj", linkiem "Zobacz stronę" (otwiera stronę publiczną)
- Na dashboardzie karty podsumowujące (grid 2x2):
  1. **"Aktywne zgłoszenia zagrożeń"** — liczba nierozwiązanych zgłoszeń, ikona AlertTriangle, kolor sunset-orange
  2. **"Nieprzeczytane wiadomości"** — liczba, ikona Mail, kliknięcie przenosi do Wiadomości
  3. **"Aktualne projekty"** — liczba aktywnych projektów, ikona FolderOpen
  4. **"Organizacje partnerskie"** — liczba aktywnych organizacji, ikona Users
- Pod kartami: **ostatnia aktywność** — lista 5 ostatnich zdarzeń (np. "Nowe zgłoszenie zagrożenia: ul. Główna", "Nowa wiadomość od Jana Kowalskiego", "Opublikowano wpis: Warsztaty...")

**ZARZĄDZANIE AKTUALNOŚCIAMI:**
Tabela `posts` w Supabase: id, title, content (rich text), image_url, published_at, created_at, author_id
- Lista wpisów: tabela z kolumnami — Tytuł, Data, Status (opublikowany/szkic), Akcje (edytuj/usuń)
- Formularz dodawania/edycji:
  - Pole: Tytuł (input)
  - Pole: Treść (textarea z podstawowym formatowaniem — pogrubienie, lista, nagłówek)
  - Pole: Zdjęcie (upload do Supabase Storage, podgląd miniaturki)
  - Checkbox: "Opublikuj od razu" (domyślnie zaznaczony)
  - Przyciski: "Zapisz" / "Anuluj"
- Potwierdzenie przed usunięciem (dialog: "Czy na pewno chcesz usunąć ten wpis?")

**ZARZĄDZANIE PROJEKTAMI:**
Tabela `projects` w Supabase: id, name, description, icon_name, status (active/completed), year, link_url, sort_order, created_at
- **Lista projektów** z badgem statusu (aktualny/zrealizowany), ikoną, rokiem
- Dodawanie/edycja: formularz z polami: Nazwa, Opis, Ikona (dropdown Lucide), Status, Rok realizacji, Link zewnętrzny (opcjonalny)
- Zmiana kolejności: drag-and-drop (aktualizacja sort_order)
- Usuwanie z potwierdzeniem

**ZARZĄDZANIE MAPĄ ZAGROŻEŃ (kluczowa funkcja):**
Tabela `hazard_reports` w Supabase: id, category, location_text, description, image_url, reporter_name, reporter_phone, latitude, longitude, status (new/in_progress/resolved/rejected), admin_notes, created_at, updated_at, resolved_by, resolved_at

- **Lista zgłoszeń** — tabela z kolumnami:
  - Kategoria (z kolorowym badge: czerwony/pomarańczowy/żółty/niebieski)
  - Lokalizacja
  - Data zgłoszenia
  - Status — badge z kolorem:
    - "Nowe" (czerwony) — właśnie zgłoszone, wymaga uwagi
    - "W trakcie" (żółty) — przekazane do urzędu / w trakcie rozwiązywania
    - "Rozwiązane" (zielony) — zagrożenie usunięte
    - "Odrzucone" (szary) — zgłoszenie nieuzasadnione
  - Akcje: szczegóły, zmiana statusu, usuń

- **Widok szczegółowy zgłoszenia:**
  - Wszystkie dane zgłaszającego (imię, telefon — widoczne tylko w panelu, NIE publicznie)
  - Zdjęcie (jeśli załączone) — powiększenie po kliknięciu
  - Mapa z pinem lokalizacji
  - Pole "Notatki administratora" — textarea do wpisywania informacji o podjętych działaniach
  - Przycisk "Zmień status" — dropdown z opcjami
  - Przycisk "Przekaż do urzędu gminy" — generuje email z danymi zgłoszenia (mailto: link)

- **Filtry i wyszukiwanie:**
  - Filtr po kategorii (dropdown)
  - Filtr po statusie (dropdown)
  - Filtr po dacie (od-do)
  - Wyszukiwanie po lokalizacji/opisie

- **Widok mapy** (alternatywny do listy):
  - Mapa Google z wszystkimi pinami zgłoszeń
  - Kliknięcie pinu → popup ze skróconym opisem + przycisk "Szczegóły"
  - Filtrowanie pinów po kategorii i statusie

**ZARZĄDZANIE ORGANIZACJAMI PARTNERSKIMI:**
Tabela `organizations` w Supabase: id, name, description, logo_url, website_url, facebook_url, sort_order, is_active, created_at
- Lista organizacji z miniaturkami logotypów
- Dodawanie: nazwa, opis, upload logo, link do strony, link do Facebooka
- Zmiana kolejności: drag-and-drop
- Aktywacja/dezaktywacja: toggle switch

**GALERIA ZDJĘĆ:**
Tabela `gallery` w Supabase: id, image_url, caption, sort_order, created_at
- Grid miniaturek z podpisami
- Upload: drag-and-drop lub przycisk "Dodaj zdjęcia" (multiple upload do Supabase Storage)
- Edycja podpisu: kliknij na podpis → inline edit
- Zmiana kolejności: drag-and-drop (aktualizacja sort_order)
- Usuwanie: ikona kosza z potwierdzeniem

**WIADOMOŚCI (z formularza kontaktowego):**
Tabela `messages` w Supabase: id, name, email, phone, subject, message, is_read, created_at
- Lista wiadomości: najnowsze na górze, nieprzeczytane wyróżnione (bold + badge)
- Podgląd: kliknij → pełna treść wiadomości
- Oznacz jako przeczytane/nieprzeczytane
- Przycisk "Odpowiedz" — otwiera mailto: link z emailem nadawcy
- Badge w sidebarze: liczba nieprzeczytanych wiadomości

**USTAWIENIA:**
Tabela `settings` w Supabase: id, key, value (JSON)
- Dane kontaktowe: adres, email (edytowalne pola)
- Social media: linki do YouTube i Facebooka
- Dane "O Nas": rok założenia, liczba projektów, liczba organizacji partnerskich (wyświetlane w statystykach)
- Treść sekcji "O Nas" — edytowalny tekst

**DESIGN PANELU:**
- Tło: warm-cream (#FFF8E7), sidebar: bark-brown (#5D4037)
- Akcenty: sunset-orange na przyciskach usuwania/ważnych, golden-wheat na przyciskach zapisu
- Typografia: ta sama co na stronie publicznej (Playfair Display nagłówki, Source Sans 3 tekst)
- Komponenty: shadcn/ui (Table, Card, Input, Button, Dialog, Select, Tabs, Badge, Toast)
- Toast notifications: "Zapisano pomyślnie", "Usunięto", "Błąd — spróbuj ponownie"
- Responsywny: na mobile sidebar zamienia się w hamburger menu

---

### WYMOGI TECHNICZNE

- Pełna responsywność: mobile-first (360px → 768px → 1024px → 1440px)
- Mobile: hamburger menu, 1 kolumna, mniejsze fonty (H1: 32px, H2: 24px)
- Tablet: 2 kolumny w gridach
- Desktop: pełny layout
- Smooth scroll (scroll-behavior: smooth) na linkach nawigacyjnych
- Lazy loading na zdjęciach w galerii (loading="lazy")
- Intersection Observer na animacjach (fade-in, count-up, progress bars)
- Semantyczny HTML (header, nav, main, section, footer, article)
- WCAG AA: kontrast kolorów spełniony, aria-labels na przyciskach i linkach
- Meta tagi SEO: title "Stowarzyszenie Wspierania Rozwoju Wsi Kobyla — Razem budujemy przyszłość", description, og:image
- **Backend: Supabase** — baza danych (PostgreSQL), auth (email/password), storage (zdjęcia, logotypy), RLS (Row Level Security) na wszystkich tabelach
- Tabele: posts, projects, hazard_reports, organizations, gallery, messages, settings, profiles
- Storage buckets: "images" (zdjęcia postów i galerii), "logos" (logotypy organizacji), "hazards" (zdjęcia zgłoszeń zagrożeń)
- RLS: publiczny odczyt danych (SELECT), zapis/edycja/usuwanie tylko dla zalogowanych użytkowników z rolą admin/editor
- Formularz zgłoszenia zagrożenia: publiczny INSERT do `hazard_reports` (bez logowania)
- Formularz kontaktowy: publiczny INSERT do `messages` (bez logowania)

### PLIKI DO ZAŁĄCZENIA

Podczas generowania projektu załącz te pliki:
1. **`hero-kobyla.jpg`** — zdjęcie sceny "Brzozowy Gaj" do sekcji Hero (tło)
2. **`logo-swrwk.png`** — logo Stowarzyszenia Wspierania Rozwoju Wsi Kobyla
3. **`logotypy-ue.jpg`** — belka logotypów UE do stopki (obowiązkowa)

---

## PROMPT END
