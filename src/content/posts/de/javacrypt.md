---
title: 'Seminarfach und JavaCrypt'
description: 'Ein Schulprojekt für das Abitur 2018, das ich erst 2023 hochgeladen habe, und was ich seitdem daran verändert habe.'
pubDate: 2026-10-30
tags: ['Java', 'Kryptografie']
sections: ['blog', 'code']
draft: false
heroImage: ../../../assets/images/posts/javacrypt/titelbild.png
heroImageAlt: 'Terminalsitzung mit JavaCrypt: Schlüsselpaar erzeugen, Datei verschlüsseln, Dateikopf mit der Kennung JCRYPT und Entschlüsseln'
---

Am 1. April 2018 war das Projekt fertig. Ein paar Wochen später stand das Abitur an, und ein kleines Java-Programm, das Dateien verschlüsselt, war der praktische Teil meiner Seminarfacharbeit. Danach lag es jahrelang auf meinen Festplatten. Hochgeladen habe ich es erst im November 2023, deshalb steht dort auf GitHub ein Datum, das aussieht, als wäre es damals entstanden. Entstanden ist es 2018.

## Teil 1: Das Softwareprojekt

### Das Seminarfach

Das Seminarfach ist ein Schulfach, in dem man über längere Zeit an einem eigenen Thema arbeitet, eine schriftliche Arbeit schreibt und sie am Ende vor Publikum verteidigt. Bei mir gehörte zur Arbeit ein praktischer Teil: JavaCrypt.

![Das Gebäude der Andreas-Gordon-Schule in Erfurt](../../../assets/images/posts/javacrypt/andreas-gordon-schule.jpg)

_Die Andreas-Gordon-Schule in Erfurt. Foto: Z thomas, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), über [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andreas-Gordon-Schule_Erfurt_2024-07-20.jpg)._

Die Arbeit selbst als Text habe ich auf meinen Platten und in meinen Sicherungen nicht wiedergefunden. Auch frühere Stände des Codes sind verloren. Im Verlauf auf GitHub ist der Code schon im ersten Commit fertig, denn ich habe damals nur das Endergebnis hochgeladen.

### Ein Fund im Schularchiv

Beim Suchen nach der Arbeit habe ich etwas anderes gefunden. In meiner Sammlung aus dem Informatikunterricht liegt ein kleines Schulprojekt aus dem 13. Jahrgang: eine grafische Oberfläche, die ein Verschlüsselungsprogramm bedienen soll, weil es „effektiv, doch schwer einzusetzen“ sei. Das Lastenheft dazu trägt das Datum 6. März 2018, abgegeben werden sollte zwei Tage später um 8 Uhr morgens.

JavaCrypt selbst hatte nie eine Oberfläche, es blieb ein reines Kommandozeilenprogramm. Die Oberfläche war ein eigenes Schulprojekt, das darum herum gebaut wurde, und sie verschlüsselt selbst nichts. Sie startet im Hintergrund `java -jar RSA.jar` und reicht die Befehle weiter: `-genkeys`, `-encrypt` und `-decrypt`. Es sind dieselben Befehle wie in JavaCrypt, und die Schlüsseldateien, die dabei entstanden, sind gespeicherte Java-Objekte. Das Programm hieß damals also noch schlicht `RSA.jar`, und es gab es schon vor dem 6. März 2018. Die Datei selbst ist nicht mehr erhalten, nur dieser Aufrufer. Es ist die einzige Spur aus dieser Zeit, die ich gefunden habe, und sie passt zu dem, was ich über 2018 erzähle.

### Der erste Entwurf

Ein altes Klassendiagramm aus dem Projekt ist erhalten geblieben und zeigt, wie der Code früher aussah.

![Klassendiagramm von JavaCrypt aus dem Jahr 2018](../../../assets/images/posts/javacrypt/klassendiagramm-2018.png)

Das Diagramm zeigt die erste Fassung. Eine gemeinsame Basisklasse `RunnableBase` trägt die Befehle `RunGenKeys`, `RunEncrypt`, `RunDecrypt` und `RunCopy`, und eine Fabrik erzeugt sie aus ihrem Klassennamen. Das erhaltene Bild war unten abgeschnitten. Ich habe es neu gezeichnet und nichts hinzugefügt. Wo der Rest eines Kastens fehlt, steht „…“.

