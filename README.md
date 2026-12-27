<div align="center">

# HCP STUDIO

**SANCTUARIUM CINEMATIS · VERSION 2.1.0**  
*(ehemals High Cinema Player)*

<br />

<a href="https://github.com/kevinkisters-del/HCP-Releases/releases/latest">
  <img src="https://img.shields.io/badge/Download-v2.1.0-D4AF37?style=for-the-badge&labelColor=07090F" alt="Download v2.1.0" />
</a>
<a href="https://high-cinema-player-hcp.pages.dev">
  <img src="https://img.shields.io/badge/Website-HCP%20Studio-F3D078?style=for-the-badge&labelColor=0D111C" alt="Website" />
</a>
<img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--Bit)-1D4ED8?style=for-the-badge&labelColor=07090F" alt="Windows 10 und 11 64-Bit" />
<img src="https://img.shields.io/badge/Betrieb-100%25%20Lokal%20%26%20Offline-22C55E?style=for-the-badge&labelColor=07090F" alt="100 Prozent Lokal und Offline" />

<br />

<img src="https://img.shields.io/badge/1%20·%20Standard-Kino%20Minimal-DD1214?style=flat-square&labelColor=0D111C" alt="Standard" />
<img src="https://img.shields.io/badge/2%20·%20Enhanced-RTX%20%2F%205.1%20Radar-1D4ED8?style=flat-square&labelColor=0D111C" alt="Enhanced" />
<img src="https://img.shields.io/badge/3%20·%20Festival-Dual%20Deck%20%26%20DCP-D4A13B?style=flat-square&labelColor=0D111C" alt="Festival" />
<br />
<img src="https://img.shields.io/badge/4%20·%20Schmiede-Schnitt%20%26%20Tresor-EA580C?style=flat-square&labelColor=0D111C" alt="Schmiede" />
<img src="https://img.shields.io/badge/5%20·%20Gef%C3%A4hrten-P2P%20Watch%20Together-0284C7?style=flat-square&labelColor=0D111C" alt="Gefährten" />
<img src="https://img.shields.io/badge/6%20·%20Iris%20(Neu)-Multi--Track%20%26%20RTMP%2FSRT-9333EA?style=flat-square&labelColor=0D111C" alt="Iris" />

<br />

**Native Windows-Medien-Suite auf Basis von C++20 und Qt 6.**  
Heimkino-Wiedergabe, technische Analyse, Live-Veranstaltungsregie, Videoschnitt, synchrones P2P-Kino sowie Multi-Track-Aufnahme und Livestreaming in einer einzigen Anwendung. Kostenlos, werbefrei, ohne Benutzerkonto und ohne Tracking.

