---
title: 'Seminarfach und JavaCrypt'
description: 'Ein kleines Java-Programm aus meiner Seminarfacharbeit von 2018, das ich fünf Jahre später auf GitHub hochgeladen und weiterentwickelt habe.'
pubDate: 2026-10-30
tags: ['Java', 'Kryptografie']
sections: ['blog', 'code']
draft: false
heroImage: ../../../assets/images/posts/javacrypt/titelbild.png
heroImageAlt: 'Terminalsitzung mit JavaCrypt: Schlüsselpaar erzeugen, Datei verschlüsseln, Dateikopf mit der Kennung JCRYPT und Entschlüsseln'
---

Im November 2023 habe ich ein Programm auf GitHub hochgeladen, das fünf Jahre alt war. Es lag seit 2018 auf meinen Festplatten. Am 1. April 2018 war es fertig, im selben Jahr habe ich Abitur gemacht. Das Programm heißt JavaCrypt, verschlüsselt Dateien und gehörte zu meiner Seminarfacharbeit.

## Das Seminarfach

Im Seminarfach arbeitet man lange an einem eigenen Thema, schreibt eine Arbeit dazu und verteidigt sie am Ende vor Publikum. Bei mir gehörte ein Programm dazu: JavaCrypt.

![Das Gebäude der Andreas-Gordon-Schule in Erfurt](../../../assets/images/posts/javacrypt/andreas-gordon-schule.jpg)

_Die Andreas-Gordon-Schule in Erfurt. Foto: Z thomas, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), über [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andreas-Gordon-Schule_Erfurt_2024-07-20.jpg)._

Die schriftliche Arbeit habe ich nicht wiedergefunden, auch keine früheren Stände des Codes. Auf GitHub ist deshalb schon der erste Commit das fertige Programm. Ich habe damals nur den letzten Stand hochgeladen.

## Das Programm von 2018

JavaCrypt läuft in der Kommandozeile. Man erzeugt ein Schlüsselpaar, verschlüsselt mit dem öffentlichen Schlüssel und entschlüsselt mit dem privaten. Das war einfach gebaut: Die Datei wurde Stück für Stück direkt mit RSA verschlüsselt, und die Schlüssel lagen als gespeicherte Java-Objekte in Dateien. Für eine Schularbeit reichte das, um das Prinzip zu zeigen.

Von dieser Zeit ist ein Klassendiagramm übrig geblieben. Es zeigt eine frühere Fassung des Codes: Die Befehle `RunGenKeys`, `RunEncrypt`, `RunDecrypt` und `RunCopy` teilen sich die Basisklasse `RunnableBase`, und eine Fabrik erzeugt sie aus ihrem Klassennamen. Das Bild war unten abgeschnitten. Ich habe es neu gezeichnet und nichts hinzugefügt. Wo der Rest eines Kastens fehlt, steht „…“.

![Klassendiagramm von JavaCrypt aus dem Jahr 2018](../../../assets/images/posts/javacrypt/klassendiagramm-2018.png)

## Fünf Jahre später

Nach dem Upload habe ich weitergearbeitet. Mich hat gereizt, wie viel man an einem so kleinen Programm lernen kann.

Als Erstes habe ich die Fehlerbehandlung geändert. Früher konnte ein Befehl eine Fehlermeldung ausgeben und sich trotzdem als erfolgreich beenden. Ein Skript, das nur darauf schaut, hielt dann alles für gut. Heute meldet JavaCrypt Fehler auch über den Exitcode. Eine vorhandene Datei überschreibt es nur mit `--force`. Beim Entschlüsseln schreibt es erst in eine temporäre Datei und verschiebt sie nach der Prüfung an ihren Platz.

Dann habe ich den Code aufgeräumt. Er besteht jetzt aus vier Paketen: Kommandozeile, Verschlüsselung, Schlüsseldateien und Dateien. Nur die Kommandozeile kennt die anderen drei, die drei kennen sich untereinander nicht.

![Klassendiagramm von JavaCrypt heute](../../../assets/images/posts/javacrypt/klassendiagramm-heute.png)

Zuletzt habe ich das Dateiformat neu gebaut. Für jede Datei gibt es jetzt einen zufälligen AES-Schlüssel. Er verschlüsselt den Inhalt. Den AES-Schlüssel selbst verschlüsselt JavaCrypt mit dem öffentlichen RSA-Schlüssel und legt ihn vorn in die Datei. So muss RSA nur den kurzen Schlüssel verarbeiten, und AES übernimmt den Rest.

Der Inhalt wird in Blöcken verschlüsselt, und jeder Block wird auf Veränderungen geprüft. Eine Lücke gab es dabei: Wenn jemand eine Datei genau an einer Blockgrenze abschneidet, sind alle übrigen Blöcke für sich in Ordnung. Deshalb gehört zur Prüfung jedes Blocks auch seine Position und ob er der letzte ist. Dann fällt ein abgeschnittenes Ende auf.

Ein neues Format macht ältere Dateien unlesbar, das habe ich bei der Version 2.x gemerkt. Damit das nicht wieder passiert, liegen im Repository fest verschlüsselte Beispieldateien mit einem eigenen Testschlüssel. Die Tests entschlüsseln sie und vergleichen sie mit dem Original. Wenn eine Änderung sie unlesbar macht, schlagen die Tests fehl.

## Was JavaCrypt nicht ist

JavaCrypt bleibt ein Lernprojekt. Der private Schlüssel liegt ohne Passphrase in einer Datei, und das Programm wurde nie von Fachleuten geprüft. Für wichtige Daten würde ich ein bewährtes Werkzeug nehmen.

Der Code liegt auf [GitHub](https://github.com/eskopp/JavaCrypt). Eine Projektseite mit Dokumentation und Folien gibt es unter [javacrypt.erikskopp.de](https://javacrypt.erikskopp.de).
