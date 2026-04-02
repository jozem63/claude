# Projekt: Agentenbibliothek & AgentenFlow
**Erstellt:** 02.04.2026  
**Autor:** id-zemke.de / jozem63  
**Status:** In Aufbau

---

## 1. Projektziel & Vision

Aufbau einer strukturierten KI-Workflow-Plattform für Vereine, Gastronomie und 
Website-Pflege – bestehend aus drei sich ergänzenden Komponenten:

1. **agentenbibliothek.de** – Wissensbasis, Konzept, Katalog
2. **agentenflow.de** – Produktlabor, Agenten, Kundenzugang
3. **promptdb.de** – Prompt-Bibliothek mit Admin-Backend
4. **GitHub** – technisches Fundament, Ablage aller `.md`-Dateien

---

## 2. Die drei Plattformen – Rollen

### agentenbibliothek.de
- Erklärende Plattform: Was sind KI-Agenten, Einsatzbereiche, Konzept
- Öffentlicher Katalog aller verfügbaren Workflow-Vorlagen
- Zielgruppe: Erstbesucher, Interessenten, Vereine
- Status: Landingpage vorhanden ✅

### agentenflow.de
- Produktlabor: Agenten ausprobieren, Beta-Zugang, Roadmap
- 5 MVP-Agenten beschrieben (Redaktion, Social, Web-Pflege, Sponsoren, Organisation)
- 3 davon in Beta, 50+ Beta-Interessenten
- Status: Landingpage vorhanden ✅

### promptdb.de
- Fertige Web-App mit Datenbank (PHP/MySQL)
- 53+ Prompts kategorisiert (Spielberichte, Bildgenerierung, Vereins-spezifisch)
- Frontend: Suche, Kategorien, Karten-Ansicht, Anzeigen-Modal ✅
- Backend: Login, Prompts verwalten, Kategorien verwalten ✅
- Status: Funktionsfähig, Backend-Erweiterungen geplant

---

## 3. Was sind `.md`-Dateien und wozu dienen sie?

Eine `.md`-Datei (Markdown) ist eine strukturierte Textdatei die als 
**vollständige Arbeitsanweisung** für Claude dient.

### Unterschied Prompt vs. `.md`-Datei

| Prompt (promptdb.de) | .md-Datei (Agentenbibliothek) |
|---|---|
| Kurzer Startimpuls | Vollständige Arbeitsanweisung |
| „Was soll Claude tun?" | Wer ist der Kunde, wie läuft es? |
| Schnell kopieren & nutzen | Als Kontext-Datei hochladen |
| Für alle sichtbar | Privat pro Kunde |

### Zusammenspiel in der Praxis
```
_projekt.md (Kundenkontext)
    +
promptdb.de Prompt (Aufgabe)
    =
vollständiges Claude-Briefing → fertiges Ergebnis
```

### Wie man konkret damit arbeitet
1. `_projekt.md` des Kunden in Claude hochladen
2. Aufgabe in 1–2 Sätzen beschreiben
3. Fertiges Ergebnis (HTML, Text, etc.) direkt ins CMS kopieren

---

## 4. GitHub-Struktur

### Repo 1: `agentenbibliothek` (öffentlich)
Generische Workflow-Vorlagen für alle Nutzer – Marktplatz-Produkt.

```
agentenbibliothek/
├── README.md                              ✅ angelegt
├── redaktion/
│   ├── spielbericht-fussball.md           ✅ angelegt
│   ├── turnier-ankuendigung.md            (geplant)
│   └── vereinsnews.md                     (geplant)
├── social-media/
│   ├── post-aus-artikel.md                (geplant)
│   └── teaser-erstellung.md               (geplant)
├── website-pflege/
│   ├── termin-aktualisierung.md           ✅ angelegt
│   └── kontakt-pflege.md                  (geplant)
├── gastronomie/                           (geplant)
└── organisation/                          (geplant)
```

### Repo 2: `agentenbibliothek-kunden` (privat)
Kundenspezifische Projektakten – nur intern.

```
agentenbibliothek-kunden/
├── 01-sv-hohenmoelsen/
│   └── _projekt.md                        ✅ erstellt
├── 02-tsv-reinhardtsgrimma/
│   ├── _projekt.md                        ✅ erstellt
│   └── struktur-website.md                ✅ vorhanden
├── 03-sus21-oberhausen/
│   └── _projekt.md                        ✅ erstellt
├── 04-breitenfelder-sv/
│   └── _projekt.md                        ✅ erstellt
├── 05-tsv-meine/
│   └── _projekt.md                        ✅ erstellt
├── 06-sg-geising/
│   └── _projekt.md                        ✅ erstellt
├── 07-sc-gaissach/
│   └── _projekt.md                        ✅ erstellt
├── 08-heiligenhaeger-sv/
│   └── _projekt.md                        ✅ erstellt
└── _projekt-template.md                   ✅ Blanko-Vorlage
```

---

## 5. Migrations-Projekte 2026 – Übersicht

