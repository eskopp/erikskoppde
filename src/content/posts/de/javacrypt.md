---
title: 'JavaCrypt – Was von meiner Seminarfacharbeit geblieben ist'
description: 'Ein Rückblick auf meine Seminarfacharbeit über Kryptologie aus dem Jahr 2018 und die Geschichte des daraus entstandenen Java-Projekts JavaCrypt.'
pubDate: 2026-12-08
tags: ['Java', 'Kryptografie']
sections: ['blog', 'code']
draft: false
heroImage: ../../../assets/images/posts/javacrypt/titelbild.png
heroImageAlt: 'Terminal mit JavaCrypt: Schlüsselpaar erzeugen, Datei verschlüsseln und der Dateikopf mit der Kennung JCRYPT'
---

2018 habe ich an der Andreas-Gordon-Schule in Erfurt Abitur gemacht. Zu unserer Seminarfacharbeit gehörte ein Java-Programm zum Verschlüsseln von Dateien: JavaCrypt. Die schriftliche Arbeit habe ich bisher nicht wiedergefunden, das Programm existiert noch. Im November 2023 habe ich es auf GitHub veröffentlicht und 2026 wieder aufgegriffen. Dieser Artikel beschreibt, was erhalten ist und wie sich JavaCrypt seitdem entwickelt hat.

## Die Seminarfacharbeit 2018

In Thüringen soll das Seminarfach auf das wissenschaftliche Arbeiten an einer Hochschule vorbereiten. Anders als bei einer klassischen Facharbeit reicht es nicht, sich Wissen zu einem Thema anzueignen. Eine Gruppe bearbeitet selbstständig eine wissenschaftliche Fragestellung, legt eine schriftliche Arbeit vor und verteidigt sie in einem Kolloquium. Geregelt ist das in § 78 der [Thüringer Schulordnung](https://www.landesrecht.thueringen.de/bsth/document/jlr-NNLTH0000384E), das Thüringer Institut für Lehrerfortbildung, Lehrplanentwicklung und Medien (ThILLM) beschreibt den Ablauf in seinem [Heft 198](https://db-thueringen.de/servlets/MCRFileNodeServlet/dbt_derivate_00057096/198%20WissArbeiten.pdf).

![Das Gebäude der Andreas-Gordon-Schule in Erfurt](../../../assets/images/posts/javacrypt/andreas-gordon-schule.jpg)

_Die Andreas-Gordon-Schule in Erfurt. Foto: Z thomas, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), über [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andreas-Gordon-Schule_Erfurt_2024-07-20.jpg)._

Das Thema unserer Arbeit lautete „Kryptologie – die Lehre der Verschlüsselung“, es ging um die Grundlagen der Kryptografie. Wir waren zu viert und haben das Thema aus vier Blickwinkeln betrachtet:

- Gesellschaft und Recht
- Sicherheit
- Mathematik und Technik
- Geschichte

Jeder von uns hat einen Teil bearbeitet. Mein Schwerpunkt lag auf den mathematischen und technischen Grundlagen der Kryptografie. Den praktischen Eigenanteil bildete JavaCrypt: ein Programm, das die Verfahren auf Dateien anwendet. Neben JavaCrypt habe ich noch ein paar kleine Java-Programme zu MD5 und Brute Force geschrieben.

### Das Kolloquium

Das Kolloquium im März 2018 ist mir als schwierig in Erinnerung. Jeder von uns musste mindestens fünf und höchstens zehn Minuten sprechen. Zur Einführung gab es ein Rollenspiel: eine Polizeiszene, in der ein Computer durchsucht wird. Danach ging jeder seinen Teil durch, mit zwei bis drei Thesen pro Vortragendem. Ich habe etwa sieben Minuten gebraucht und dabei viel über das RSA-Schema und über dessen Grundlage, den Satz von Fermat, gesprochen. Danach folgte eine Fragerunde. Für mich war die Situation auch deshalb schwer, weil mein [Autismus](/posts/autismus_diagnose/) damals noch nicht diagnostiziert war. Meine Seminarfachleistung wurde am Ende mit 1,8 bewertet.

## JavaCrypt als praktischer Eigenanteil

