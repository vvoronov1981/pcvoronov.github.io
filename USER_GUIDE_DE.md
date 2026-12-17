# 🎯 Visitor Task Planner - Benutzerhandbuch

## Was wurde verbessert?

Ihre persönliche Website hat jetzt eine **professionelle Export-/Import-Funktionalität** für den Task Planner, mit dem Besucher ihre Aufgaben speichern und teilen können!

---

## 📱 Neue Benutzeroberfläche

### Desktop Ansicht
```
┌─────────────────────────────────────────────────────────┐
│  🏠 VV   [Navigation...] [🌙] [☰]                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Visitor Task Planner                                   │
│  ─────────────────────────────────────────────────────  │
│                                                         │
│  Filter: [All ⬤] [Open ○] [Done ✓]                     │
│                                                         │
│  [📥 Export] [📤 Import] [Clear completed] ✕           │
│                                                         │
│  Task Summary: Total 3 │ Open 2 │ Done 1               │
│                                                         │
│  ✓ My first task        High Priority   [✏️] [🗑️]      │
│  ○ Code review         Medium Priority   [✏️] [🗑️]      │
│  ✓ Documentation       Low Priority      [✏️] [🗑️]      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Mobile Ansicht
```
┌──────────────────────────────┐
│  🏠 VV  ...   [🌙] [☰]       │
├──────────────────────────────┤
│  Visitor Task Planner        │
│  ──────────────────────      │
│  [All] [Open] [Done]         │
│  [📥] [📤] [✕]               │
│  Total 3 │ Open 2 │ Done 1   │
│  ✓ Task 1  [✏️] [🗑️]         │
│  ○ Task 2  [✏️] [🗑️]         │
│  ✓ Task 3  [✏️] [🗑️]         │
└──────────────────────────────┘
```

---

## 🚀 Neue Funktionen

### 1️⃣ EXPORT - Aufgaben speichern

**Wie es funktioniert:**
1. Klick auf den **[📥 Export]** Button
2. Eine JSON-Datei wird automatisch heruntergeladen
3. Dateiname: `tasks-2026-06-26.json` (mit Datum)
4. Speichern Sie die Datei sicher

**Wann verwenden:**
- ✅ Backup machen
- ✅ Aufgaben auf andere Geräte übertragen
- ✅ Aufgaben mit Kollegen teilen
- ✅ Mehrere Versionen speichern

**Beispiel Export-Datei:**
```json
[
  {
    "id": "abc123-def456",
    "title": "Webseite überarbeiten",
    "priority": "high",
    "deadline": "2026-06-30",
    "completed": false,
    "createdAt": "2026-06-26T07:18:21.301Z"
  },
  {
    "id": "xyz789",
    "title": "Code Review",
    "priority": "medium",
    "deadline": "2026-06-28",
    "completed": true,
    "createdAt": "2026-06-25T14:30:00.000Z"
  }
]
```

---

### 2️⃣ IMPORT - Aufgaben laden

**Wie es funktioniert:**
1. Klick auf den **[📤 Import]** Button
2. Wählen Sie eine JSON-Datei von Ihrem Computer
3. Die Aufgaben werden automatisch hinzugefügt
4. Erfolgs-Nachricht wird angezeigt

**Wann verwenden:**
- ✅ Aufgaben von anderem Gerät laden
- ✅ Geteilte Aufgaben hinzufügen
- ✅ Backup wiederherstellen
- ✅ Aufgaben synchronisieren

**Was passiert beim Import:**
- Datei wird validiert
- Aufgaben-Struktur wird geprüft
- Neue Aufgaben werden mit bestehenden gemischt
- Alles wird automatisch gespeichert
- Liste wird aktualisiert

---

## 💡 Praktische Beispiele

### Beispiel 1: Aufgaben Backup
```
Montag:   [📥 Export] → tasks-2026-06-26.json
Freitag:  [📥 Export] → tasks-2026-06-30.json
(Mehrere Versionen speichern für Sicherheit)
```

### Beispiel 2: Team-Zusammenarbeit
```
Person A:
  1. Erstellt Aufgaben
  2. [📥 Export] → tasks.json
  3. Sendet tasks.json an Team

Person B:
  1. Erhält tasks.json
  2. [📤 Import] → tasks.json
  3. Sieht alle Aufgaben von Person A
  4. Kann die Aufgaben bearbeiten/ergänzen
```

### Beispiel 3: Multi-Device Sync
```
Heimcomputer:
  ✓ Task 1, Task 2, Task 3
  [📥 Export] → tasks-home.json

Im Büro:
  ○ Task 4, Task 5
  [📤 Import] → tasks-home.json
  (Jetzt haben Sie alle 5 Aufgaben!)
