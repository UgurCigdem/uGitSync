<p align="center">
  <img src="src-tauri/icons/128x128.png" alt="uGitSync" width="100">
</p>

<h1 align="center">uGitSync</h1>

<p align="center">
  Hält Ihre Projektordner automatisch mit Git synchron — im Hintergrund, ohne dass etwas verloren geht.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lizenz-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-unterst%C3%BCtzt-lightgrey.svg" alt="Platform">
</p>

---

## Was macht dieses Projekt?

Sie arbeiten an Dokumenten, Notizen oder Code in einem Ordner — und möchten, dass alles automatisch in Git gesichert wird, ohne jedes Mal `git add`, `git commit` und `git push` zu tippen.

uGitSync übernimmt das für Sie. Die App überwacht Ihre Ordner, wartet bis Sie beim Arbeiten kurz pausieren, und committet, mergt und pusht die Änderungen dann von selbst — ganz still im Hintergrund mit einem Tray-Icon.

- Ordner hinzufügen — fertig.
- **Es geht nie eine Änderung verloren.** Vor jedem Sync wird ein Snapshot-Branch angelegt.
- Konflikte stoppen den Vorgang und melden sich bei Ihnen, statt etwas zu überschreiben.

<p align="center">
  <img src="screenshots/repos-tab.png" alt="uGitSync — Repos-Übersicht" width="700">
</p>

---

## Ihre Vorteile

<table>
<tr>
<td width="80" align="center"><h1>&#128274;</h1></td>
<td>
<strong>Nichts geht verloren</strong><br>
Vor jedem automatischen Sync wird ein Snapshot-Branch angelegt. Selbst wenn etwas schiefläuft, sind Ihre alten Versionen jederzeit wiederherstellbar.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#9888;&#65039;</h1></td>
<td>
<strong>Konflikte werden erkannt</strong><br>
Sobald ein Konflikt auftritt, stoppt uGitSync den Sync und zeigt ihn im Konflikte-Tab an. Sie entscheiden, ob Ihre lokale Version, die Remote-Version oder eine manuelle Lösung gewinnt — nichts wird stillschweigend überschrieben.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#127881;</h1></td>
<td>
<strong>Einfach im Hintergrund</strong><br>
Die App lebt im Tray. Sie arbeiten normal weiter — uGitSync wartet, bis Sie zwei Minuten nichts geändert haben, und syncht dann automatisch. Kein Eingriff nötig.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#128640;</h1></td>
<td>
<strong>Auch Remote-Änderungen</strong><br>
Alle 5 Minuten (konfigurierbar) prüft uGitSync den Remote auf neue Commits und holt sie automatisch. So bleiben mehrere Rechner ohne manuelles Eingreifen synchron.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#128279;</h1></td>
<td>
<strong>Mehrere Ordner gleichzeitig</strong><br>
Beliebig viele Repos parallel überwachen — jeder Ordner mit eigenem Status, Branch und Verlauf. Per Klick pausieren oder weitersyncen.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#128187;</h1></td>
<td>
<strong>Windows, Linux, macOS</strong><br>
Eine Tauri-basierte Desktop-App für alle drei Plattformen — native Performance, ohne Browser-Overhead.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#128229;</h1></td>
<td>
<strong>Selbst-Update</strong><br>
Eine neue Version ist da? Ein Klick auf den grünen Pfeil in der Titelleiste reicht — uGitSync lädt das Update von GitHub, prüft den SHA256-Hash und installiert es automatisch.
</td>
</tr>
<tr>
<td width="80" align="center"><h1>&#127968;</h1></td>
<td>
<strong>100% lokal &amp; kostenlos</strong><br>
Kein Cloud-Dienst, kein Abo, kein API-Key. Ihre Repos sprechen direkt mit Ihrem eigenen Git-Server (GitHub, GitLab, Bitbucket, eigener Server).
</td>
</tr>
</table>

### uGitSync vs. die Alternativen

|  | uGitSync | Manuelles Git | Cloud-Sync (Dropbox &amp; Co.) |
|--|----------|---------------|------------------------------|
| Automatischer Sync | **Ja, im Hintergrund** | Nein — manuell tippen | Ja |
| Versionierung | **Vollständig (Git)** | Vollständig (Git) | Nur einfache Versionen |
| Snapshot vor Sync | **Ja, immer** | Nein | Nein |
| Konflikt-Erkennung | **Ja, stoppt automatisch** | Manuell beim Pull | Stilles Überschreiben |
| Datenschutz | **Ihr eigener Git-Server** | Ihr eigener Git-Server | Fremde Server |
| Preis | **Kostenlos** | Kostenlos | Oft Abo |

---

## So sieht es aus

<p align="center">
  <img src="screenshots/repos-tab.png" alt="Repos-Übersicht" width="700"><br>
  <em>Repos-Tab — alle überwachten Ordner auf einen Blick</em>
</p>

<p align="center">
  <img src="screenshots/konflikte-tab.png" alt="Konflikte-Tab" width="700"><br>
  <em>Konflikte-Tab — bei einem Merge-Konflikt erscheinen hier die betroffenen Dateien</em>