JavaCrypt ist ein Kommandozeilenprogramm und beruht auf asymmetrischer Verschlüsselung, konkret auf RSA. Das Prinzip lässt sich mit Alice und Bob beschreiben. Bob erzeugt ein Schlüsselpaar und gibt den öffentlichen Schlüssel weiter. Alice verschlüsselt ihre Nachricht damit, entschlüsseln kann sie nur Bob mit seinem privaten Schlüssel.

![Alice verschlüsselt mit Bobs öffentlichem Schlüssel, Bob entschlüsselt mit seinem privaten Schlüssel](../../../assets/images/posts/javacrypt/rsa-alice-bob.png)

Das Programm kennt vier Befehle:

| Befehl     | Funktion                                                |
| ---------- | ------------------------------------------------------- |
| `-genkeys` | erzeugt ein RSA-Schlüsselpaar                           |
| `-encrypt` | verschlüsselt eine Datei mit dem öffentlichen Schlüssel |
| `-decrypt` | entschlüsselt eine Datei mit dem privaten Schlüssel     |
| `-copy`    | kopiert eine Datei unverändert                          |

Die Schlüssel haben 1024 Bit und liegen als serialisierte Java-Objekte vor. Verschlüsselt wird direkt mit RSA, ohne ein Hybridverfahren. Deshalb nimmt `-encrypt` im veröffentlichten Stand nur Dateien bis 117 Bytes an: Das ist ein RSA-Block bei 1024 Bit abzüglich des Paddings. Längere Dateien bricht das Programm mit einer Fehlermeldung ab. Ich habe das erst im Oktober 2026 behoben.

Das war die Ausgabe. Das Programm beendete sich trotz des Fehlers mit Exitcode 0, ein Skript konnte also nicht erkennen, ob die Verschlüsselung geklappt hatte:

```text
$ java javacrypt.MyCryptMain -encrypt pub.key big.bin big.enc
EXCEPTION: run : Data must not be longer than 117 bytes
Number of bytes transferred: 0
End of the program.
```

Der Aufbau ist einfach. Die vier Befehle sind Klassen mit einer gemeinsamen Basisklasse, und eine Fabrik erzeugt sie anhand ihres Klassennamens. Das zeigt das erhaltene Klassendiagramm. Das Bild war unten abgeschnitten, ich habe es neu gezeichnet und nichts hinzugefügt. Wo der Rest eines Kastens fehlt, steht „…“.

![Klassendiagramm von JavaCrypt aus dem Jahr 2018](../../../assets/images/posts/javacrypt/klassendiagramm-2018.png)

## Was von der Seminarfacharbeit geblieben ist

Die schriftliche Arbeit hatte mit allen Teilen zusammen rund 120 Seiten. Sie und frühere Entwicklungsstände habe ich bisher nicht wiedergefunden. Das Seminarfachthema steht auf meinem Abiturzeugnis, den Titel und die genaue Fragestellung der schriftlichen Arbeit kann ich deshalb hier nicht angeben.

Erhalten sind der Code in dem Stand, in dem ich ihn 2023 veröffentlicht habe, und das Klassendiagramm. Das Diagramm zeigt einen früheren Stand als den veröffentlichten: `MyUtils`, `shiftArgs`, `dumpKey` und `getHexString` sowie `Vector` und `Hashtable` kommen im Code von 2023 nicht mehr vor. Der genaue Entstehungszeitpunkt des Diagramms lässt sich heute nicht mehr bestimmen.

Zeitlich lässt sich das Projekt so einordnen: Die Seminarfacharbeit wurde im Februar 2018 abgegeben, im März 2018 folgte die Vorstellung der Arbeiten, und nach Ostern, das 2018 auf den 1. April fiel, begannen in Thüringen die Abiturprüfungen. Der Git-Verlauf kann das nicht belegen, denn er beginnt erst 2023.

## Die Veröffentlichung auf GitHub im Jahr 2023