```

---

## ✨ Unterstützte Sprachen

Alle neuen Funktionen sind verfügbar in:

| Sprache | Status | Export | Import |
|---------|--------|--------|--------|
| 🇬🇧 English | ✅ | Export | Import |
| 🇩🇪 Deutsch | ✅ | Exportieren | Importieren |
| 🇷🇺 Русский | ✅ | Экспорт | Импорт |

Die Sprache wird automatisch basierend auf Ihren Einstellungen gewählt.

---

## 🛡️ Datensicherheit

- ✅ **Lokal gespeichert** - Alle Daten bleiben auf Ihrem Computer
- ✅ **Keine Cloud** - Nichts wird hochgeladen
- ✅ **Volle Kontrolle** - Sie entscheiden wann/wo gespeichert wird
- ✅ **Jederzeit zugänglich** - Öffnen Sie die JSON-Datei mit jedem Editor
- ✅ **Bestandsdatei** - Laden Sie regelmäßig Backups herunter

---

## ⚙️ Technische Details

### JSON-Format
```json
{
  "id": "unique-identifier",
  "title": "Aufgabentitel",
  "priority": "low|medium|high",
  "deadline": "YYYY-MM-DD",
  "completed": true|false,
  "createdAt": "ISO-8601-timestamp"
}
```

### Browserkompatibilität
- ✅ Chrome, Firefox, Safari, Edge (aktuell)
- ✅ Mobile: iOS Safari, Chrome Mobile
- ✅ Alle modernen Browser

### Dateigröße
- Durchschnitt: ~200 Bytes pro Aufgabe
- 100 Aufgaben ≈ 20 KB
- Keine Größenlimitierung

---

## 🔧 Fehlerbehandlung

### Fehler: "Keine Aufgaben zum Exportieren"
**Lösung:** Erstellen Sie zuerst Aufgaben bevor Sie exportieren

### Fehler: "Ungültige JSON-Datei"
**Lösung:** 
- Stellen Sie sicher, dass Sie die richtige Datei wählen
- Die Datei muss mit `.json` enden
- Öffnen Sie die JSON-Datei in einem Texteditor und prüfen Sie das Format

### Fehler: "Aufgaben konnten nicht importiert werden"
**Lösung:**
- Prüfen Sie, ob die Datei eine gültige JSON-Datei ist
- Verwenden Sie eine Datei die mit [📥 Export] erstellt wurde
- Versuchen Sie es mit einem anderen Browser

---

## 📚 Best Practices

### ✅ Regelmäßiges Backup
```
Jeden Freitag:
1. [📥 Export] 
2. Speichern Sie die Datei mit Wochennummer
   z.B.: tasks-week-26.json
3. Speichern Sie an sicherer Stelle (Cloud, USB-Stick)
```

### ✅ Versionskontrolle
```
tasks-2026-06-01.json  (Alte Aufgaben)
tasks-2026-06-15.json  (Mittlere Aufgaben)
tasks-2026-06-26.json  (Aktuelle Aufgaben)
```

### ✅ Team-Zusammenarbeit
```
1. Projektmanager erstellt Aufgaben
2. [📥 Export] → project-tasks.json
3. Sendet an Team-Mitglieder
4. Jeder [📤 Import] → project-tasks.json
5. Alle arbeiten mit denselben Aufgaben
```

### ❌ NICHT machen
```
❌ JSON-Datei direkt bearbeiten (kann zu Fehlern führen)
❌ Mehrfach importieren ohne zu überprüfen (Duplikate)
❌ Datei in Cloud speichern ohne Backups lokal
❌ Persönliche Daten in Task-Titeln eingeben
```

---

## 🆘 Support & Tipps

### Häufig gestellte Fragen

**F: Wo werden meine Aufgaben gespeichert?**
A: Lokal im Browser-Speicher (localStorage). Verwenden Sie regelmäßig [📥 Export] für Backups.

**F: Können andere meine Aufgaben sehen?**
A: Nein. Nur wenn Sie die exportierte JSON-Datei teilen.

**F: Was passiert wenn ich den Browser lösche?**
A: Alle Aufgaben werden gelöscht. Das ist warum regelmäßige Exports wichtig sind!

**F: Kann ich die JSON-Datei bearbeiten?**
A: Ja, aber seien Sie vorsichtig. Ungültige JSON wird beim Import abgelehnt.

**F: Funktioniert es ohne Internet?**
A: Ja! Alles läuft im Browser. Keine Internet-Verbindung nötig.

---

## 🎉 Zusammenfassung

Mit der neuen Export-/Import-Funktionalität können Sie:

1. **Aufgaben speichern** - [📥 Export]
2. **Aufgaben laden** - [📤 Import]  
3. **Mehrere Geräte** - Daten synchronisieren
4. **Mit Team arbeiten** - Aufgaben teilen
5. **Backups machen** - Sicherheit erhöhen
6. **Daten migrieren** - Zu anderen Browsern/Geräten

**Viel Spaß mit dem verbesserten Task Planner! 🚀**

---

## 📞 Kontakt & Feedback

Haben Sie Fragen oder Vorschläge?
- 📧 Email: voronov.voldymyr@gmail.com
- 🐙 GitHub: @vvoronov1981
- 🔗 Website: https://vvoronov1981.github.io/

---

*Letztes Update: 2026-06-26*
*Version: 2.0 - Export/Import Feature*
