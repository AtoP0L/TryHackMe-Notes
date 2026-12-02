# 🎄 Advent of Cyber 2026 – Day 1

## Zarządzanie kontami i logi Windows (Blue Team)

* **Cel:** Identyfikacja i zablokowanie nieautoryzowanego konta w systemie Windows.
* **Użyte narzędzia:**
  * `lusrmgr.msc` (**Local Users and Groups**) – sprawdzanie lokalnych kont, grup uprawnień oraz wyłączanie konta (*Account is disabled*).
  * `eventvwr.msc` (**Event Viewer**) – Podgląd zdarzeń systemowych i bezpieczeństwa.
* **Kluczowe informacje:**
  * Grupa **`Administrators`** – pełna kontrola nad systemem Windows.
  * **Event ID `4624`** – udane logowanie do systemu (Logon).
  * **Event ID `4720`** – utworzenie nowego konta użytkownika.
* **Zanotowane tropy:**
  * Podejrzane konto: `betti_user` (Betti Dangs).
  * Adres IP z terminala w serwerowni (pokój wstępny): `197.45.82.16`.
