# 🎄 Advent of Cyber 2026 – Day 14

## Analiza złośliwego oprogramowania typu Info Stealer i ochrona poświadczeń (Malware Analysis / Blue Team)

* **Cel:** Przeanalizowanie działania złośliwego oprogramowania typu *Info Stealer* pozostawionego przez **The GET Bandits** w bezpiecznym środowisku testowym, wyodrębnienie haseł zapisanych w przeglądarkach mieszkańców Wareville oraz przetestowanie skuteczności ochrony za pomocą menedżera haseł.
* **Użyte narzędzia:**
  * **Lab Machine (Linux Terminal)** – odizolowana maszyna wirtualna z poddanymi kwarantannie plikami w katalogu `~/recovered-tool`.
  * **Symulator Info Stealera (`peek-passwords.sh` / `peek-passwords.py`)** – bezpieczny skrypt demonstrujący odczyt i deszyfrowanie haseł z magazynu przeglądarki oraz próbę dostępu do sejfu menedżera haseł.
* **Kluczowe informacje:**
  * **Rodzaje złośliwego oprogramowania (*Malware* – *Malicious Software*):**
    * **Virus / Worm** – złośliwy kod rozprzestrzeniający się po uruchomieniu pliku lub automatycznie przez sieć.
    * **Trojan** – program podszywający się pod bezpieczne oprogramowanie (np. pirackie wersje płatnych aplikacji, fałszywe instalatory).
    * **Ransomware** – oprogramowanie szyfrujące pliki i żądające okupu.
    * **Spyware / Info Stealer** – program działający po cichu w tle, wykradający dane i poświadczenia z przeglądarki.
  * **Dlaczego hasła w przeglądarce są łatwym celem:**
    * Przeglądarki szyfrują zapisane dane logowania (np. w bazie *Login Data*), ale klucz deszyfrujący znajduje się na tym samym komputerze w kontekście tego samego użytkownika.
    * Uruchomienie `./peek-passwords.sh` w kontekście zalogowanego użytkownika pozwala natychmiast odszyfrować wszystkie zapisane loginy i hasła do postaci jawnego tekstu (*plain text*).
  * **Metody obrony (*Mitigations*):**
    * **Menedżer haseł (*Password Manager*)** – próba odczytu sejfu (`./peek-passwords.sh --target vault`) kończy się niepowodzeniem (`Nothing`), ponieważ baza jest zaszyfrowana hasłem głównym (*master password*), które nie jest przechowywane na dysku.
    * **Uwierzytelnianie wieloskładnikowe (*Multi-Factor Authentication – MFA*)** – dodatkowy krok weryfikacji chroniący konto nawet w przypadku wycieku hasła.
    * **Higiena pobierania plików** – unikanie nieoficjalnych źródeł, cracków oraz podejrzanych załączników i reklam.
* **Zanotowane tropy:**
  * Lokalizacja poddanego kwarantannie narzędzia: `~/recovered-tool` (`peek-passwords.sh`, `peek-passwords.py`).
  * Badany zasób: baza haseł przeglądarek mieszkańców Wareville oraz sejf menedżera haseł użytkownika *Van Freezy*.
  * Zdobyta flaga: `THM{y0ur_br0ws3r_sp1lls_secr3ts}`.
