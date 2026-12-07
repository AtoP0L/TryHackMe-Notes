# 🎄 Advent of Cyber 2026 – Day 3

## Analiza Phishingu i Socjotechnika (Blue Team / Security Awareness)

* **Cel:** Rozpoznawanie wiadomości phishingowych na podstawie analizy nadawcy, domeny i linków w skrzynce pocztowej mieszkańców Wareville.
* **Użyte narzędzia:**
  * **Wareville Inbox** – interaktywny symulator skrzynki pocztowej do klasyfikacji wiadomości (*Real* vs *Phishing*).

### Kluczowe informacje i pojęcia
* **Phishing i Socjotechnika (Social Engineering):**
  * Phishing nie łamie zabezpieczeń technicznych ani haseł – manipuluje ludzkim osądem (*people*, a nie *machines*).
  * AI wyeliminowało dawne oznaki masowego spamu (błędy językowe, identyczna treść) – ataki są dziś spersonalizowane i generowane na masową skalę.
* **3 dźwignie psychologiczne wykorzystywane w atakach:**
  1. **Autorytet (Authority)** – podszywanie się pod pracodawcę, bank lub instytucję.
  2. **Kusząca oferta (Tempting offer)** – obietnica niespodziewanej nagrody lub wolnego (obniża czujność).
  3. **Pilność (Urgency)** – presja czasu wymuszająca szybkie działanie bez zastanowienia.
* **Złota zasada weryfikacji (kolejność sprawdzania):**
  1. **Zweryfikuj źródło:** Sprawdź pełny adres e-mail nadawcy (nie tylko nazwę wyświetlaną) pod kątem literówek i domen podszywających się (**lookalike domain**, np. zamiana małego `l` na wielkie `I` w `@wareviIle.thm`).
  2. **Zweryfikuj cel (link):** Najedź kursorem na link (**hover** na komputerze) lub przytrzymaj go (**long-press** na telefonie), aby podejrzeć prawdziwy adres URL (uwaga na skracacze linków typu `bit.ly` w alertach bezpieczeństwa).
  3. **Zweryfikuj prośbę:** Przy nietypowych żądaniach potwierdź je innym, zaufanym kanałem komunikacji (**second channel**, np. telefon pod znany wcześniej numer) – nawet jeśli adres nadawcy jest prawdziwy (konto mogło zostać przejęte).

### Zanotowane tropy i odpowiedzi z pokoju
* **Odpowiedzi do zadań (Q&A):**
  * Ogólna kategoria ataku manipulującego ludźmi zamiast łamania oprogramowania: `social engineering`
  * Dźwignia perswazji wywołana presją czasu: `urgency`
  * Phishing celuje w ______ zamiast w maszyny: `people`
  * Akcja na komputerze pozwalająca podejrzeć prawdziwy adres linku bez klikania: `hover`
  * Typ fałszywej domeny udającej prawdziwą (np. `@wareviIle.thm`): `lookalike domain`
  * Osobny, znany i zaufany kanał do potwierdzenia podejrzanej prośby: `second channel`
* **Zdobyta flaga:**
  * *Wareville Inbox*: `THM{wareville_mcskidy_last_line_of_defense}`


