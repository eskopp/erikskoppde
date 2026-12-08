---
title: 'JavaCrypt – Was von meiner Seminarfacharbeit geblieben ist'
description: 'Die schriftliche Seminarfacharbeit von 2018 habe ich nicht wiedergefunden. Geblieben sind der Code, den ich 2023 auf GitHub hochgeladen habe, und ein altes Klassendiagramm. Ab 2026 habe ich JavaCrypt weiterentwickelt.'
pubDate: 2026-10-30
tags: ['Java', 'Kryptografie']
sections: ['blog', 'code']
draft: false
heroImage: ../../../assets/images/posts/javacrypt/titelbild.png
heroImageAlt: 'Terminal mit JavaCrypt: Schlüsselpaar erzeugen, Datei verschlüsseln und der Dateikopf mit der Kennung JCRYPT'
---

2018 habe ich an der Andreas-Gordon-Schule in Erfurt mein Abitur gemacht. Zu unserer Seminarfacharbeit gehörte ein kleines Java-Programm, das Dateien verschlüsselt: JavaCrypt. Die Arbeit selbst habe ich nicht mehr, das Programm gibt es noch. Hier steht, was davon übrig ist und was ich später daraus gemacht habe.

## Die Seminarfacharbeit 2018

Das Seminarfach soll in Thüringen auf das wissenschaftliche Arbeiten an einer Hochschule vorbereiten. Anders als bei einer normalen Facharbeit reicht es nicht, sich Wissen zu einem Thema anzueignen. Man bearbeitet selbstständig eine wissenschaftliche Fragestellung, schreibt eine Arbeit dazu und verteidigt sie am Ende in einem Kolloquium. Die Regeln dafür stehen in § 78 der [Thüringer Schulordnung](https://www.landesrecht.thueringen.de/bsth/document/jlr-NNLTH0000384E). Das Landesinstitut ThILLM beschreibt den Ablauf im [Heft 198](https://db-thueringen.de/servlets/MCRFileNodeServlet/dbt_derivate_00057096/198%20WissArbeiten.pdf).

![Das Gebäude der Andreas-Gordon-Schule in Erfurt](../../../assets/images/posts/javacrypt/andreas-gordon-schule.jpg)

_Die Andreas-Gordon-Schule in Erfurt. Foto: Z thomas, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), über [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andreas-Gordon-Schule_Erfurt_2024-07-20.jpg)._

Unsere Arbeit beschäftigte sich mit den Grundlagen der Kryptografie. Zu einer solchen Arbeit gehört ein Eigenanteil, also etwas, das man selbst macht und nicht nur nachliest. Unser Eigenanteil war JavaCrypt. Die Theorie beschreibt, wie man Daten mit einem Schlüsselpaar schützen kann. Das Programm macht daraus etwas zum Ausprobieren: Man erzeugt ein Schlüsselpaar, verschlüsselt eine Datei und bekommt sie mit dem passenden Schlüssel zurück.

## JavaCrypt als praktischer Eigenanteil

JavaCrypt ist ein Programm für die Kommandozeile. Es beruht auf einem Verfahren mit zwei Schlüsseln, am bekanntesten ist RSA. Man erklärt es meistens mit Alice und Bob: Alice will Bob etwas Geheimes schicken. Bob erzeugt ein Schlüsselpaar und gibt Alice den öffentlichen Schlüssel. Er ist wie ein offenes Vorhängeschloss. Alice sperrt ihre Nachricht damit ein, und aufmachen kann sie nur Bob mit seinem privaten Schlüssel.

![Alice verschlüsselt mit Bobs öffentlichem Schlüssel, Bob entschlüsselt mit seinem privaten Schlüssel](../../../assets/images/posts/javacrypt/rsa-alice-bob.png)

Das Programm von damals hatte vier Befehle: `-genkeys` erzeugt ein Schlüsselpaar, `-encrypt` verschlüsselt eine Datei mit dem öffentlichen Schlüssel, `-decrypt` entschlüsselt sie mit dem privaten, und `-copy` kopiert eine Datei ohne Verschlüsselung. Die Schlüssel hatten 1024 Bit. JavaCrypt verschlüsselte die Datei Stück für Stück direkt mit RSA und speicherte die Schlüssel als serialisierte Java-Objekte.

Auch der Aufbau war einfach. Die vier Befehle sind Klassen, die sich eine gemeinsame Basisklasse teilen, und eine Fabrik erzeugt sie anhand ihres Klassennamens. Das zeigt das Klassendiagramm, das erhalten geblieben ist. Das Bild war unten abgeschnitten, ich habe es neu gezeichnet und nichts hinzugefügt. Wo der Rest eines Kastens fehlt, steht „…“.

![Klassendiagramm von JavaCrypt aus dem Jahr 2018](../../../assets/images/posts/javacrypt/klassendiagramm-2018.png)

Für ein Schulprojekt reichte das, um das Prinzip zu zeigen. Für den Schutz echter Daten war es nie gedacht.

## Was von der Seminarfacharbeit geblieben ist

Die schriftliche Arbeit habe ich auf meinen Festplatten und in meinen Sicherungen nicht wiedergefunden. Auch frühere Entwicklungsstände fehlen. Welche Fragestellung die Arbeit genau hatte und wie sie hieß, kann ich deshalb nicht mehr sagen.

Erhalten sind zwei Dinge. Das eine ist der Code in dem Stand, in dem ich ihn 2023 hochgeladen habe. Das andere ist das Klassendiagramm. Es zeigt einen früheren Stand als den hochgeladenen, denn Klassen und Methoden daraus gab es im Code von 2023 nicht mehr. Ein Datum lässt sich dem Bild nicht entnehmen.

