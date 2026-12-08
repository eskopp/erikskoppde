---
title: 'RSA: Die Mathematik hinter dem öffentlichen Schlüssel'
description: 'Eine vollständige Herleitung des RSA-Verfahrens mit Beweis des kleinen Satzes von Fermat, Korrektheitsbeweis und Rechenbeispiel, dazu die Frage, warum der private Schlüssel geheim bleibt.'
pubDate: 2026-12-08
tags: ['Kryptografie', 'Mathe']
sections: ['blog']
draft: true
math: true
---

RSA ist ein asymmetrisches Verschlüsselungsverfahren und nach seinen Entwicklern Rivest, Shamir und Adleman benannt. Wer den öffentlichen Schlüssel kennt, kann verschlüsseln. Entschlüsseln kann nur, wer den privaten Schlüssel besitzt. Dieser Artikel leitet das Verfahren aus der Zahlentheorie her und beweist, dass die Entschlüsselung die Nachricht wieder herstellt. Er ergänzt den Artikel über [JavaCrypt](/posts/javacrypt/), in dem das Verfahren nur als Bild mit Alice und Bob vorkommt.

## Rechnen mit Resten

Für ganze Zahlen $a$, $b$ und eine natürliche Zahl $n$ schreibt man $a \equiv b \pmod{n}$, wenn $n$ die Differenz $a - b$ teilt. Mit $a \bmod n$ ist der Rest von $a$ bei Division durch $n$ gemeint, also die Zahl in $\{0, \dots, n-1\}$, die zu $a$ kongruent ist. Zum Beispiel ist $17 \bmod 5 = 2$.

Summen und Produkte darf man vor oder nach der Restbildung ausführen. Deshalb lässt sich auch $a^k \bmod n$ rechnen, ohne dass die Zahlen riesig werden.

Zwei Zahlen $a$ und $n$ heißen teilerfremd, wenn $\operatorname{ggT}(a, n) = 1$ gilt. Dann gibt es nach dem Lemma von Bézout ganze Zahlen $x$ und $y$ mit

$$
x a + y n = 1,
$$

und $x$ ist ein Inverses von $a$ modulo $n$, denn $x a \equiv 1 \pmod{n}$. Der erweiterte euklidische Algorithmus berechnet $x$ und $y$.

## Der kleine Satz von Fermat

**Satz.** Ist $p$ eine Primzahl und $a$ eine ganze Zahl, die nicht durch $p$ teilbar ist, so gilt

$$
a^{p-1} \equiv 1 \pmod{p}.
$$

**Beweis.** Betrachte die $p-1$ Zahlen $a, 2a, 3a, \dots, (p-1)a$. Keine davon ist durch $p$ teilbar, und sie sind modulo $p$ paarweise verschieden: Aus $ia \equiv ja \pmod{p}$ folgt, weil $a$ modulo $p$ ein Inverses hat, $i \equiv j \pmod{p}$. Die Reste dieser Zahlen sind also genau die Zahlen $1, 2, \dots, p-1$ in anderer Reihenfolge. Multipliziert man alle, erhält man

$$
a^{p-1} \cdot (p-1)! \equiv (p-1)! \pmod{p}.
$$

Da $(p-1)!$ zu $p$ teilerfremd ist, darf man es kürzen, und es bleibt $a^{p-1} \equiv 1 \pmod{p}$. $\square$

**Folgerung.** Für jede ganze Zahl $a$ gilt $a^p \equiv a \pmod{p}$. Ist $a$ ein Vielfaches von $p$, sind beide Seiten $0$. Sonst multipliziert man die Aussage des Satzes mit $a$.

## Schlüsselerzeugung

Bob erzeugt sein Schlüsselpaar so:

1. Er wählt zwei verschiedene große Primzahlen $p$ und $q$ und berechnet $n = p \cdot q$.
2. Er berechnet $\varphi = (p-1)(q-1)$.
3. Er wählt eine Zahl $e$ mit $1 < e < \varphi$ und $\operatorname{ggT}(e, \varphi) = 1$.
4. Er bestimmt $d$ mit

$$
e \cdot d \equiv 1 \pmod{\varphi}.
$$

Der öffentliche Schlüssel ist das Paar $(n, e)$, der private ist $d$.

Zu $\varphi$: Von den Zahlen $1, \dots, n$ sind $q$ durch $p$ teilbar, $p$ durch $q$ teilbar, und nur $n$ selbst durch beide. Zu $n$ teilerfremd sind also $n - p - q + 1 = (p-1)(q-1)$ Zahlen. Das ist der Wert der eulerschen Funktion $\varphi(n)$ für ein solches Produkt.

Das gesuchte $d$ existiert, weil $e$ zu $\varphi$ teilerfremd ist. Es ist das Inverse von $e$ modulo $\varphi$ und lässt sich mit dem erweiterten euklidischen Algorithmus berechnen.

## Verschlüsseln und Entschlüsseln

Die Nachricht ist eine Zahl $m$ mit $0 \le m < n$. Alice verschlüsselt mit dem öffentlichen Schlüssel, Bob entschlüsselt mit dem privaten:

$$
c = m^e \bmod n \qquad\qquad m' = c^d \bmod n
$$

## Korrektheit

**Satz.** Für alle $m$ mit $0 \le m < n$ ist $m' = m$.

**Beweis.** Wegen $e d \equiv 1 \pmod{\varphi}$ gibt es ein $k \ge 0$ mit $e d = 1 + k (p-1)(q-1)$. Es genügt zu zeigen, dass $m^{ed} \equiv m$ sowohl modulo $p$ als auch modulo $q$ gilt.

