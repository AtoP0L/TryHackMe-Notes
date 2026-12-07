# 🎄 Advent of Cyber 2026 – Day 5

## Wywiad jawnoźródłowy – OSINT (Red Team / Blue Team)

* **Cel:** Zrozumienie, jak atakujący zbierają publicznie dostępne informacje o celach (OSINT), aby przygotować wysoce spersonalizowany phishing bez łamania zabezpieczeń.
* **Użyte narzędzia:**
  * **Przeglądarka WWW** – analiza publicznych zakładek (*Our Team*) oraz pliku `robots.txt`.
  * **`exiftool`** – narzędzie konsolowe do odczytywania ukrytych metadanych z plików (np. `exiftool plik.pdf`).
  * **Sherlock / WhatsMyName** – narzędzia OSINT do masowego wyszukiwania kont powiązanych z jedną nazwą użytkownika (*username*) w wielu serwisach.

### Kluczowe informacje i pojęcia
* **OSINT (Open Source Intelligence):**
  * Zbieranie ogólnodostępnych informacji z otwartych źródeł – bez włamań, łamania haseł i pozostawiania śladów.
  * Zakładki typu *Our Team* ujawniają imiona, stanowiska oraz schemat firmowych adresów e-mail (np. `imie.nazwisko@gazette.thm`).
* **Plik `robots.txt`:**
  * Publiczny plik w katalogu głównym strony, informujący wyszukiwarki, jakich ścieżek nie indeksować (dyrektywa `Disallow:`).
  * Nie blokuje dostępu do podstron – często wskazuje atakującym niepodlinkowane, „ukryte” zasoby.
* **Metadane plików:**
  * Ukryte informacje zapisywane automatycznie wewnątrz dokumentów i zdjęć (program tworzący, data, model aparatu, współrzędne GPS, nazwa konta autora).
  * Należy je usuwać przed opublikowaniem pliku w sieci.
* **Powtarzalność nazw użytkowników (*Username reuse*):**
  * Używanie tego samego nicku w pracy i prywatnie pozwala powiązać techniczny login z prawdziwą tożsamością i biogramem danej osoby.

### Zanotowane tropy i odpowiedzi z pokoju
* **Przeanalizowany plik:** `WarevilleGazetteAnnualReport2025.pdf` (znaleziony dzięki ścieżce z `robots.txt`).
* **Odpowiedzi do zadań (Q&A):**
  * Plik informujący wyszukiwarki, które strony pominąć: `robots.txt`
  * Nazwa użytkownika zapisana w metadanych raportu: `jfrostwood`
  * Pracownik redakcji Gazette, do którego należy ten login: `Jamie Frostwood`