## Teil 2: Das Modul JavaCrypt

### So funktionierte das Programm von 2018

Man erzeugte ein Schlüsselpaar, verschlüsselte mit dem öffentlichen Schlüssel und entschlüsselte mit dem privaten. Alles lief über die Kommandozeile. Das Verfahren war einfach gebaut: Die Datei wurde Stück für Stück direkt mit RSA verschlüsselt, die Schlüssel lagen als gespeicherte Java-Objekte in Dateien. Für ein Schulprojekt reichte das, um das Prinzip zu zeigen. Als Werkzeug für echte Daten taugte es nicht, und das ist bis heute nicht sein Zweck.

### Von 2023 bis heute

Seit dem Upload habe ich viel daran gearbeitet, aber nicht, um aus JavaCrypt ein sicheres Werkzeug zu machen. Mich hat gereizt, was man an einem so kleinen Programm lernen kann.

Ein Beispiel ist der Exitcode. Früher konnte ein Befehl eine Fehlermeldung ausgeben und trotzdem „Erfolg“ melden. Für ein Skript sah das dann so aus, als hätte alles geklappt. Heute meldet JavaCrypt Fehler auch über den Exitcode. Eine vorhandene Ausgabedatei wird nur mit `--force` ersetzt, und beim Entschlüsseln schreibt das Programm erst in eine temporäre Datei und verschiebt sie nach der Prüfung an den Zielpfad.

Auch der Aufbau des Codes ist heute ein anderer. Es gibt vier Pakete: die Kommandozeile, die Verschlüsselung, die Schlüsseldateien und die Dateiverarbeitung. Nur die Kommandozeile kennt die anderen drei, sodass jedes Paket für sich gelesen und getestet werden kann. Die Befehle stehen in einer einfachen Liste, die Fabrik mit den Klassennamen ist weggefallen.

![Klassendiagramm von JavaCrypt heute](../../../assets/images/posts/javacrypt/klassendiagramm-heute.png)

### Das neue Dateiformat

Für jede Datei erzeugt JavaCrypt einen zufälligen AES-Schlüssel und verschlüsselt damit den Inhalt. Diesen Schlüssel verschlüsselt es mit dem öffentlichen RSA-Schlüssel des Empfängers und legt ihn im Dateikopf ab. Zum Entschlüsseln holt der Empfänger ihn mit seinem privaten Schlüssel zurück. So ist RSA nur für wenige Bytes zuständig und AES für die Masse der Daten.

Der Inhalt wird in Blöcken mit AES-256-GCM verarbeitet. Dadurch bleibt der Speicherbedarf auch bei großen Dateien klein, und jeder Block wird auf Veränderungen geprüft. Spannend ist der Fall, dass jemand eine verschlüsselte Datei genau an einer Blockgrenze abschneidet. Jeder übrig gebliebene Block ist für sich vollständig und in Ordnung. Deshalb gehört in die Prüfung jedes Blocks auch seine Position und die Information, ob er der letzte ist. Beim Lesen wäre dann ein Block der letzte, der beim Schreiben keiner war, und die Prüfung schlägt fehl.

### Alte Dateien sollen lesbar bleiben

Das neue Format kann Dateien aus 2.x nicht lesen. Damit mir das nicht noch einmal passiert, liegen im Repository fest gespeicherte, verschlüsselte Beispieldateien mit einem eigens erzeugten Testschlüssel. Die Tests entschlüsseln sie und vergleichen das Ergebnis mit dem Original. So fällt jede Änderung auf, die zwar in sich funktioniert, aber bereits gespeicherte Dateien unlesbar macht.

JavaCrypt bleibt ein Lernprojekt. Der private Schlüssel liegt ohne Passphrase in einer Datei, und das Programm wurde nie von Fachleuten geprüft. Es ist eine Demo und kein Ersatz für ein bewährtes Werkzeug.

Der Code liegt auf [GitHub](https://github.com/eskopp/JavaCrypt), eine Projektseite mit Dokumentation und Folien gibt es unter [javacrypt.erikskopp.de](https://javacrypt.erikskopp.de).
