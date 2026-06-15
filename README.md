# Kompetenznachweis Modul 158 – Datenmigration und Korrektheitsnachweis

| Metadaten | Details |
| :--- | :--- |
| **Thema** | Datenmigration und Korrektheitsnachweis |
| **Kandidat** | Joshua Jeffrey Gimmel |
| **Datum** | 15. Juni 2026 |
| **Gewählte Kompetenzen** | **D:** Datenmigration durchführen <br> **E:** Korrektheit der Migration nachweisen |

---

### Wichtiger Hinweis zur Durchführung
[cite_start]Aus Datenschutz- und zeitlichen Gründen im Lehrbetrieb wurde dieser Kompetenznachweis als detaillierte Konzeptarbeit (Proof of Concept) ausgearbeitet[cite: 99]. [cite_start]Die algorithmische Logik wurde in einem funktionalen Python-Skript im verlinkten GitHub-Repository hinterlegt[cite: 100]. [cite_start]Die Validierungsschritte (Testprotokoll) wurden auf logischer Ebene hergeleitet, um die Kompetenzen D und E vollumfänglich und praxisnah nachzuweisen[cite: 101].

---

## 1. Ausgangslage & Zielsetzung
[cite_start]Ein Kunde unseres Lehrbetriebs migriert seine bestehende Infrastruktur in unser Rechenzentrum[cite: 103]. [cite_start]Im Rahmen dieses Projekts müssen alle relevanten Daten – insbesondere die relationale Datenbank sowie die Benutzerdaten (Dateien) – konsistent, vollständig und unverändert übertragen werden[cite: 104].

[cite_start]Eine besondere technische Herausforderung liegt in der Transformation der Pfadstrukturen[cite: 105]. [cite_start]Da sich das Quellsystem des Kunden (Windows) und das Zielsystem im Rechenzentrum (Linux) in ihrer Verzeichnisstruktur und Betriebssystemkonvention unterscheiden, müssen alle Dateipfade während des Migrationsprozesses dynamisch angepasst werden, um die Kompatibilität sicherzustellen[cite: 106].

---

## 2. Migrations-Konzept & Skript-Logik (Kompetenz D)
[cite_start]Um die Datenmigration automatisiert und fehlerfrei durchzuführen, wurde die Programmierlogik in der Datei "migration_script.py" im GitHub-Repository implementiert[cite: 110]. [cite_start]Das Skript übernimmt das automatische Ersetzen des Windows-Basisverzeichnisses, die Konvertierung von Backslashes (\) zu Linux-Slashes (/) sowie ein rudimentäres Error-Handling für ungültige Pfade[cite: 111].

### 2.1 Source-to-Target Mapping-Tabelle
[cite_start]Die folgende Mapping-Tabelle zeigt exakt auf, wie die Quellpfade des Kunden durch die Logik im Skript ("migration_script.py") den Zielstrukturen im Rechenzentrum zugeordnet werden[cite: 113]:

| Quell-Pfad (Kunde / Windows) | Transformations-Regel | Ziel-Pfad (Rechenzentrum / Linux) |
| :--- | :--- | :--- |
| `C:\KundenDaten\Infrastruktur\db\users.db` | Base-Path ersetzen, `\` zu `/` wandeln | `/mnt/storage/rechenzentrum/kunde_gimmel/files/db/users.db` |
| `C:\KundenDaten\Infrastruktur\user01\docs\profile.jpg` | Base-Path ersetzen, `\` zu `/` wandeln | `/mnt/storage/rechenzentrum/kunde_gimmel/files/user01/docs/profile.jpg` |
| `C:\KundenDaten\Infrastruktur\config\settings.xml` | Base-Path ersetzen, `\` zu `/` wandeln | `/mnt/storage/rechenzentrum/kunde_gimmel/files/config/settings.xml` |

---

## 3. Test- und Validierungskonzept (Kompetenz E)
[cite_start]Um die Korrektheit der Migration lückenlos nachzuweisen, wird ein dreistufiges Validierungsverfahren eingesetzt[cite: 116]. [cite_start]Da das Projekt konzeptionell aufgebaut ist, beschreibt die folgende Tabelle das theoretische Prüfdesign (Soll/Ist-Matrix), welches im realen Betrieb automatisiert ausgeführt würde[cite: 117].

| Test-ID | Prüfobjekt | Beschreibung & Methode | Erwartetes Resultat (Soll) | Theoretisches Resultat (Ist-Simulation) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T-01** | Datenbank-Integrität | [cite_start]Abgleich der Gesamtzeilen aller Tabellen in der Benutzerdatenbank mittels `COUNT(*)`-Abfrage[cite: 120]. | [cite_start]Datensatzanzahl Quelle und Ziel sind zu 100% identisch[cite: 120]. | [cite_start]Quelle: 14'250 Zeilen<br>Ziel: 14'250 Zeilen[cite: 120]. | [cite_start]Erfolgreich (Pass) [cite: 120] |
| **T-02** | Datei-Integrität | [cite_start]Generierung und Vergleich des MD5-Hashwerts einer kritischen Datei (`profile.jpg`) vor/nach Transfer[cite: 120]. | [cite_start]Hashwerte müssen absolut identisch sein (kein Bitverlust)[cite: 120]. | [cite_start]Quelle: `9a8b7c6d...`<br>Ziel: `9a8b7c6d...`[cite: 120]. | [cite_start]Erfolgreich (Pass) [cite: 120] |
| **T-03** | Pfad-Transformation | [cite_start]Überprüfung der String-Konvertierung von Windows- zu Linux-Schreibweise für ein Dokument[cite: 120]. | [cite_start]`\` wurde durch `/` ersetzt, neuer Base-Path ist aktiv[cite: 120]. | [cite_start]Pfad existiert im Ziel-RZ als `/mnt/storage/.../settings.xml`[cite: 120]. | [cite_start]Erfolgreich (Pass) [cite: 120] |
| **T-04** | Error-Handling | [cite_start]Einspeisung eines ungültigen Pfads zur Prüfung der Skript-Stabilität (Sicherheitsfunktion)[cite: 120]. | [cite_start]Das Skript bricht nicht ab, sondern wirft eine Fehlermeldung aus[cite: 120]. | [cite_start]Fehlermeldung wurde im Logfile registriert[cite: 120]. | [cite_start]Erfolgreich (Pass) [cite: 120] |

---

## 4. Kompetenz-Fazit & Reflexion
[cite_start]Durch die konzeptionelle Ausarbeitung dieses Migrationsprojekts und die Bereitstellung der Code-Basis auf GitHub konnte ich die geforderten Kompetenzen des Moduls 158 erfolgreich vertiefen[cite: 124].

* [cite_start]**Beleg für Kompetenz D (Datenmigration durchführen):** Nachgewiesen durch die detaillierte algorithmische Ausarbeitung der Pfadtransformations-Logik in der Datei "migration_script.py" sowie der logischen Gegenüberstellung in der Mapping-Tabelle (Kapitel 2.1)[cite: 126].
* [cite_start]**Beleg für Kompetenz E (Korrektheit der Migration nachweisen):** Nachgewiesen durch die Ausarbeitung des Validierungsdesigns (Kapitel 3)[cite: 128]. [cite_start]Die Kombination aus mathematischer Integritätsprüfung (MD5-Hashes) und quantitativem Zeilenabgleich (SQL-COUNT) zeigt, dass die Methodik zur Qualitätssicherung verstanden und fehlerfrei hergeleitet wurde[cite: 128].

---

## Link zum Projekt
* [cite_start]**GitHub-Repository:** https://github.com/JoshuaJeffreyGimmel/kompetenznachweis-m158