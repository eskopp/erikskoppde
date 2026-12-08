---
title: 'RSA: Die Mathematik hinter dem öffentlichen Schlüssel'
description: 'Wie aus zwei Primzahlen ein Schlüsselpaar wird, mit dem Alice Bob etwas schicken kann, das nur Bob lesen kann, und ein Rechenbeispiel mit kleinen Zahlen.'
pubDate: 2026-12-08
tags: ['Kryptografie', 'Mathe']
sections: ['blog']
draft: true
math: true
---

Entwurf, aus dem Artikel über JavaCrypt herausgenommen, damit dieser nicht von der Herleitung unterbrochen wird.

Alice will Bob eine geheime Nachricht schicken. Bob erzeugt ein Schlüsselpaar und gibt den öffentlichen Schlüssel an Alice. Wie dieses Schlüsselpaar entsteht und warum es funktioniert, steht hier.

## Die Mathematik dahinter

Bobs Schlüsselpaar entsteht in vier Schritten. Mit $\bmod$ ist der Rest einer Division gemeint, zum Beispiel $17 \bmod 5 = 2$.

1. Bob wählt zwei große Primzahlen $p$ und $q$ und berechnet $n = p \cdot q$.
2. Er berechnet $\varphi = (p-1)(q-1)$. Diese Zahl gibt an, wie viele Zahlen kleiner als $n$ zu $n$ teilerfremd sind.
3. Er wählt eine Zahl $e$ mit $1 < e < \varphi$, die zu $\varphi$ teilerfremd ist.
4. Er berechnet die Zahl $d$ mit

$$
e \cdot d \equiv 1 \pmod{\varphi}
$$

Der öffentliche Schlüssel besteht aus $n$ und $e$, der private aus $d$. Die Nachricht ist eine Zahl $m$ mit $m < n$. Alice verschlüsselt sie zum Geheimtext $c$, und Bob macht das mit seinem privaten Schlüssel wieder rückgängig:

$$
c = m^e \bmod n \qquad\qquad m = c^d \bmod n
$$

Dass hinten wieder $m$ herauskommt, folgt aus dem kleinen Satz von Fermat, angewendet auf $p$ und $q$. Aus $n$ und $\varphi$ lassen sich $p$ und $q$ direkt berechnen. Wer $\varphi$ und damit $d$ bestimmen will, muss $n$ also in seine Primfaktoren zerlegen. Für sehr große $n$ ist das nach heutigem Kenntnisstand nicht effizient möglich.

Ein Beispiel mit kleinen Zahlen: Bob wählt $p = 61$ und $q = 53$. Daraus folgen $n = 3233$ und $\varphi = 60 \cdot 52 = 3120$. Mit $e = 17$ ergibt sich $d = 2753$, denn $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$. Alice verschlüsselt $m = 65$ (es gilt $m < n$) und erhält

$$
c = 65^{17} \bmod 3233 = 2790
$$

Bob rechnet $2790^{2753} \bmod 3233$ und bekommt wieder $65$.

Echte Schlüssel sind viel größer. JavaCrypt nimmt standardmäßig eine Zahl $n$ mit 3072 Bit, das sind rund 925 Dezimalstellen. Außerdem füllt es die Nachricht vor dem Verschlüsseln nach einem festen Verfahren auf (OAEP), damit gleiche Nachrichten nicht den gleichen Geheimtext ergeben. Weil $m < n$ gelten muss, kann RSA nur kurze Stücke verschlüsseln. Das ist der Grund, warum JavaCrypt in seinem Dateiformat zusätzlich AES benutzt.
