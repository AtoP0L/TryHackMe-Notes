# 🎄 Advent of Cyber 2026 – Day 8

## Wyszukiwanie ukrytych zasobów WWW – Directory Brute-Forcing (Web / Red & Blue Team)

* **Cel:** Wykrycie niepodlinkowanego panelu administracyjnego oraz publicznie dostępnego pliku konfiguracyjnego na stronie gazety *The Wareville Gazette*, zanim zrobią to **The GET Bandits** (Echo i Techo).
* **Użyte narzędzia:**
  * **`gobuster`** – narzędzie wiersza poleceń do automatycznego wyszukiwania ukrytych katalogów i plików na serwerach WWW za pomocą list słów (*wordlists*).
  * **Przeglądarka internetowa** – bezpośredni odczyt ujawnionego pliku `.env` oraz logowanie do panelu CMS.
* **Kluczowe informacje:**
  * **Directory brute-forcing** – technika polegająca na automatycznym odpytywaniu serwera o tysiące potencjalnych nazw katalogów i plików w celu znalezienia niepodlinkowanych zasobów.
  * **Atak słownikowy (*Dictionary Attack*)** – zgadywanie na podstawie gotowej listy najczęstszych nazw (*wordlist*, np. `/usr/share/wordlists/dirb/common.txt`). Szybszy niż *pure brute-force*.
  * **Komendy Gobuster:**
    * Skanowanie katalogów: `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt`
    * Skanowanie z konkretnym rozszerzeniem pliku (np. `.env`): `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env`
  * **Kody statusu HTTP w wynikach:**
    * **`200`** – zasób istnieje i jest publicznie dostępny.
    * **`301`** – przekierowanie (np. na katalog `/admin/`).
    * **`403`** – zasób istnieje, ale dostęp jest zabroniony (*Forbidden*).
  * **Pliki `.env`** – pliki konfiguracyjne przechowujące zmienne środowiskowe (np. dane logowania do bazy danych lub CMS), które nigdy nie powinny być dostępne z poziomu przeglądarki.
  * **Ochrona przed atakiem:** niepoleganie na „ukryciu” adresu (*security by obscurity*), usuwanie zbędnych plików konfiguracyjnych/backupów z katalogu publicznego oraz monitorowanie logów pod kątem szybkich serii żądań.
* **Zanotowane tropy:**
  * Ukryty panel administracyjny: `/admin` (Status `301`).
  * Wyciekły plik konfiguracyjny: `/config.env` (Status `200`).
  * Dane logowania do panelu CMS: `admin` : `Gazette2026!`.
  * Zdobyta flaga: `THM{WEBSITE_HACKED001}`.