</p>

<p align="center">
  <img src="screenshots/verlauf-tab.png" alt="Verlauf-Tab" width="700"><br>
  <em>Verlauf-Tab — alle Sync-Ereignisse pro Repo mit Zeitstempel</em>
</p>

<p align="center">
  <img src="screenshots/einstellungen-tab.png" alt="Einstellungen" width="700"><br>
  <em>Einstellungen — Idle-Timer, Remote-Intervall, Autostart</em>
</p>

<p align="center">
  <img src="screenshots/tray-menue.png" alt="Tray-Menü" width="300"><br>
  <em>Tray-Menü — Jetzt synchronisieren, Alle pausieren, Einstellungen, Beenden</em>
</p>

---

## Download &amp; Installation

| Plattform | Download |
|-----------|----------|
| **Windows x64** | [Setup herunterladen](https://github.com/UgurCigdem/uGitSync/releases/latest) |
| **Windows ARM64** | [Setup herunterladen](https://github.com/UgurCigdem/uGitSync/releases/latest) |
| **Linux x64** | [Paket herunterladen](https://github.com/UgurCigdem/uGitSync/releases/latest) |
| **Linux ARM64** | [Paket herunterladen](https://github.com/UgurCigdem/uGitSync/releases/latest) |
| **macOS (Apple Silicon)** | [DMG herunterladen](https://github.com/UgurCigdem/uGitSync/releases/latest) |

- **Windows:** Setup-Datei herunterladen, starten, fertig. Keine zusätzliche Software nötig.
- **Linux:** `.deb` (Debian/Ubuntu) oder `.rpm` (Fedora/openSUSE) mit dem Paketmanager installieren — oder die `.AppImage`-Variante direkt ausführen.
- **macOS:** Das `.dmg` öffnen und uGitSync in den Programme-Ordner ziehen.

### Systemvoraussetzungen

|  | Voraussetzung |
|--|---------------|
| **Windows** | Windows 10 oder neuer (64-bit) — x64 oder ARM64 |
| **Linux** | Moderne 64-bit-Distribution (x64 oder ARM64), z. B. Ubuntu 20.04+, Debian 11+ oder Fedora 39+ |
| **macOS** | macOS 12 (Monterey) oder neuer |
| **Arbeitsspeicher** | 4 GB RAM empfohlen |
| **Speicherplatz** | ca. 400 MB frei |

---

## Benutzung

1. App starten — sie erscheint im Tray (rechts unten neben der Uhr).
2. Fenster über das Tray-Icon öffnen.
3. **Repos-Tab** → auf „Durchsuchen" klicken und einen Ordner auswählen (oder den Pfad direkt eingeben).
4. uGitSync überwacht den Ordner automatisch — sobald Sie zwei Minuten nichts ändern, läuft der Sync los.
5. Status, Verlauf und etwaige Konflikte sehen Sie jederzeit im Fenster.

> **Voraussetzung:** Der Ordner muss bereits ein Git-Repository sein und einen `origin`-Remote haben.

---

## Funktionen im Überblick

- **Datei-Überwachung** mit Idle-Timer (Standard: 2 Minuten)
- **Periodischer Remote-Fetch** (Standard: alle 5 Minuten)
- **Snapshot-Branch** vor jedem Sync — nichts geht verloren
- **Konflikt-Erkennung** mit drei Auflösungs-Strategien (lokal / Remote / manuell)
- **Verlauf-Journal** pro Repo mit allen Sync-Ereignissen
- **Autostart** bei Login (Windows-Registry, macOS LaunchAgent, Linux Autostart)
- **Tray-Icon** mit Pausieren-/Sync-Now-Menü
- **Eingebauter Self-Updater** mit SHA256-Verifizierung
- **Maximale Dateigröße** konfigurierbar (Standard: 100 MB), um versehentliches Einchecken großer Dateien zu verhindern

---

## Technologien

- **Tauri 2.0** — Desktop-App-Framework für Windows, Linux und macOS
- **Rust** — Backend / Core (Datei-Überwachung, Git-Engine, Sicherheits-Checks)
- **libgit2** (über `git2-rs`) — Git-Operationen ohne externes `git`-Binary
- **React + TypeScript** — Frontend-Oberfläche
- **TailwindCSS** — Styling und Theming (Hell/Dunkel/System)
- **notify** — Datei-Überwachung in Echtzeit
- **ureq + SHA-2** — Self-Updater mit Integritätsprüfung

---

## Lizenz

Copyright © 2026 Ugur Cigdem. Alle Rechte vorbehalten.

uGitSync ist proprietäre Freeware: kostenlos herunterladbar und nutzbar, darf aber nicht verändert oder weiterverteilt werden. Siehe [LICENSE](LICENSE) für die vollständigen Bedingungen.

---

<p align="center">
  <sub>Built by <a href="https://github.com/UgurCigdem">Ugur Cigdem</a></sub>
</p>
