# 🎄 Advent of Cyber 2026 – Day 13

## Podstawy pracy w SOC, analiza logów SIEM i eskalacja alertów (Blue Team / SOC)

* **Cel:** Przeprowadzenie triage'u alertów w centrum operacji bezpieczeństwa (*SOC*) po nagłej awarii zasilania w Wareville, oddzielenie rutynowej aktywności od podejrzanych zdarzeń oraz przygotowanie profesjonalnego przekazania sprawy (*hand-off*) dla kolejnego zespołu analityków.
* **Użyte narzędzia:**
  * **Wareville Watch (SIEM & Network Timeline)** – symulator konsoli SOC do korelacji zdarzeń sieciowych i hostowych, weryfikacji alertów z harmonogramem prac oraz eskalacji incydentów.
* **Kluczowe informacje:**
  * **Hierarchia przetwarzania danych w SOC (*Event $\rightarrow$ Log $\rightarrow$ Alert $\rightarrow$ Incident*):**
    * **Event** – pojedyncze zdarzenie w systemie lub sieci (np. logowanie, połączenie sieciowe).
    * **Log** – zapisany rekord jednego lub wielu zdarzeń pochodzący ze źródeł hostowych (*Host sources*, np. stacje robocze, serwery) lub sieciowych (*Network sources*, np. firewalle, DNS, proxy).
    * **Alert** – sygnał wygenerowany przez regułę detekcji (*detection rule*) w systemie **SIEM**, wymagający weryfikacji przez człowieka (pytanie, a nie gotowy werdykt).
    * **Incident** – potwierdzony przez analityka problem bezpieczeństwa wymagający podjęcia działań naprawczych.
  * **Weryfikacja kontekstu (*Alert Triage*):**
    * Pierwszy alert (`Generator controller accessed` o `08:05` dla `HOUSE-GENERATOR`) został zamknięty jako *Expected activity*, ponieważ czas, źródło i cel pokrywały się z harmonogramem konserwacji (*maintenance schedule*).
  * **Analiza osi czasu i eskalacja bez nadinterpretacji (*Evidence before claims*):**
    * Kontroler sieci energetycznej `GRID-TRAIN-01` połączył się trzykrotnie o `08:13` z nieautoryzowanym adresem IP `10.10.24.19` (spoza listy zatwierdzonych domen `updates.wareville.local` oraz `soc.wareville.local`), a minutę później (`08:14`) przestał wysyłać sygnał *heartbeat*.
    * W raporcie przekazującym (*hand-off*) oddzielono twarde fakty od niepotwierdzonych wniosków – wskazano tropy (*lead*) do dalszego śledztwa (*Escalate for investigation*), nie przypisując ataku konkretnemu sprawcy bez pełnych dowodów.
* **Zanotowane tropy:**
  * Badany zasób (*Affected asset*): `GRID-TRAIN-01` (kontroler sieci energetycznej).
  * Podejrzany cel połączeń: nieautoryzowany adres IP `10.10.24.19` (3 połączenia o `08:13`, po których nastąpiła utrata sygnału *heartbeat* o `08:14`).
  * Podjęta decyzja w SOC: `Escalate for investigation` wraz z notatką *hand-off*.
  * Zdobyta flaga: `THM{EV1DENCE_B4_CL41MS}`.