| # | Verein | Status | Go-Live | Std. |
|---|---|---|---|---|
| 01 | SV Hohenmölsen 1919 e.V. | ✅ Abgeschlossen | 31.03.2026 | 41 |
| 02 | TSV Reinhardtsgrimma 1894 e.V. | 🔄 In Arbeit | 30.04.2026 | 22 |
| 03 | SuS 21 Oberhausen e.V. | 🔄 In Arbeit | 30.04.2026 | 22 |
| 04 | Breitenfelder SV 1924 e.V. | 🔄 In Arbeit | 30.04.2026 | 20 |
| 05 | TSV Meine 09 e.V. | 📋 Planung | 30.04.2026 | 20 |
| 06 | SG Geising e.V. | 📋 Planung | 30.04.2026 | 18 |
| 07 | SC Gaißach e.V. | 🔄 In Arbeit | 30.04.2026 | 18 |
| 08 | Heiligenhäger SV e.V. | 📋 Planung | 30.04.2026 | – |

**Wichtig:** Go-Live 30.04.2026 – ca. 4 Wochen für 4 aktive Projekte.

---

## 6. Struktur einer `_projekt.md`

Jede Projektakte enthält:
- Vereinsdaten (Name, Lizenz-Nr., Domain, Ansprechpartner)
- Projektstatus (alle Aufgaben als Checkliste)
- Technische Grundlagen (CMS, Farben, Schriften, CSS-Klassen)
- Platzhalter im CMS (%CONTENT%, %TOPBAR%, %NAV_HAUPT%, %FOOTER%)
- Arbeitsanweisungen für Claude (Regeln, erlaubte Klassen)
- Abrechnung
- Notizen & offene Punkte
- Verlaufs-Log

---

## 7. Geschäftsmodell – drei Ebenen

### Ebene 1 – Eigenbedarf (sofort)
Eigene Workflows für alle laufenden Projekte.

### Ebene 2 – Kunden (mittelfristig)
Individuelle `.md`-Pakete + promptdb.de-Zugang pro Verein:
- Einmalpreis für Erstellung (z.B. 49–99 €)
- Optional: monatliche Pflege/Wartung

### Ebene 3 – Öffentlicher Marktplatz (langfristig)
Über agentenbibliothek.de / agentenflow.de:
- Kostenlose Basis-Vorlagen → Reichweite
- Premium-Pakete (Sport, Gastronomie, Vereine)
- Zielgruppe: kleine Vereine, Gastro, Ehrenamt

---

## 8. promptdb.de – geplante Erweiterungen

### Kurzfristig
- [ ] Duplizierfunktion für Prompts
- [ ] Export einzelner Prompts als `.md`
- [ ] Öffentlich/Privat-Toggle pro Prompt

### Mittelfristig
- [ ] Nutzer-Accounts mit Kategorie-Zuordnung pro Verein
- [ ] Zugangscode / geschützter Bereich pro Kunde
- [ ] Vorschau im Backend vor dem Speichern

### Langfristig – Platzhalter-System
- [ ] Variable Felder im Prompt-Modal
- [ ] Nutzer füllt [Vereinsname], [Datum] etc. aus
- [ ] Fertiger, personalisierter Prompt wird kopiert
- [ ] „In Claude öffnen"-Button

---

## 9. Katalog-Seite agentenbibliothek.de (geplant)

Neue Unterseite mit strukturiertem Katalog aller Workflows:

```
Kategorien:  ⚽ Sport | 🍽 Gastronomie | 🌐 Web-Pflege | 📋 Organisation
Je Eintrag:  Titel + Kurzbeschreibung + [Ansehen] + [In AgentenFlow nutzen]
Links:       → GitHub Raw-Datei (Download)
             → agentenflow.de (direkt nutzen)
```

---

## 10. Offene Aufgaben – priorisiert

### Diese Woche
- [ ] Privates Repo `agentenbibliothek-kunden` anlegen
- [ ] ZIP mit 8 Projektakten hochladen
- [ ] `struktur-website.md` in Ordner 02 ablegen

### Kurzfristig
- [ ] Weitere `.md`-Vorlagen: Social Media, Gastronomie
- [ ] agentenbibliothek.de mit GitHub verlinken
- [ ] Katalog-Seite auf agentenbibliothek.de erstellen

### Mittelfristig
- [ ] promptdb.de Backend: Duplizierfunktion + Export
- [ ] Kunden-Zugänge in promptdb.de aufbauen
- [ ] Erstes Kunden-Paket anbieten (Verein als Pilot)

### Langfristig
- [ ] Platzhalter-System in promptdb.de
- [ ] agentenflow.de Beta-Phase starten
- [ ] Öffentlicher Marktplatz mit Bezahlmodell

---

## 11. Verwendung dieses Dokuments

**Als Claude-Kontext:** Diese Datei zu Beginn jeder Arbeitssitzung 
hochladen – Claude kennt dann den gesamten Projektstand.

**Als Claude Project:** Datei in einem Claude Project hinterlegen –
dann ist der Kontext in jeder Sitzung automatisch verfügbar.

**GitHub-Ablage:**
```
agentenbibliothek/
└── _projekt-agentenbibliothek.md    ← diese Datei
```

---

*Letzte Aktualisierung: 02.04.2026*
