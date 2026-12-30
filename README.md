# 🖥️ BrowserOS

> Minimalistyczny system operacyjny oraz środowisko graficzne (Web Desktop + Terminal + TUI) działające w całości w **jednym pliku HTML**, bez zewnętrznych zależności, bez backendu i z **0% telemetrii**.

![HTML5](https://img.shields.io/badge/Single%20File-HTML%20%2F%20CSS%20%2F%20JS-58a6ff?style=flat-square)
![Version](https://img.shields.io/badge/wersja-v3.4-3fb950?style=flat-square)
![Telemetry](https://img.shields.io/badge/telemetria-0%25-brightgreen?style=flat-square)



---

## ✨ Główne możliwości

* **Jeden plik `index.html`** — uruchamiasz lokalnie z dysku lub przez GitHub Pages, bez `npm`, bez budowania i bez instalacji.
* **Wirtualny System Plików (`VFS`)** — dane zapisywane lokalnie w `localStorage` i współdzielone na żywo między Terminalem, Pulpitem i Eksploratorem plików.
* **Kopie zapasowe JSON** — pełny eksport i import zawartości `VFS` do pliku `.json` (`exportfs` / `importfs` lub z Menu Start).
* **Menadżer Okien (`WebWM`)** — przeciąganie okien, zmiana rozmiaru, minimalizacja na pasek zadań, maksymalizacja, Menu Start, menu pod prawym przyciskiem myszy na pulpicie oraz zegar z datą i dniem tygodnia.
* **Powłoka `bsh`** — obsługa potoków (`|`), przekierowań (`>`, `>>`), łączenia poleceń (`&&`, `;`), masek (`*`, `?`), zmiennych środowiskowych (`export`), historii (`↑`/`↓`) i autouzupełniania (`Tab`).
* Automatyczne zmienianie języka na Angielski jeśli przeglądarka nie ma ustwionego języka polskiego // Automatically switch the language to English if the browser is not set to Polish.

---

## 🪟 Aplikacje okienkowe (GUI)

| Aplikacja | Komenda CLI | Opis |
| :--- | :--- | :--- |
| 💻 **Terminal** | — | Wiele niezależnych okien terminala naraz, tryb *Alternate Screen* ze stosem aplikacji TUI |
| 🧭 **Przeglądarka** | `browser [url]` / `www` | Pasek adresu, historia, zakładki, podgląd lokalnych stron `vfs://...` (np. `demo.html`) |
| 📁 **Eksplorator plików** | `files [ścieżka]` | Przeglądanie, tworzenie i usuwanie plików/folderów, szybki eksport VFS do JSON |
| 📝 **Edytor tekstu** | `notepad [plik]` | Edytor z obsługą `Ctrl+S`, wcięć `Tab` i licznikiem linii/kolumn |
| 🧮 **Kalkulator** | `calc` | Obsługa myszką oraz z klawiatury (`Enter`, `Backspace`, `Esc`) |
| 🌐 **WebSSH** | `ssh` / `webssh` | Launcher webowych konsol SSH (m.in. **SSHDock**, `ssheasy.com`, własny `ttyd`) |
| 🎨 **Tapety i wygląd** | `wallpaper [id]` | 6 motywów wbudowanych + wgrywanie własnych obrazków z dysku (Drag & Drop) z regulacją przyciemnienia |
| 🐧 **System i twórcy** | `system` / `sysinfo` | Informacje o systemie, porównanie z *Micro$$hit Windoze 11* oraz tryb **BSOD** |

---

## ⌨️ Narzędzia konsolowe (TUI) i sieciowe

* **`btop`** — pseudo-okienkowy monitor zasobów na żywo (wykresy `CPU/JS`, zajętość `VFS`, statystyki sieci z `curl`/`dig` oraz lista otwartych okien jako procesów z możliwością ich zamknięcia klawiszem `k` lub `Del`).
* **`mc`** — dwupanelowy Midnight Commander spięty z `VFS` (`Tab` zmienia panel, `F3` podgląd w `less`, `F4` edycja w `nano`, `F5` kopiowanie, `F6` przenoszenie, `F7` nowy folder, `F8` usuwanie).
* **`nano` / `edit`** — pełnoekranowy edytor tekstu w terminalu (`^O`/`^S` zapis, `^X` wyjście z potwierdzeniem zmian).
* **`less`** — przeglądarka długich plików i wyników z potoków (`/` wyszukiwanie, `n` następny wynik, `g`/`G` góra/dół).
* **`jless`** — interaktywne, zwijane drzewko JSON w terminalu.
* **`watch`** — odświeżanie dowolnej komendy w pętli (`watch -n 2 curl -s api.ipify.org`).
* **`curl`** — zapytania HTTP/REST przez `fetch()` (`-X`, `-H`, `-d`, `-i`, `-I`, `-o`, `-s`, obsługa `vfs://`).
* **`dig`** — prawdziwe zapytania DNS przez *DNS-over-HTTPS* (`A`, `AAAA`, `MX`, `TXT`, `NS`, `CNAME`, `SOA`, `PTR`).

---

## 🚀 Uruchomienie i przykłady

1. Pobierz plik `index.html` i otwórz go w dowolnej nowoczesnej przeglądarce (Chrome, Firefox, Edge).
2. Wypróbuj w Terminalu:

```bash
neofetch
btop
mc
curl -s api.github.com/users/JanuszSpiewa | jless
dig MX gmail.com
watch -n 2 curl -s api.ipify.org
exportfs
```

> **Wskazówka:** Aby zaktualizować domyślne ikony na pulpicie po podmianie wersji pliku HTML, wpisz w Terminalu `resetfs` lub wybierz **Start → Resetuj system plików**.
>
> Zobacz na żywo 
 [BrowserOS](https://januszspiewa.github.io/BrowserOS/)
>
> ## 📸 Zrzuty ekranu — BrowserOS v3.4

![Menu Start](./screeny/BrowserOS-v3.4-menu-start.png)

![Terminal](./screeny/BrowserOS-v3.4-terminal.png)

![Terminal – help](./screeny/BrowserOS-v3.4-terminal-polecenie-help.png)

![Edytor tekstu](./screeny/BrowserOS-v3.4-edytor-tekstu.png)

![Kalkulator i informacje o systemie](./screeny/BrowserOS-v3.4-kalkulator-i-informacje-o-systemie.png)

![Resetowanie systemu plików](./screeny/BrowserOS-v3.4-menu-start-opcja-resetuj-system-plikow.png)

---

## 👥 Twórcy i inspiracja

* **Pomysłodawca & Architekt:** [JanuszSpiewa](https://github.com/JanuszSpiewa/)
* **Inspiracja:** [DopeOS](https://os.allar.lol)
* **Licencja duchowa:** *Wolne od Micro$$hitu i telemetrii.*
