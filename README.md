<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Karol Leszczyński — buduję i prowadzę projekty cyfrowe, aż zaczną pracować" src="assets/header-light.svg">
</picture>

Jestem programistą z Torunia. Buduję aplikacje webowe i mobilne, sklepy internetowe,
dodatki do przeglądarki, Worda i WordPressa oraz integracje no-code — własne produkty
i projekty klientów.

---

## Produkty

Każdy ma prawdziwych użytkowników, własną infrastrukturę i historię wdrożeń w sklepach.

| Produkt | Rok | Co to jest | Kanały wydania |
| --- | --- | --- | --- |
| **[Matury Online](https://matury-online.pl)** | 2025 | Przygotowanie do matury z 11 przedmiotów. Wypracowania ocenia model według kryteriów CKE, nagrania do angielskiego i niemieckiego powstają na żywo. | Web · Google Play |
| **[Sitario](https://sitario.com)** | 2025 | Strona firmowa w abonamencie: system pisze treści, publikuje ją na domenie klienta w godzinę i prowadzi dalej. Osobny moduł uruchamia kampanię Google Ads. | Web · Google Play (PWA) |
| **[Cytado](https://cytado.com)** | 2026 | Przypisy z numerem strony z druku i linkiem do źródła. Kiedy źródła nie ma, mówi to wprost, zamiast je wymyślić. | Web · Chrome Web Store · Word/Docs i WordPress *(w weryfikacji)* |
| **[Smart-Copy](https://www.smart-copy.ai)** | 2024 | Teksty pisane na źródłach: research, konspekt do akceptacji, pisanie sekcjami, grafika. Publiczne API i webhooki. | Web · Zapier · n8n · WordPress · Google Play i Make *(w weryfikacji)* |
| **[InkMagnet](https://inkmagnet.com)** | 2026 | Generator ebooków: research, rozdziały ze źródłami, okładka, PDF w jakości drukarskiej i EPUB. | Web · Google Play *(w przygotowaniu)* |
| **[Silniki Elektryczne](https://silniki-elektryczne.com.pl)** | 2021 | Sklep i hurtownia silników od 0,09 do 285 kW. Wyszukiwarka rozumie zapytania w rodzaju „4kW 1400obr SEW”. | Sklep |
| **[Mekra](https://www.mekra.pl)** | 2025 | Fronty meblowe na wymiar. Konfigurator liczy cenę na bieżąco: dekor, wymiary każdego frontu, ramiak 7/18/36/60 mm, szkło i lustro. | Sklep |

---

## Jak to robię

**Cały stos, jedna głowa.** Backend, frontend, baza, kolejki, płatności, poczta, DNS, serwery.
Nie ma etapu, w którym trzeba czekać na kogoś innego albo tłumaczyć kontekst od nowa.

**Do klientów, nie do prezentacji.** Projekt kończy się pozyskanymi klientami i rosnącym
ruchem — a po drodze wpisem w Google Play, Chrome Web Store czy katalogu Zapiera, razem
z weryfikacjami, regulaminem i polityką prywatności, które te sklepy sprawdzają.

**Prowadzenie po starcie.** Kilka z tych produktów działa od lat i wciąż dostaje nowe
funkcje. Utrzymanie to monitoring, backupy, migracje i odbieranie telefonu, gdy coś
padnie w niedzielę.

**Rachunek się musi zgadzać.** Infrastruktura dobierana pod realny ruch, a nie pod slajd.
Wspólne serwery dla kilku projektów, koszty modeli AI liczone per wywołanie.

**Skalowanie, gdy jest po co.** Kolejki zamiast długich żądań, cache tam gdzie boli,
migracje bez przestoju.

**Decyzje na danych.** GA4, Search Console, logi i własne panele — sprawdzam, co
faktycznie się klika i ile kosztuje, zanim zaproponuję kolejny krok.

---

## Warsztat

Ten sam schemat obsługuje platformę edukacyjną, generator tekstów i sklep — zmienia się
logika, nie fundament.

```
Klienci      Astro + React · Expo / React Native · Chrome MV3 · Word i Google Docs · Zapier / n8n / Make
Krawędź      CloudFront + S3 · nginx i certyfikaty · Route 53
Aplikacja    Fastify 5 · Next.js (App Router) · PM2 na EC2
Praca w tle  kolejki zadań · cron i watchdogi · worker w Pythonie
Dane         PostgreSQL · Prisma albo czyste SQL · S3 na pliki
Usługi       Claude API · Replicate (FLUX) · Stripe · SES · Google TTS
```

Poza tym: LaTeX i Quarto do podręczników przygotowywanych do druku.

---

## Liczby

Ostatnie 90 dni na 48 prowadzonych domenach — własne produkty i serwisy klientów razem
(dane klientów wyłącznie w sumach zbiorczych):

```
21 442   użytkowników
32 416   sesji
21 963   wejść z wyszukiwarki
1,08 mln wyświetleń w Google
```

Odczyt z 13.08.2026, okres 14.05–12.08.2026. Część wzrostu to serwisy, które doszły
w tym czasie — na [karol-leszczynski.pl](https://karol-leszczynski.pl) jest ten sam
wykres miesiąc po miesiącu.

---

## Kontakt

Masz produkt, który powinien trafić dalej niż tylko na własną stronę? Odpisuję zwykle
tego samego dnia — najchętniej na konkret.

- **[kontakt@karol-leszczynski.pl](mailto:kontakt@karol-leszczynski.pl)**
- **[+48 509 370 772](tel:+48509370772)**
- [karol-leszczynski.pl](https://karol-leszczynski.pl)
- [Profil w Google Play](https://play.google.com/store/apps/dev?id=4718775522077562092&hl=pl)

<sub>Piszę od 2009 roku, koduję od kilkunastu. Jedno wynikło z drugiego.</sub>