_Modulo $p$:_ Ist $m$ durch $p$ teilbar, sind beide Seiten $0$. Sonst folgt mit dem kleinen Satz von Fermat

$$
m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1^{k(q-1)} = m \pmod{p}.
$$

_Modulo $q$:_ Dasselbe Argument mit vertauschten Rollen von $p$ und $q$.

Damit teilen $p$ und $q$ beide die Differenz $m^{ed} - m$. Weil $p$ und $q$ verschiedene Primzahlen sind, teilt auch ihr Produkt $n$ diese Differenz, also $m^{ed} \equiv m \pmod{n}$. Da $0 \le m < n$ ist, ist $m$ der Rest, und es gilt $m' = m$. $\square$

Der Beweis kommt ohne die Annahme aus, dass $m$ zu $n$ teilerfremd ist. Das ist wichtig, denn bei einer beliebigen Nachricht lässt sich das nicht ausschließen.

## Ein Rechenbeispiel

Bob wählt $p = 61$ und $q = 53$. Daraus folgen $n = 3233$ und $\varphi = 60 \cdot 52 = 3120$. Er wählt $e = 17$.

**Das Inverse $d$.** Der euklidische Algorithmus für $3120$ und $17$ liefert

$$
\begin{aligned}
3120 &= 183 \cdot 17 + 9,\\
17 &= 1 \cdot 9 + 8,\\
9 &= 1 \cdot 8 + 1.
\end{aligned}
$$

Rückwärts eingesetzt ergibt das $1 = 9 - 8 = 2 \cdot 9 - 17 = 2 \cdot 3120 - 367 \cdot 17$. Modulo $3120$ ist also $17 \cdot (-367) \equiv 1$, und mit $-367 \equiv 2753$ ist $d = 2753$. Probe: $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$.

**Verschlüsseln.** Alice will $m = 65$ schicken. Zur Berechnung von $65^{17} \bmod 3233$ quadriert sie wiederholt, immer modulo $3233$:

$$
65^1 \equiv 65, \quad 65^2 \equiv 992, \quad 65^4 \equiv 1232, \quad 65^8 \equiv 1547, \quad 65^{16} \equiv 789.
$$

Wegen $17 = 16 + 1$ ist $c \equiv 789 \cdot 65 = 51285 \equiv 2790 \pmod{3233}$.

**Entschlüsseln.** Bob berechnet $2790^{2753} \bmod 3233$ auf dieselbe Weise und erhält wieder $65$.

Dieses Verfahren heißt Square-and-Multiply. Es braucht für einen Exponenten mit $b$ Bit etwa $b$ Quadrierungen und höchstens ebenso viele Multiplikationen. Bei einem Schlüssel mit 3072 Bit sind das einige tausend Rechenschritte statt einer unvorstellbar großen Zahl.

## Warum der private Schlüssel geheim bleibt

Wer nur $(n, e)$ kennt, müsste $d$ bestimmen. Dafür braucht man $\varphi$. Aus $\varphi$ und $n$ lassen sich $p$ und $q$ aber direkt berechnen, denn

$$
p + q = n - \varphi + 1, \qquad p \cdot q = n,
$$

also sind $p$ und $q$ die Lösungen von $x^2 - (n - \varphi + 1)\,x + n = 0$. Im Beispiel ist $p + q = 3233 - 3120 + 1 = 114$, die Gleichung lautet $x^2 - 114x + 3233 = 0$, ihre Diskriminante ist $114^2 - 4 \cdot 3233 = 64$, und die Lösungen sind $(114 \pm 8)/2 = 61$ und $53$. Wer $\varphi$ kennt, hat $n$ also faktorisiert.

Die Sicherheit beruht deshalb darauf, dass sich eine große Zahl $n$ nicht in ihre Primfaktoren zerlegen lässt. Zwei Einschränkungen gehören dazu:

- Es ist nicht bewiesen, dass jeder Angriff auf RSA eine Faktorisierung erfordert. Bekannt ist nur, dass es dafür bisher keinen anderen praktikablen Weg gibt.
- Ein effizientes klassisches Faktorisierungsverfahren ist nicht bekannt. Das beste bekannte Verfahren, das Zahlkörpersieb, ist schneller als Ausprobieren, aber für große $n$ immer noch unbrauchbar langsam. Deshalb sind heute Schlüssel von 3072 Bit üblich, das sind rund 925 Dezimalstellen für $n$. Auf einem ausreichend großen Quantencomputer ließe sich nach dem Algorithmus von Shor effizient faktorisieren, so einen Rechner gibt es bisher nicht.

## Was in der Praxis dazukommt

Das hier beschriebene „Lehrbuch-RSA“ ist als Verschlüsselung nicht brauchbar. Es ist deterministisch: Dieselbe Nachricht ergibt immer denselben Geheimtext. Es ist außerdem formbar, denn aus $c$ lässt sich ohne Kenntnis von $m$ ein Geheimtext zu $2m$ bilden, nämlich $c \cdot 2^e \bmod n$. Deshalb wird die Nachricht vor dem Verschlüsseln mit zufälligen Anteilen aufgefüllt. Das gängige Verfahren dafür heißt OAEP.

Die Länge ist ein zweites Problem. Wegen $m < n$ und des Paddings kann RSA nur kurze Daten verschlüsseln und ist im Vergleich zu symmetrischen Verfahren langsam. Praktische Programme verschlüsseln daher die eigentlichen Daten mit einem symmetrischen Verfahren wie AES und nutzen RSA nur, um den kurzen AES-Schlüssel zu übertragen. So macht es auch JavaCrypt mit RSA-OAEP und einem Schlüssel von 3072 Bit.