[Entstehung](#zum-hintergrund-entstehung-und-motivation) · [6 Arbeitsmodi](#die-sechs-arbeitsmodi-im-überblick) · [Anwendungen](#konkrete-anwendungsbeispiele) · [Architektur](#architektur-und-datenfluss) · [Download und Installation](#installation-und-integritätsprüfung-v210) · [Lizenzen](#datenschutz-urheberrecht-und-open-source-lizenzen)

</div>

---

## Zum Hintergrund: Entstehung und Motivation

Die erste Idee zu HCP Studio entstand aus der praktischen Arbeit im Technikteam beim Kurzfilmfestival Düsseldorf an der HHU. Bei öffentlichen Filmvorführungen stoßen klassische Mediaplayer häufig an konkrete Grenzen: Bedienelemente oder Mauszeiger erscheinen versehentlich auf der Leinwand, Lautstärkesprünge zwischen einzelnen Beiträgen stören den Ablauf, oder professionelle Formate wie unverschlüsselte DCP-Ordner lassen sich nicht direkt in eine gemeinsame Warteschleife einbinden.

Ursprünglich als zuverlässige Alternative zu VLC geplant, lag der Fokus zunächst auf drei Kernanforderungen:

1. **Verlässlicher Vorführbetrieb:** Einfache Erstellung von Programm-Warteschleifen, saubere Zweitbildschirm-Projektion ohne sichtbare Benutzeroberfläche und klare Trennung zwischen Regiemonitor und Leinwand.
2. **Hohe Formatkompatibilität:** Hardwarebeschleunigte Wiedergabe aktueller 4K-Inhalte, HDR10, Mehrkanalton und DCP-Pakete ebenso wie klassischer Archivformate.
3. **Integrierte Technikprüfung:** Ein eigener Testbereich, um vor Veranstaltungsbeginn oder im Heimkino Bild, HDR und Mehrkanal-Tonanlagen gezielt überprüfen zu können.

Aus dieser ersten Version des High Cinema Players entwickelte sich schrittweise eine umfassende Medien-Suite. Mit Version 2.0.0 kamen die integrierte Schnitt- und Konvertierungsumgebung (Schmiede des Hephaistos) sowie der synchrone Watch-Together-Modus (Gefährten) hinzu. Mit Version 2.1.0 wird die Suite um das sechste Modul (Iris) für Multi-Track-Aufnahmen und Livestreaming erweitert.

> **Hinweis zur Entwicklung:** HCP Studio ist ein privates, nicht-kommerzielles Projekt von **Caleb K. Kisters**. Bei der Konzeption, technischen Architektur und Umsetzung wurde künstliche Intelligenz (Google Gemini) unterstützend eingesetzt. Gestaltung, Integration, Prüfung und Gesamtverantwortung liegen vollständig beim Autor.

---

## Die sechs Arbeitsmodi im Überblick

Alle sechs Modi sind direkt über farbcodierte Schaltflächen in der oberen Menüleiste erreichbar und lassen sich je nach Aufgabe ohne Programmwechsel umschalten.

| Modus | Schwerpunkt | Typischer Einsatz |
| :--- | :--- | :--- |
| **1. Standard** | Minimalistische Kino-Wiedergabe | Schnelles Abspielen im Alltag und ablenkungsfreies Heimkino |
| **2. Enhanced** | 5-Fenster-Analyse und GPU-Aufwertung | Technische Kontrolle, RTX-Upscaling, 5.1-Radar und Farbmessung |
| **3. Festival-Regie** | Dual-Deck-Vorführpult und Projektion | Filmfestivals, Vorträge, DCP-Vorführungen und Live-Moderation |
| **4. Schmiede** | Schnitt, LGPL-Konverter und Tresor | Schnelles Trimmen, GPU-Umwandlung und verschlüsselte Weitergabe |
| **5. Gefährten** | Synchrones P2P-Kino (Watch Together) | Gemeinsame Filmabende über Distanz ohne Cloud-Upload |
| **6. Iris (Neu in v2.1)** | Multi-Track-Aufnahme und Livestreaming | Gameplay, Webcam-PiP, ISO-Sessions für den Schnitt und RTMP/SRT |

### 1. Standard (Kino-Minimalansicht)
Der Standard-Modus konzentriert sich vollständig auf das Bild. Eine transparente Steuerleiste schwebt am unteren Bildrand und blendet sich bei Inaktivität sanft aus. Die 70-mm-Filmrollen-Zeitleiste bietet Kapitelmarker sowie ein Live-Vorschaufenster beim Überfahren mit der Maus. Über das Schnell-Zoom-Popup lassen sich Seitenverhältnisse und Pan-and-Scan stufenlos anpassen.

### 2. Enhanced (Analyse, RTX und Mehrkanal-Radar)
Vier frei verschiebbare Docks umrahmen die Videobühne mit Hub, Kontrollpanel, Live-Telemetrie sowie Ton- und Spurverwaltung. Zu den zentralen Werkzeugen zählen NVIDIA RTX Super Resolution und Auto-HDR (mit kurzem Vorlauf für einen flüssigen Start), ein Echtzeit-WASAPI-Lautsprecher-Radar (bis 5.1 und 7.1), eine Prisma-Audio-Wellenform sowie eine Farb-Pipette zum direkten Auslesen von HEX-, RGB- und Rec.709-Werten aus dem laufenden Bild.

### 3. Festival-Regie (Dual-Deck-Crossfade, DCP und Projektion)
Dieser Modus ist auf einen störungsfreien Live-Betrieb ausgelegt. Videos, Bilder, Audiodateien, unverschlüsselte DCP-Ordner und Blenden werden in einer Projektdatei (`.hcpfest`) organisiert.

* **Dual-Deck-Crossfade (Deck A und Deck B):** Lädt den nachfolgenden Clip im Hintergrund vor und ermöglicht weiche Equal-Power-Audio-Überblendungen sowie Video-Dissolves.
* **Saubere Leinwand-Ausgabe:** Das Vollbild läuft ohne Menüs oder Mauszeiger auf dem Beamer oder Zweitbildschirm, während im Hauptfenster ein verzögerungsfreies DWM-Kontrollbild angezeigt wird.
* **Live-Sicherheit:** Animierte Titel-Bauchbinden (Lower Third), individuelle Ziel-Lautstärke pro Beitrag, Live-Mikrofon mit automatischem Auto-Ducking auf 20 Prozent, Safe-Lock gegen Fehlbedienung und eine sofortige Notfall-Schwarz-Funktion.

### 4. Schmiede des Hephaistos (Schnitt, Konverter und Passwort-Tresor)
Die Schmiede stellt einen eigenständigen Arbeitsbereich für schnelles Trimmen und Konvertieren bereit. Mit einer RAM-Cache-Vorschau lassen sich In- und Out-Punkte direkt per Tastatur (`I` und `O`) setzen. Der Export nutzt ausschließlich LGPL-konforme Hardware- und Software-Encoder (NVIDIA NVENC, AMD AMF, Intel QSV, Windows Media Foundation, OpenH264 und SVT-AV1). Zusätzlich können Mediendateien lokal im passwortgeschützten Format `.hcpenc` verschlüsselt und direkt in HCP Studio wiedergegeben werden.

### 5. Gefährten (Watch Together über DTLS-P2P)
Gefährten verbindet HCP-Studio-Instanzen direkt über DTLS-verschlüsselte Peer-to-Peer-Verbindungen (`libdatachannel`), ohne Medien auf fremde Server hochzuladen. Der Beitritt erfolgt über generierte `hcp://watch/`-Links.

* **Modus A (Local-Sync):** Wenn alle Beteiligten dieselbe Datei lokal besitzen, werden ausschließlich Zeitstempel, Play/Pause-Signale und Drift-Korrekturen synchronisiert (volle lokale 4K- und Surround-Qualität ohne Upload-Last).
* **Modus B (Direktstream):** Besitzt nur der Host die Datei, überträgt HCP Studio den Stream direkt verschlüsselt über den Hardware-Encoder an die verbundenen Teilnehmer.

### 6. Iris (Aufnahme- und Livestream-Studio, neu in v2.1.0)
Iris erweitert HCP Studio um eine integrierte Produktionsumgebung für Bildschirmaufnahmen, Gameplay, Webcams und Livestreams auf Basis eines gemeinsamen Master-Takts.

* **Parallele Videoquellen:** Monitore über DXGI Desktop Duplication (mit automatischem WGC-Fallback), einzelne Spiele oder Fenster über Windows.Graphics.Capture sowie USB-Webcams über MediaFoundation (inklusive abgerundetem PiP mit Goldrahmen und Spiegelung).
* **Schnittfreundliche Aufnahmelayouts:** Wahlweise als **ISO-Session** (`00_Master.mkv` zusammen mit getrennten, unveränderten Rohdateien wie `01_Gameplay.mkv` und `02_Webcam.mkv` für Adobe Premiere Pro oder DaVinci Resolve), als **Multi-Track-MKV** (alle Video- und Tonspuren in einer absturzsicheren Datei) oder als einzelne Master-Datei.
* **Multi-Track-WASAPI-Audio-Mixer:** Zeichnet System- und Gameplay-Ton (WASAPI Loopback) sowie Mikrofon gleichzeitig mit Live-Stereo-Pegelmetern, Auto-Ducking und flexiblem Spur-Routing (Spur 1 Master-Mix, Spur 2 System, Spur 3 Mikrofon) auf.
* **RTMP, RTMPS und SRT:** Direktes Livestreaming (beispielsweise zu Twitch, YouTube Live oder lokalen SRT-Empfängern) mit Auto-Reconnect, wahlweise eigenständig oder parallel zur lokalen Aufnahme.
* **Globale Hotkeys und Übergabe:** Systemweite Windows-Hotkeys (Standard: `Strg+Umschalt+F8` bis `F11`) funktionieren auch in Vollbild-Spielen. Fertige Aufnahmen lassen sich per Klick direkt im Player prüfen oder in der Schmiede zuschneiden.

---

## Konkrete Anwendungsbeispiele

1. **Multi-Monitor-Heimkino:** Der Film läuft randlos im Vollbild auf einem 4K-Fernseher oder Beamer (Display 2), während auf dem Hauptmonitor (Display 1) Tonspuren, Untertitel, Synchronisation und Hardware-Helligkeit (DDC/CI) gesteuert werden. Ungenutzte Monitore lassen sich per Klick tiefschwarz schalten (Blackout).
2. **Parallele Multi-Screen-Bespielung (bis zu 4 Displays):** Gleichzeitige Nutzung von Regiemonitor, Hauptleinwand, synchroner Spiegelung auf zusätzlichen Displays sowie einem unabhängigen zweiten Videokanal (beispielsweise für ein stummes Pausenlogo oder einen Programmhinweis in Dauerschleife).
3. **Filmfestivals und Vortragsreihen:** Vorab geplante Programmabläufe mit DCPs, Trailern, weichen Dual-Deck-Übergängen, automatischen Titel-Bauchbinden und moderierten Pausen inklusive Mikrofon-Ducking.
4. **Content Creation und Gameplay-Schnitt:** Synchrone ISO-Aufnahme von Spiel, Webcam und drei getrennten Tonspuren über Iris sowie direktes Trimmen von Highlights in der Schmiede.
5. **Livestreaming und Stream-Deck-Integration:** Paralleles Streaming über Iris oder Nutzung von HCP Studio als sauberer Zuspieler für OBS (Vollbild oder eingebettet über `--wid`), kombiniert mit lokaler Fernsteuerung über die JSON-RPC-API.
6. **Studium, Schnittabnahme und Technik-Kalibrierung:** Einzelbild-Navigation (`,` und `.`), A-B-Wiederholschleifen, dauerhafte Lesezeichen, Farb-Pipette und der integrierte Technik-Testraum (Taste `T`) für Lautsprecherkonfigurationen bis 12.1.2 und HDR-Prüfbilder.

---

## Architektur und Datenfluss

Das folgende Diagramm zeigt, wie die sechs Arbeitsmodi von HCP Studio auf die gemeinsamen nativen Windows-Engines und lokalen Schnittstellen zugreifen.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#07090F", "primaryColor": "#121726", "primaryTextColor": "#F4F6FA", "primaryBorderColor": "#D4AF37", "lineColor": "#D4AF37", "secondaryColor": "#0D111C", "tertiaryColor": "#1A132B"}}}%%
flowchart TB
    UI["HCP Studio v2.1.0 (Qt 6 / C++20)"]

    subgraph MODI["Sechs spezialisierte Arbeitsmodi"]
        M1["Standard<br/>Kino-Minimal"]
        M2["Enhanced<br/>RTX / HDR / 5.1-Radar"]
        M3["Festival-Regie<br/>Dual-Deck / DCP"]
        M4["Schmiede<br/>Schnitt / Tresor"]
        M5["Gefährten<br/>P2P Watch Together"]
        M6["Iris (Neu)<br/>Multi-Track / Stream"]
    end

    subgraph ENGINE["Native Engines und LGPL / MPL-2.0 Kern"]
        E1["libmpv (LGPL)<br/>D3D11VA / HDR / DCP"]
        E2["FFmpeg (LGPL)<br/>NVENC / AMF / QSV / swscale"]
        E3["libdatachannel (MPL-2.0)<br/>DTLS 1.3 P2P"]
        E4["Windows Capture & Audio<br/>DXGI / WGC / MF / WASAPI"]
    end

    IPC["Lokale IPC-API (Opt-in)<br/>Named Pipe & 127.0.0.1:47210<br/>Windows SMTC (Offline)"]

    UI --> MODI
    M1 & M2 & M3 --> E1
    M4 --> E2
    M5 --> E3
    M6 --> E4 & E2
    UI <--> IPC

    style M1 fill:#2A0B0D,stroke:#DD1214,color:#FCA5A5
    style M2 fill:#0D1A3A,stroke:#1D4ED8,color:#93C5FD
    style M3 fill:#29200C,stroke:#D4A13B,color:#F3CC70
    style M4 fill:#2E150A,stroke:#EA580C,color:#FDBA74
    style M5 fill:#092133,stroke:#0284C7,color:#7DD3FC
    style M6 fill:#221036,stroke:#9333EA,color:#E9D5FF
