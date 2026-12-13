<p align="center"><img src=".github/kinetra.png" width="92" alt="Kinetra AI"></p>
<h1 align="center">Kinetra AI</h1>
<p align="center">Chat und Coding mit lokalen KI-Modellen auf deinem Windows-PC.</p>

<p align="center">
  <a href="https://github.com/wrzelias16/kinetra-ai-release/releases/latest/download/Kinetra-AI-Setup.exe"><img src="https://img.shields.io/badge/Windows_x64-Kinetra_AI_herunterladen-2165df?style=for-the-badge" alt="Kinetra AI für Windows herunterladen"></a>
</p>

<p align="center"><a href="https://github.com/wrzelias16/kinetra-ai-release/releases/latest">Neueste Version</a> · <a href="#installation">Installation</a> · <a href="#funktionskarte">Funktionskarte</a> · <a href="#testen">Fehler melden</a></p>

**Du hast ThinkLoop AI schon installiert?** Öffne die App und wähle in der Updatekarte **Herunterladen**, danach **Installieren**. Du kannst auch direkt das [aktuelle Setup](https://github.com/wrzelias16/kinetra-ai-release/releases/latest/download/Kinetra-AI-Setup.exe) ausführen. Die App verwendet deine bisherigen Chats, Einstellungen und Modelle weiter. Eine Deinstallation ist nicht nötig.

![Startseite von Kinetra AI](.github/start.png)

## Neu in 0.3.0 Alpha

| Bereich | Was du ausprobieren kannst |
|---|---|
| Chat | Tippe `/` für Vorlagen. Exportiere eine Antwortfolge als HTML mit Formeln und Code. |
| Coding | Öffne einen Projektordner, prüfe Dateiänderungen und nutze das integrierte PowerShell-Terminal. |
| Tabs | Lass mehrere Chats offen. Beim nächsten Start findest du deine Tabs wieder. |
| Lokal | Vergleiche Modelle nach Größe, Speicherbedarf und Tempo. Sieh unter „Dieser PC“ nach, wie viel Speicher gerade frei ist. |
| Sprache | Wähle Deutsch, Englisch, Spanisch oder Französisch unter Einstellungen → Allgemein. |
| Einstieg | Nach der Freigabe kannst du direkt loslegen oder die Tour starten. Unter „Über Kinetra“ findest du die Neuigkeiten wieder. |

## Installation

1. Lade [Kinetra-AI-Setup.exe](https://github.com/wrzelias16/kinetra-ai-release/releases/latest/download/Kinetra-AI-Setup.exe) herunter. Die weiteren Setup-Dateien im Release sind Kopien für frühere Downloadlinks.
2. Installiere die App auf Windows 10 oder 11 (x64). Beim ersten Start gibst du Vor- und Nachnamen ein und wartest auf die Freigabe. Die App öffnet sich anschließend automatisch.
3. Unter **Einstellungen → Lokal → Laufzeit** kannst du die empfohlene Engine einrichten. Wähle dann unter **Entdecken** ein Modell mit der Anzeige „Passt“ und lade es herunter.
4. Öffne einen neuen Chat. Die Antworten berechnet dein PC. Für Coding wähle oben links **Coding** und öffne bei Bedarf einen Projektordner.

### Welches Modell passt?

**Passt** bedeutet, dass das Modell mit dem gewählten Kontext voraussichtlich in den vorgesehenen Speicher passt. **Ausgelagert** bedeutet, dass zusätzlich Arbeitsspeicher benötigt wird. Das kann die Antwort verlangsamen. Bei **Zu groß** wähle eine kleinere Variante. Die Downloadgröße und der Speicherbedarf beim Rechnen sind unterschiedliche Werte.

![Modellkatalog mit beispielhaften Größen und Geschwindigkeiten](.github/modelle.png)

Die Werte im Bild sind Beispiele. Tilden markieren Schätzungen. Auf einem PC ohne separate Grafikkarte empfiehlt sich für den Einstieg ein kleines Modell.

## Funktionskarte

[![Kinetra AI 0.3.0 mit 74 verfügbaren Einträgen und sechs Beispielen außerhalb der Alpha](.github/status.svg)](.github/status.svg)

Jede Kachel steht für einen aufgeführten Funktionsaspekt. Die Flächen zeigen den Umfang der Liste. Die sechs grauen Einträge sind in dieser Alpha nicht freigeschaltet. Für die nächste Version ist damit kein Termin zugesagt.

<details>
<summary>Bereiche und Verfügbarkeit als Text</summary>

| Bereich | Einträge | Beispiele |
|---|---:|---|
| Lokale Modelle | 20 | GGUF, Hugging Face, Kontext, Grafikspeicher, CUDA, Vulkan und CPU |
| Chat und Inhalte | 20 | Rückfragen, Vorlagen, Anhänge, Quellen, Tabellen und Export |
| Coding und Projekte | 16 | Projektordner, Freigaben, Dateivergleich, Terminal und Review |
| Arbeitsbereich | 12 | Tabs, Suche, Darstellung, Sprachen und Personalisierung |
| App und Daten | 6 | Freigabe, Updates, Tour, Nutzung, Sicherung und Papierkorb |
| Außerhalb der Alpha | 6 | Pokertisch, Tokis, Lobby, Bildgenerator, Schaltpläne und Zeichnen |

</details>

## Daten und Verbindungen

Die Modelle laufen lokal. Chats und Projekte werden auf deinem PC gespeichert. Für den Zugang übermittelt die App unter anderem Name, Gerätekennung und Version. Auch Updates und Modelldownloads benötigen Internet. Bei der Websuche wird die Suchanfrage über den Kinetra-Server an einen Suchdienst übermittelt. Du kannst die Websuche unter **Chat & Antworten** ausschalten.

Unter **Einstellungen → Rechtliches** findest du Details zu Verbindungen und deinen Daten. Prüfe in Coding den gewählten Ordner und angeforderte Änderungen vor der Freigabe.

## Testen

Schick Elias bei Problemen die Versionsnummer aus **Über Kinetra**, die Schritte zum Nachstellen und was stattdessen passiert ist. Bei Modellproblemen helfen der Modellname und die verwendete Engine. Entferne persönliche Inhalte und Schlüssel aus Screenshots.

<details>
<summary>So findest du die Versionsnummer</summary>

![Version und technische Angaben in Kinetra AI](.github/ueber.png)

</details>

[Alle Versionen und Installationsdateien](https://github.com/wrzelias16/kinetra-ai-release/releases)