Am 19. November 2023 habe ich JavaCrypt auf GitHub veröffentlicht. Schon der erste Commit enthält das fertige Projekt, ein Verlauf davor fehlt. Am selben Tag erschien das Release [v1.0.4](https://github.com/eskopp/JavaCrypt/releases/tag/v1.0.4), es steht für den Stand beim Hochladen.

In den folgenden Tagen habe ich am Manifest, am Makefile und am Build-Workflow gearbeitet, im Dezember 2023 kam Dependabot dazu. Danach passierte lange wenig am Programm: Bis zum Sommer 2026 gibt es im Verlauf nur Dependabot-Updates und eine Testklasse, die im Oktober 2024 lediglich eine Meldung ausgibt. Das Datum 2023 auf GitHub bezeichnet also die Veröffentlichung und nicht die Entstehung.

## Die Weiterentwicklung von JavaCrypt

Die eigentliche Weiterentwicklung fällt in das Jahr 2026. Version 2.0.0 erschien am 15. Juli mit Maven statt Makefile und einem Build unter Linux, Windows und macOS. Dabei habe ich auch das alte Klassendiagramm aus dem Repository entfernt, weil es nicht mehr zum Code passte. Im Oktober kamen JUnit-Tests dazu, am 7. Dezember folgten die Versionen 2.1.0, 3.0.0 und 3.0.1. Die wichtigsten Unterschiede zum veröffentlichten Stand von 2023:

|                  | Stand beim Upload (v1.0.4)                                                                                              | Heute (Version 3.0.1)                                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Architektur      | Befehlsklassen mit Basisklasse, Fabrik über Klassennamen                                                                | Vier Pakete, die Befehle stehen in einer einfachen Liste                                                                   |
| Fehlerbehandlung | Fehlermeldung, aber in den üblichen Fällen Exitcode 0, auch bei falscher Bedienung                                      | Exitcode 2 bei Fehlern, 1 bei falscher Bedienung                                                                           |
| Ausgabedatei     | wird ohne Rückfrage überschrieben, nach einem Fehler bleibt unter Umständen eine leere oder unvollständige Datei zurück | wird nur mit `-f` bzw. `--force` ersetzt, geschrieben wird über eine temporäre Datei                                       |
| Schlüssel        | 1024 Bit, serialisierte Java-Objekte                                                                                    | 3072 Bit, PEM-Dateien                                                                                                      |
| Verschlüsselung  | direkt mit RSA, `-encrypt` nur bis 117 Bytes                                                                            | zufälliger AES-256-Schlüssel pro Datei, mit RSA-OAEP verpackt                                                              |
| Dateiformat      | keines definiert, beim Entschlüsseln werden RSA-Blöcke zu je 128 Bytes gelesen                                          | Kopf mit Kennung `JCRYPT`, Version und verpacktem Schlüssel, beschrieben in einem eigenen Dokument                         |
| Integrität       | keine Prüfung                                                                                                           | AES-GCM prüft jeden Block, Position und letzter Block gehen in die Prüfung ein                                             |
| Tests            | keine                                                                                                                   | über 100 Tests, Ausführung unter Linux, Windows und macOS mit Java 17, 21 und 25                                           |
| Ältere Dateien   | –                                                                                                                       | Beispieldateien jeder Formatversion werden bei jedem Testlauf entschlüsselt                                                |
| Dokumentation    | Readme                                                                                                                  | Formatbeschreibung, Architektur, Changelog, Sicherheitshinweise, [Projektseite](https://javacrypt.erikskopp.de) mit Folien |

Das Hybridverfahren ist die wichtigste Änderung. RSA verarbeitet nur Daten, die kürzer als der Modul abzüglich des Paddings sind, und ist langsam. JavaCrypt erzeugt deshalb für jede Datei einen zufälligen AES-256-Schlüssel und verschlüsselt damit den Inhalt. Nur dieser Schlüssel wird mit RSA verschlüsselt und im Dateikopf abgelegt. Der Empfänger entschlüsselt zuerst den AES-Schlüssel mit seinem privaten Schlüssel und danach die Datei.

Der Inhalt wird in Blöcken von 64 KiB mit AES-256-GCM verarbeitet, jeder Block wird einzeln geprüft. Weil jeder Block für sich gültig ist, würde ein an einer Blockgrenze abgeschnittenes Ende sonst nicht auffallen. Deshalb gehen die Position eines Blocks und die Kennzeichnung des letzten Blocks in die Prüfung ein.

Der Code besteht heute aus vier Paketen für Kommandozeile, Verschlüsselung, Schlüsseldateien und Dateiverarbeitung. Nur die Kommandozeile kennt die anderen drei.

![Klassendiagramm von JavaCrypt heute](../../../assets/images/posts/javacrypt/klassendiagramm-heute.png)

Version 3 liest keine Dateien, die mit Version 2 verschlüsselt wurden. Dafür bleibt [Version 2.1.0](https://github.com/eskopp/JavaCrypt/releases/tag/v2.1.0) verfügbar. Damit spätere Versionen Dateien von Version 3 lesen können, liegen im Repository Beispieldateien, die die Tests bei jedem Lauf entschlüsseln und mit dem Original vergleichen.

So sieht JavaCrypt 3.0.1 heute aus. Das Beispiel verschlüsselt eine Datei mit 200.000 Bytes, verweigert das Überschreiben und erkennt eine Datei, die genau an einer Blockgrenze gekürzt wurde. Die Pfade sind gekürzt. Beide Fehler beenden das Programm mit Exitcode 2. Im ersten Fall bleibt die vorhandene Datei unverändert, im zweiten Fall bleibt keine halb entschlüsselte Datei zurück.

```text
$ java -jar JavaCrypt.jar -genkeys priv.pem pub.pem
Generated a 3072-bit RSA key pair.
  Private key: ~/jc/priv.pem  (keep this secret)
  Public key:  ~/jc/pub.pem

$ java -jar JavaCrypt.jar -encrypt pub.pem daten.bin daten.enc
Encrypted daten.bin -> daten.enc (200000 bytes in, 200468 bytes out)

$ java -jar JavaCrypt.jar -decrypt priv.pem daten.enc daten.out
Decrypted daten.enc -> daten.out (200468 bytes in, 200000 bytes out)

$ java -jar JavaCrypt.jar -encrypt pub.pem daten.bin daten.enc
Error: daten.enc already exists, use -f to overwrite it

$ head -c 65956 daten.enc > gekuerzt.enc
$ java -jar JavaCrypt.jar -decrypt priv.pem gekuerzt.enc gekuerzt.out
Error: The key does not match this file, or the file is damaged
```

Die Hilfe, die das Programm in Version 3.0.1 ausgibt:

```text
$ java -jar target/JavaCrypt.jar
JavaCrypt - encrypts files with AES-GCM and RSA. A demo, not a secure tool.

Usage:
  java -jar JavaCrypt.jar <command> [arguments]

Commands:
  -genkeys [priv_keyfile] [pub_keyfile]    Generate an RSA key pair
  -encrypt [pub_keyfile] [ifile] [ofile]   Encrypt a file with a public key
  -decrypt [priv_keyfile] [ifile] [ofile]  Decrypt a file with a private key
  -copy [ifile] [ofile]                    Copy a file without encryption

Options:
  -f, --force                              Overwrite existing files, the default is to stop
  -h, --help                               Show this help
  --version                                Show the version

Arguments you leave out fall back to these file names:
  -genkeys  priv.key pub.key
  -encrypt  pub.key encr_inp.dat encr_outp.dat
  -decrypt  priv.key decrypt_inp.dat decrypt_outp.dat
  -copy     copy_inp.dat copy_outp.dat

Example:
  java -jar JavaCrypt.jar -genkeys priv.key pub.key
  java -jar JavaCrypt.jar -encrypt pub.key secret.txt secret.enc
  java -jar JavaCrypt.jar -decrypt priv.key secret.enc secret.txt

Exit codes: 0 success, 1 wrong usage, 2 the command failed.
```

Der Code liegt auf [GitHub](https://github.com/eskopp/JavaCrypt), die [Projektseite](https://javacrypt.erikskopp.de) enthält die Dokumentation und Folien.

## Rückblick und heutige Einordnung

Zwischen dem Programm von 2018 und der heutigen Version liegen acht Jahre. JavaCrypt ist ein Lernprojekt, das aus einer schulischen Arbeit stammt und später weiterentwickelt wurde. Es ist ausdrücklich eine Demo. Die Konstruktion des Dateiformats ist mein eigener Entwurf und wurde von niemandem geprüft. Der private Schlüssel liegt ohne Passphrase in einer Datei. Es gibt keine Signatur, jeder mit dem öffentlichen Schlüssel kann also eine gültige verschlüsselte Datei erzeugen, und die Dateigröße verrät die ungefähre Größe des Klartextes. Für den Schutz echter Daten ist es nicht geeignet. Die schriftliche Seminarfacharbeit liegt mir nicht mehr vor, mit JavaCrypt ist aber ein Teil davon erhalten geblieben.
