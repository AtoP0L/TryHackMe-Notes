# 🎄 Advent of Cyber 2026 – Day 10

## Ominięcie uwierzytelniania i podatność SQL Injection (Web / AppSec)

* **Cel:** Wykorzystanie podatności SQL Injection do ominięcia panelu logowania *Bank of Wareville Admin Portal* bez znajomości hasła, aby przejąć ukryte pliki operacyjne pozostawione przez **The GET Bandits**.
* **Użyte narzędzia:**
  * **View Site (Bank of Wareville Admin Portal)** – formularz logowania z włączonym na żywo panelem podglądu zapytania SQL (*Query Preview*).
* **Kluczowe informacje:**
  * **Authentication Bypass** – obejście mechanizmu uwierzytelniania bez poprawnych danych logowania (np. przez domyślne hasła, błędy logiki, manipulację sesją/tokenem lub wstrzyknięcie kodu SQL).
  * **SQL Injection (SQLi)** – podatność polegająca na manipulowaniu zapytaniami do bazy danych poprzez niezabezpieczone dane wejściowe użytkownika.
  * **Budowa klasycznego payloadu `' OR 1=1 --`:**
    * `'` – zamyka przedwcześnie ciąg tekstowy w zapytaniu SQL (`username = ''`).
    * `OR 1=1` – dodaje warunek zawsze prawdziwy (tautologię), dzięki czemu baza zwraca wiersze niezależnie od poprawności loginu.
    * `--` – rozpoczyna komentarz SQL (*Comment*), powodując zignorowanie reszty linii zapytania (w tym weryfikacji hasła `AND password = '...'`).
  * **Parameterised Queries (*Prepared Statements*)** – główna metoda obrony przed SQL Injection; sprawia, że dane wprowadzone przez użytkownika są zawsze traktowane wyłącznie jako zwykłe dane, a nigdy jako wykonywalny kod SQL.
* **Zanotowane tropy:**
  * Cel ataku: panel administracyjny *Bank of Wareville Admin Portal*.
  * Użyty payload do ominięcia logowania: `' OR 1=1 --`.
  * Znalezione zasoby: *GET Bandits' Operation Files* (logi celów atakowanych przez grupę w Wareville).
  * Zdobyta flaga: `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`.
