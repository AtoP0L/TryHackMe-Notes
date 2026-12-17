# 🎄 Advent of Cyber 2026 – Day 16

## Analiza ataku SSH Brute-Force i dochodzenie w logach uwierzytelniania (Blue Team / Linux)

* **Cel:** Przeprowadzenie analizy powłamaniowej na skompromitowanym serwerze `cort-srv` poprzez zbadanie logów uwierzytelniania SSH w pliku `/var/log/auth.log.1`, zidentyfikowanie źródła ataku *brute-force* przeprowadzonego przez **The GET Bandits**, ustalenie atakowanych kont oraz dokładnego momentu przełamania zabezpieczeń.
* **Użyte narzędzia:**
  * **AttackBox & SSH Client (`ssh`, `id`)** – zdalne połączenie ze skompromitowanym serwerem (`ssh analyst@MACHINE_IP`) i weryfikacja kontekstu konta (`uid=1002`).
  * **Narzędzia tekstowe Linux (`grep`, `awk`, `sort`)** – filtrowanie tysięcy wpisów z logów pod kątem nieudanych (`Failed password`) oraz udanych (`Accepted password`) prób logowania.
  * **Hydra (`thc-hydra`)** – omówione narzędzie do zautomatyzowanego łamania haseł przez słownik (`hydra -l username -P passwords.txt ssh://server_ip`).
* **Kluczowe informacje:**
  * **Uwierzytelnianie SSH (Hasło vs Klucze kryptograficzne):**
    * Logowanie hasłem jest wygodne, ale podatne na zautomatyzowane ataki słownikowe (*brute-force*) w przypadku słabych lub powtarzających się haseł.
    * Uwierzytelnianie kluczami SSH (`ssh -i id_rsa.pem`) opiera się na parze kluczy (prywatny po stronie klienta, publiczny na serwerze) i skutecznie eliminuje ryzyko ataków brute-force.
  * **Analiza wpisów w `/var/log/auth.log.1`:**
    * `Failed password for invalid user <konto>` – nieudana próba logowania na konto, które **nie istnieje** w systemie (`it-admin`, `it-backup`).
    * `Failed password for <konto>` – nieudana próba logowania na **istniejące** konto systemowe (`it-support`).
    * `Accepted password for <konto>` – potwierdzenie skutecznego złamania hasła i uzyskania dostępu do powłoki serwera.
  * **Przydatne komendy filtrujące logi:**
    * `grep "Failed password" /var/log/auth.log.1` – wyodrębnienie nieudanych prób logowania.
    * `grep "Accepted password" /var/log/auth.log.1` – namierzenie momentu przejęcia konta.
* **Zanotowane tropy:**
  * Badany zasób: serwer `cort-srv` (plik logów `/var/log/auth.log.1`), UID konta analityka: `1002`.
  * Adres IP atakującego: `192.168.130.54`.
  * Celowane konta użytkowników (alfabetycznie): `it-admin`, `it-backup`, `it-support` (jedyne istniejące konto w systemie: `it-support`).
  * Moment pierwszego złamania hasła aktywnego użytkownika: `2026-07-28 10:27:29`.
