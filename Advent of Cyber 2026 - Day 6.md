# 🎄 Advent of Cyber 2026 – Day 6

## Duże modele językowe (LLM) i AI w cyberbezpieczeństwie (Red Team / Blue Team)

* **Cel:** Zrozumienie mechanizmu działania dużych modeli językowych (LLM), sposobów ich wykorzystania do generowania spersonalizowanego phishingu oraz zastosowania AI w pracy analityka SOC.
* **Użyte narzędzia:**
  * **ELF (*Everyday Language Friend*)** – ogólny asystent AI oparty na technologii LLM.
  * **AIDE (*AI Investigation and Detection Engine*)** – wyspecjalizowany asystent SOC do analizy zagrożeń i phishingu.

### Kluczowe informacje i pojęcia
* **Jak działają LLM:**
  * **Next-token prediction** – model nie „myśli”, lecz przewiduje najbardziej prawdopodobny kolejny fragment tekstu (token) na podstawie wcześniejszego kontekstu (*one token at a time*).
  * **Transformer** – architektura pozwalająca modelowi analizować cały tekst wejściowy jednocześnie i zachowywać spójność kontekstu (np. imię, stanowisko i przełożony w kampanii phishingowej).
  * **Halucynacje (*Hallucination*)** – zjawisko generowania przez model brzmiących wiarygodnie, ale fałszywych lub zmyślonych informacji.
* **Zastosowanie AI w SOC (Blue Team):**
  * **Analiza phishingu:** Szybkie wykrywanie literówek w domenach (**Typosquatting**, np. `warevile.thm` zamiast `wareville.thm`), podejrzanych linków oraz presji czasu.
  * **Wieloetapowe promptowanie (*Multi-stage prompting*):** Stopniowe zgłębianie tematu (od ogólnego obrazu do szczegółowych wektorów ataku i metod obrony) ułatwia weryfikację odpowiedzi AI i wyłapywanie halucynacji.

### Zanotowane tropy i odpowiedzi z pokoju
* **Przeanalizowany e-mail:** Wiadomość od `townhall@warevile.thm` (typosquatting) zachęcająca do kliknięcia w link `https://tbfc-holiday-2026.thm/confirm`.
* **Odpowiedzi do zadań (Q&A):**
  * Co przewiduje LLM na każdym kroku generowania tekstu: `next token`
  * Zjawisko generowania przez LLM błędnych informacji brzmiących jak prawda: `hallucination`
  * Fraza kończąca wyjaśnienie działania *next-token prediction* przez ELF: `one token at a time`
  * Podejrzany adres URL wskazany przez AIDE w analizowanym e-mailu: `https://tbfc-holiday-2026.thm/confirm`
  * Technika użyta w adresie nadawcy (`warevile.thm`), aby wyglądał wiarygodnie: `Typosquatting`
* **Zdobyta flaga:**
  * Zabezpieczenie czujnika latarni morskiej (*Wareville Harbour*): `THM{lighthouse_secured!}`