Auch das Datum der Fertigstellung kann ich nicht aus den Unterlagen belegen. Den 1. April 2018 habe ich aus meiner eigenen Erinnerung. Der Git-Verlauf beginnt erst 2023.

## Die Veröffentlichung auf GitHub im Jahr 2023

Am 19. November 2023 habe ich JavaCrypt auf GitHub hochgeladen. Schon der erste Commit enthält das fertige Schulprojekt, denn ich habe nur den letzten Stand übernommen. Am selben Tag entstand das Release [v1.0.4](https://github.com/eskopp/JavaCrypt/releases/tag/v1.0.4), es steht für den Stand beim Hochladen.

In den folgenden Tagen habe ich am Manifest, am Makefile und am Build-Workflow gearbeitet, im Dezember 2023 kam Dependabot dazu. Danach passierte lange wenig am Programm: Bis zum Sommer 2026 gibt es im Verlauf nur Dependabot-Updates und eine Testklasse, die im Oktober 2024 nur eine Meldung ausgibt. Dass ein Projekt von 2018 auf GitHub das Datum 2023 trägt, kommt vom Upload, nicht von der Entstehung.

## Die Weiterentwicklung von JavaCrypt

Die eigentliche Weiterentwicklung fällt in das Jahr 2026. Am 15. Juli erschien Version 2.0.0 mit Maven statt Makefile und Tests unter Linux, Windows und macOS. Dabei habe ich auch das alte Klassendiagramm aus dem Repository entfernt, weil es nicht mehr zum Code passte. Im Oktober kamen JUnit-Tests dazu. Am 7. Dezember folgten die Versionen 2.1.0, 3.0.0 und 3.0.1. Die wichtigsten Unterschiede zum Stand von 2018:

|                  | 2018 (Stand beim Upload)                                | Heute (Version 3.0.1)                                                                                                      |
| ---------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Architektur      | Befehlsklassen mit Basisklasse, Fabrik mit Klassennamen | Vier Pakete, die Befehle stehen in einer einfachen Liste                                                                   |
| Fehlerbehandlung | Fehlermeldung, aber Exitcode 0                          | Exitcode 2 bei Fehlern, 1 bei falscher Bedienung                                                                           |
| Ausgabedatei     | wurde überschrieben, Fehler konnten Reste hinterlassen  | nur mit `--force`, geschrieben wird über eine temporäre Datei                                                              |
| Schlüssel        | 1024 Bit, serialisierte Java-Objekte                    | 3072 Bit, PEM-Dateien                                                                                                      |
| Verschlüsselung  | jeder Block direkt mit RSA                              | zufälliger AES-Schlüssel pro Datei, mit RSA verpackt                                                                       |
| Dateiformat      | die aneinandergereihten RSA-Blöcke                      | Kopf mit Kennung `JCRYPT`, Version und verpacktem Schlüssel, beschrieben in einem eigenen Dokument                         |
| Integrität       | keine Prüfung                                           | AES-GCM prüft jeden Block, Position und letzter Block werden mitgeprüft                                                    |
| Tests            | keine automatisierten Tests                             | über 100 Tests, laufen unter Linux, Windows und macOS mit Java 17, 21 und 25                                               |
| Alte Dateien     | –                                                       | Beispieldateien jeder Formatversion werden bei jedem Testlauf entschlüsselt                                                |
| Dokumentation    | Readme                                                  | Formatbeschreibung, Architektur, Changelog, Sicherheitshinweise, [Projektseite](https://javacrypt.erikskopp.de) mit Folien |

Die Änderung mit dem größten Effekt ist die hybride Verschlüsselung. RSA kann nur kurze Stücke verschlüsseln und ist langsam. Deshalb erzeugt JavaCrypt für jede Datei einen zufälligen AES-Schlüssel und verschlüsselt damit den Inhalt. Nur diesen kurzen Schlüssel verschlüsselt es mit RSA und legt ihn vorn in die Datei. Beim Entschlüsseln holt Bob ihn mit seinem privaten Schlüssel zurück.

![Klassendiagramm von JavaCrypt heute](../../../assets/images/posts/javacrypt/klassendiagramm-heute.png)

Der Inhalt wird in Blöcken von 64 KiB verschlüsselt, und jeder Block wird geprüft. Wer eine Datei genau an einer Blockgrenze abschneidet, hinterlässt lauter gültige Blöcke. Deshalb gehören zur Prüfung auch die Position eines Blocks und die Angabe, ob er der letzte ist. Ein abgeschnittenes Ende fällt dann auf.

Mit dem neuen Format kann Version 3 keine Dateien lesen, die mit Version 2 verschlüsselt wurden. Dafür gibt es weiter [Version 2.1.0](https://github.com/eskopp/JavaCrypt/releases/tag/v2.1.0). Damit künftige Versionen die Dateien von Version 3 lesen können, liegen im Repository fest verschlüsselte Beispieldateien. Die Tests entschlüsseln sie und vergleichen das Ergebnis mit dem Original.

## Rückblick und heutige Einordnung

JavaCrypt ist ein Lernprojekt geblieben. Es ist aus einer schulischen Arbeit entstanden und wurde später so weiterentwickelt, dass ich daran Dinge ausprobieren konnte, die in der Schule keine Rolle spielten: Fehlerbehandlung, Tests, Dateiformate und Kompatibilität.

Die Grenzen sind klar. Der private Schlüssel liegt ohne Passphrase in einer Datei, und das Programm wurde nie von Fachleuten geprüft. Für wichtige Daten würde ich ein bewährtes Werkzeug nehmen. Der Code liegt auf [GitHub](https://github.com/eskopp/JavaCrypt).
