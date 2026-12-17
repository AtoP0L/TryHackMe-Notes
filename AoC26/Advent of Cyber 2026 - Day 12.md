# 🎄 Advent of Cyber 2026 – Day 12

## Wykorzystanie podatności Race Condition przy generowaniu tokenów (Web / AppSec)

* **Cel:** Wykorzystanie błędu współbieżności (*Race Condition*) w portalu *Wareville Incident Review Portal* poprzez wysłanie równoległych żądań HTTP, aby wymusić wygenerowanie wielu ważnych tokenów dochodzeniowych dla pojedynczego raportu.
* **Użyte narzędzia:**
  * **AttackBox & Przeglądarka WWW** – weryfikacja normalnego działania portalu i historii wydanych tokenów (*Token History*).
  * **Python (`requests`, `concurrent.futures`)** – skrypt wykorzystujący pulę wątków (`ThreadPoolExecutor`) do jednoczesnego wysłania 10 żądań `POST`.
* **Kluczowe informacje:**
  * **Race Condition (wyścig)** – podatność występująca wtedy, gdy wiele równoległych żądań odczytuje i modyfikuje ten sam zasób w tym samym czasie, przechodząc walidację zanim aplikacja zdąży zaktualizować swój stan.
  * **Przyczyna błędu (Timing / TOCTOU):**
    * Backend wykonuje kolejno: sprawdzenie czy raport ma token $\rightarrow$ wygenerowanie tokena $\rightarrow$ oznaczenie raportu jako przetworzonego.
    * Klasyfikator AI działa poprawnie (pełni jedynie rolę doradczą), a błąd leży wyłącznie w braku atomowości logiki backendu.
  * **Skrypt eksploatujący podatność (`POST /api/reports/12/issue-token`):**
    * Wykorzystanie `ThreadPoolExecutor(max_workers=10)` pozwala wysłać serię żądań niemal w tej samej milisekundzie, omijając ograniczenie jednego tokena na raport.
  * **Metody obrony (Mitigations):**
    * **Operacje atomowe (*Atomic Operations*)** – połączenie walidacji i zmiany stanu w jedną niepodzielną operację.
    * **Blokady bazodanowe (*Database Locking*) i transakcje** – synchronizacja dostępu oraz wymuszenie więzów unikalności (*uniqueness constraints*) na poziomie bazy danych.
    * **Kontrola idempotentności (*Idempotency Controls*)** – gwarancja, że wielokrotne wywołanie tej samej operacji logicznej nie utworzy duplikatów.
* **Zanotowane tropy:**
  * Cel ataku: endpoint `POST /api/reports/12/issue-token` w *Wareville Incident Review Portal*.
  * Metoda ataku: współbieżne żądania `POST` (10 równoległych wątków w Pythonie).
  * Zdobyta flaga: `THM{one_token_too_many}`.

