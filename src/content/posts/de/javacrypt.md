---
title: 'Seminarfach und JavaCrypt'
description: 'Ein kleines Java-Programm aus meiner Seminarfacharbeit von 2018, das ich fünf Jahre später auf GitHub hochgeladen und weiterentwickelt habe.'
pubDate: 2026-10-30
tags: ['Java', 'Kryptografie']
sections: ['blog', 'code']
draft: false
heroImage: ../../../assets/images/posts/javacrypt/titelbild.png
heroImageAlt: 'Terminal mit JavaCrypt: Schlüsselpaar erzeugen, Datei verschlüsseln und der Dateikopf mit der Kennung JCRYPT'
---

Im November 2023 habe ich ein Programm auf GitHub hochgeladen, das fünf Jahre alt war. Es lag seit 2018 auf meinen Festplatten. Am 1. April 2018 war es fertig, im selben Jahr habe ich Abitur gemacht. Das Programm heißt JavaCrypt, verschlüsselt Dateien und gehörte zu meiner Seminarfacharbeit.

## Das Seminarfach

In Thüringen soll die Seminarfacharbeit Schülerinnen und Schüler der gymnasialen Oberstufe auf das wissenschaftliche Arbeiten an einer Hochschule vorbereiten. Anders als bei einer normalen Facharbeit reicht es nicht, sich Wissen zu einem Thema anzueignen. Man bearbeitet selbstständig eine wissenschaftliche Fragestellung, schreibt eine Arbeit dazu und verteidigt sie am Ende vor Publikum. Bei mir gehörte ein Programm dazu: JavaCrypt.

![Das Gebäude der Andreas-Gordon-Schule in Erfurt](../../../assets/images/posts/javacrypt/andreas-gordon-schule.jpg)

_Die Andreas-Gordon-Schule in Erfurt. Foto: Z thomas, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), über [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andreas-Gordon-Schule_Erfurt_2024-07-20.jpg)._

Die schriftliche Arbeit habe ich nicht wiedergefunden, auch keine früheren Stände des Codes. Auf GitHub ist deshalb schon der erste Commit das fertige Programm. Ich habe damals nur den letzten Stand hochgeladen.

## Das Prinzip: Alice schickt Bob etwas

Alice will Bob eine geheime Nachricht schicken. Früher mussten beide dafür denselben Schlüssel kennen, und den mussten sie vorher irgendwie sicher austauschen. Das ist das Problem. RSA löst es mit zwei Schlüsseln.

Bob erzeugt ein Schlüsselpaar. Den öffentlichen Schlüssel kann er jedem geben, er ist wie ein offenes Vorhängeschloss. Den privaten Schlüssel behält Bob für sich. Alice nimmt das offene Schloss, sperrt ihre Nachricht damit ein und schickt sie los. Aufmachen kann das Schloss nur Bob mit seinem privaten Schlüssel. Auch Alice kann es nicht mehr öffnen, und jeder, der unterwegs mitliest, auch nicht.

![Alice verschlüsselt mit Bobs öffentlichem Schlüssel, Bob entschlüsselt mit seinem privaten Schlüssel](../../../assets/images/posts/javacrypt/rsa-alice-bob.png)

Dass das funktioniert, liegt an einer Eigenschaft von Primzahlen. Zwei sehr große Primzahlen zu multiplizieren ist leicht. Aus dem Ergebnis wieder die beiden Primzahlen zu finden, ist bei sehr großen Zahlen praktisch nicht zu schaffen. Das Ergebnis steckt im öffentlichen Schlüssel, die beiden Primzahlen stecken im privaten.

### Die Mathematik dahinter

Bobs Schlüsselpaar entsteht in vier Schritten. Mit $\bmod$ ist der Rest einer Division gemeint, zum Beispiel $17 \bmod 5 = 2$.

1. Bob wählt zwei große Primzahlen $p$ und $q$ und berechnet $n = p \cdot q$.
2. Er berechnet $\varphi = (p-1)(q-1)$. Diese Zahl gibt an, wie viele Zahlen kleiner als $n$ zu $n$ teilerfremd sind.
3. Er wählt eine Zahl $e$, die zu $\varphi$ teilerfremd ist.
4. Er berechnet die Zahl $d$ mit

$$
e \cdot d \equiv 1 \pmod{\varphi}
$$

Der öffentliche Schlüssel besteht aus $n$ und $e$, der private aus $d$. Die Nachricht ist eine Zahl $m$ mit $m < n$. Alice verschlüsselt sie zum Geheimtext $c$, und Bob macht das mit seinem privaten Schlüssel wieder rückgängig:

$$
c = m^e \bmod n \qquad\qquad m = c^d \bmod n
$$

Dass hinten wieder $m$ herauskommt, folgt aus einem Satz von Euler. Wer $n$ kennt, aber nicht $p$ und $q$, kann $\varphi$ und damit $d$ nicht berechnen. Dafür müsste er $n$ in seine Primfaktoren zerlegen.

Ein Beispiel mit kleinen Zahlen: Bob wählt $p = 61$ und $q = 53$. Daraus folgen $n = 3233$ und $\varphi = 60 \cdot 52 = 3120$. Mit $e = 17$ ergibt sich $d = 2753$, denn $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$. Alice verschlüsselt $m = 65$ und erhält

$$
c = 65^{17} \bmod 3233 = 2790
$$

Bob rechnet $2790^{2753} \bmod 3233$ und bekommt wieder $65$.

Echte Schlüssel sind viel größer. JavaCrypt nimmt standardmäßig eine Zahl $n$ mit 3072 Bit, das sind rund 900 Dezimalstellen. Außerdem füllt es die Nachricht vor dem Verschlüsseln nach einem festen Verfahren auf (OAEP), damit gleiche Nachrichten nicht den gleichen Geheimtext ergeben. Weil $m < n$ gelten muss, kann RSA nur kurze Stücke verschlüsseln. Das ist der Grund, warum das neue Dateiformat unten zusätzlich AES benutzt.

In JavaCrypt spielt man alle Rollen selbst: Mit `-genkeys` erzeugt man Bobs Schlüsselpaar, mit `-encrypt` und dem öffentlichen Schlüssel verschlüsselt Alice, und mit `-decrypt` und dem privaten Schlüssel liest Bob die Nachricht wieder.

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
