# 🎄 Advent of Cyber 2026 – Day 4

## Podstawy terminala Linux i inwentaryzacja systemu (Blue Team)

* **Cel:** Inwentaryzacja zapomnianego serwera w centrum danych Wareville (`ECTO1-WEB`), sprawdzenie stanu systemu oraz analiza uruchomionych usług i skryptów.
* **Dane dostępowe (SSH):** `ssh mcskidy@MACHINE_IP` (hasło: `gh05t3d@ut`).

### Kluczowe komendy Linuxa
* **Nawigacja i pliki:**
  * `pwd` – wyświetla aktualną ścieżkę (*Print Working Directory*).
  * `ls` – listuje zawartość katalogu (`ls -l` szczegóły, `ls -a` ukryte pliki).
  * `cd <ścieżka>` – zmiana katalogu (domyślne pliki serwera WWW Apache znajdują się w `/var/www/`).
  * `cat <plik>` – wyświetla całą zawartość pliku w terminalu.
  * `less` – pozwala przewijać długie wyjście (wyjście klawiszem `q`).
  * `|` (*pipe*) – przekierowuje wynik jednej komendy na wejście kolejnej (np. `cat call-ecto1.sh | less`).
* **Informacje o systemie i zasobach:**
  * `whoami` – pokazuje aktualnie zalogowanego użytkownika.
  * `hostname` – wyświetla nazwę maszyny w sieci.
  * `uptime -p` – czas działania systemu od ostatniego uruchomienia w czytelnej formie.
  * `lsb_release -a` – informacje o wersji dystrybucji Linuxa (tutaj: Ubuntu 24.04.4 LTS).
  * `free -h` – zużycie pamięci RAM w czytelnych jednostkach (*human-readable*).
  * `df -h` – zajętość miejsca na dyskach.
* **Usługi i skrypty:**
  * `systemctl status <usługa>` – sprawdza status usługi w tle (np. `apache2`).
  * **Skrypty Bash (`.sh`)** – pliki tekstowe z ciągiem poleceń posiadające uprawnienia do wykonywania.

### Zanotowane tropy i odpowiedzi z pokoju
* **Zbadana maszyna:** `ECTO1-WEB` (stary projekt McSkidy działający bez przerwy od ponad roku, zajętość dysku 88%, aktywny serwer `apache2`).
* **Przeanalizowany skrypt:** `/var/www/ecto1/call-ecto1.sh` (skrypt CLI/CGI dopasowujący odpowiedzi po słowach kluczowych).
* **Zdobyta flaga (Q&A):**
  * Sekret ukryty w pliku skryptu `call-ecto1.sh`: `THM{m3rry_chr1stm4s_mcsk1dy}`
