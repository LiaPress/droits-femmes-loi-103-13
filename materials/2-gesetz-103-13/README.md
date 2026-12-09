<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: de
narrator: Deutsch Female
comment:  Modul 2 des Kurses „Droits humains, droits des femmes et Loi 103-13“ – was das Gesetz 103-13 im Dienstalltag von Polizei und Gendarmerie ändert. Entwurf, zunächst auf Deutsch.
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Arabisch    README.ar.md
translation: Englisch    README.en.md
translation: Französisch README.fr.md
-->

# Gesetz 103-13

![Eine ruhige Straße in Fès mit einem blaugrünen Schultor und einem Baum im Morgenlicht.](assets/images/hintergrund-salmas-schule.png)

                                 --{{0}}--
Willkommen zu Modul 2. Sie lernen Salma kennen, eine Lehrerin, die nach ihrer Scheidung bedroht wird. An ihrem Fall erklärt Samira Bennani, was das Gesetz 103-13 für Ihren Dienst bedeutet. Sie tun Dienst als Rachid bei der Gendarmerie oder als Nadia bei der Polizei. Das Modul dauert etwa acht Minuten, danach folgt ein Quiz mit sechs Fragen. Es geht um Drohungen nach einer Trennung, gezeigt wird aber keine Gewalt. Sie können jederzeit anhalten. Und wenn Sie selbst betroffen sind: Sie sind nicht allein. Vertrauliche Hilfe bietet der psychologische Dienst Ihrer Institution, außerdem helfen Beratungsstellen für Frauen.

In diesem Modul lernen Sie Salma kennen, eine Lehrerin, die nach ihrer Scheidung bedroht wird. An ihrem Fall erklärt Samira Bennani, was das Gesetz 103-13 für Ihren Dienst bedeutet. Sie tun Dienst – als Rachid bei der Gendarmerie oder als Nadia bei der Polizei.

* __Dauer:__ etwa 8 Minuten, danach ein Abschlussquiz mit 6 Fragen (bestanden ab 80 %, also 5 richtigen Antworten; beliebig oft wiederholbar).
* __Inhalt:__ Es geht um Drohungen nach einer Trennung. Gezeigt wird keine Gewalt. Sie können jederzeit anhalten – die Geschichte wartet auf Sie.
* __Figuren:__ Salma, Samira Bennani und alle anderen Figuren sind erfunden, zusammengesetzt aus vielen echten Erfahrungen.
* __Wenn Sie selbst betroffen sind:__ Sie sind nicht allein. Vertrauliche Unterstützung bietet der psychologische Dienst Ihrer Institution; außerdem helfen Beratungsstellen für Frauen.

__Bedienung der Geschichte:__

* Weiter: Klick, Leertaste oder Eingabetaste
* Entscheidungen und Fragen: anklicken, mit der Tab-Taste erreichen oder die Tasten 1, 2 und 3 drücken
* 🗣 schaltet das Vorlesen ein und aus, ↶ geht einen Schritt zurück, ↺ beginnt neu
* Esc verlässt die Bühne

Die Geschichte beginnt auf der Seite „Salmas Fall“.

## Salmas Fall

```text @Pixi.story
story modul2 "Salma – Modul 2"
lang de-DE
option tts=on dim=on hint=on
// Samira und das Schutzsymbol stammen aus Modul 1 und liegen lokal im Lernpaket.
bg   empfang assets/images/hintergrund-empfang-schichtende.png alt="Blick über den Schreibtisch zum leeren Besucherstuhl. Spätes Sonnenlicht fällt durch das Fenster in den Empfang."
bg   stadt   assets/images/hintergrund-salmas-schule.png       alt="Eine ruhige Straße in Fès mit einem blaugrünen Schultor und einem Baum im Morgenlicht."
image schuetzen_symbol assets/images/symbol-schuetzen.png type=courseimage height=0.24 y=0.39 alt="Symbol für schützen: ein Schutzschild"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="de-DE Female"
char salma   "Salma"          assets/images/figur-salma.png talk=assets/images/figur-salma-talk.png blink=assets/images/figur-salma-blink.png height=0.82 idle=none color=#a64d29 voice="de-DE Female" pitch=1.05
char gedanke "Ihr Gedanke"    base:man   color=#999999 voice="de-DE" rate=0.9
var rolle = ""

# start
show samira begruessung at center fade 0.6
samira: Willkommen zurück. In Modul 1 haben Sie gesehen: Marokko hat zugesagt, die Rechte von Frauen zu achten, zu schützen und zu gewährleisten.
show samira neutral at center
samira: Heute geht es um das Werkzeug, mit dem das Schützen im Dienst gelingt: das Gesetz 103-13 von 2018.
samira ernst: Sie lernen Salma kennen. Auch ihre Geschichte ist erfunden – zusammengesetzt aus vielen echten Erfahrungen. Es geht um Drohungen nach einer Trennung. Gezeigt wird keine Gewalt. Sie können jederzeit anhalten.
samira: In welcher Rolle tun Sie heute Dienst?
? Als Rachid – Gendarm, 49 Jahre   -> s2 [rolle = "Rachid"]
? Als Nadia – Inspektorin, 34 Jahre -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "Kurz vor Schichtende"
: Sie sind {rolle} und haben Dienst {rolle == "Rachid" ? "bei der Gendarmerie in einer Kleinstadt bei Fès" : "auf einer Polizeiwache in Fès"}. Es ist kurz vor Schichtende.
show salma at center from offright 1s
salma: Ich bin Lehrerin. Seit einem Jahr bin ich geschieden. Er hat das nie hingenommen.
salma: Jeden Abend kamen Nachrichten. Erst Vorwürfe. Dann: „Ich weiß, wo du wohnst.“
salma: Dann stand er vor der Schule. Vor meinen Schülern.
salma: Meine Bankkarte hat er bis heute. Mein Gehalt geht auf ein Konto, an das nur er herankommt.
salma: Ich wollte keinen Ärger. Ich wollte nur, dass es aufhört.
if rolle == "Rachid": gedanke: Geschieden, Lehrerin, sie kommt allein zurecht. Ist das wirklich ein Fall für uns?
if rolle == "Nadia": salma: Ich unterrichte auch Kinder von Polizisten. Bleibt das hier unter uns?
hide salma fade 0.4
call notiz1
-> z1

# notiz1
title "Notizkarte 1 – Was als Gewalt gilt"
show samira notiz-erklaeren at right fade 0.4
samira: Was Salma erlebt, hat einen Namen. Das Gesetz 103-13 beginnt mit einer Begriffsbestimmung.
samira: Gewalt gegen Frauen ist jede Handlung – und auch jedes Unterlassen –, die einer Frau wegen ihres Geschlechts schadet.
samira: Das Gesetz nennt vier Formen: körperlich, sexuell, psychisch und wirtschaftlich.
samira: Wer einer Frau droht, um sie einzuschüchtern, übt psychische Gewalt aus. Wer ihr den Zugang zu ihrem Geld nimmt, übt wirtschaftliche Gewalt aus. Dafür muss sie niemand anfassen.
if rolle == "Rachid": samira notiz-ernst: Sie haben sich gefragt, ob das ein Fall für uns ist. Das Gesetz sagt: ja.
return

# z1
show samira notiz-erklaeren at right
: Welche Formen der Gewalt erkennen Sie in Salmas Fall?
? Nur psychische Gewalt: die Drohnachrichten     -> z1_a
? Psychische und wirtschaftliche Gewalt          -> z1_b
? Noch keine Gewalt – er hat sie nicht angefasst -> z1_c

# z1_a
samira nachdenklich: Die Nachrichten, ja. Und die Bankkarte? Ohne sie kommt Salma nicht an ihr Gehalt. Das ist wirtschaftliche Gewalt.
-> s3

# z1_b
samira freundlich: Genau. Die Drohnachrichten sollen Salma einschüchtern – psychische Gewalt. Die einbehaltene Bankkarte nimmt ihr den Zugang zu ihrem Gehalt – wirtschaftliche Gewalt.
-> s3

# z1_c
samira ernst: Das Gesetz sieht es anders. Gewalt braucht keinen Schlag: Drohungen sind psychische Gewalt, die einbehaltene Bankkarte ist wirtschaftliche Gewalt.
-> s3

# s3
hide samira fade 0.4
call notiz2
-> zs

# notiz2
title "Notizkarte 2 – Was neu strafbar ist"
show samira notiz-erklaeren at right fade 0.4
samira: Das Gesetz hat auch das Strafgesetzbuch geändert. Für Salma heißt das: Droht ein Ehemann oder ein geschiedener Ehemann, verdoppelt sich die Strafe.
title "Seit 2018 neu strafbar" "Zwangsheirat · den Ehepartner aus der Wohnung werfen · eigenes Vermögen verschleudern, um Unterhalt zu umgehen · sexuelle Belästigung im öffentlichen Raum und per Nachricht"
samira: Seit 2018 neu strafbar sind auch: Zwangsheirat, den Ehepartner aus der gemeinsamen Wohnung zu werfen, das eigene Vermögen zu verschleudern, um Unterhalt oder Ansprüche zu umgehen, und sexuelle Belästigung im öffentlichen Raum und per Nachricht.
samira notiz-ernst: Bei sexueller Belästigung verdoppelt sich die Strafe ebenfalls, wenn der Täter ein Arbeitskollege ist – oder jemand, der für Ordnung und Sicherheit sorgt.
samira notiz-erklaeren: Das Gesetz erwartet von uns, dass wir Vorbild sind.
hide samira fade 0.4
return

# zs
show samira notiz-erklaeren at right
: Eine Kollegin von Salma erzählt von ihrer Schwester: Die Familie droht ihr, damit sie einen Mann heiratet, den sie nicht will. Was sagt das Gesetz?
? Eine Familiensache – darüber entscheidet die Familie -> zs_a
? Eine Straftat: Zwang zur Heirat mit Drohungen      -> zs_b
? Keine Straftat, solange niemand geschlagen wird   -> zs_c

# zs_a
samira nachdenklich: So hat man das lange gesehen. Seit 2018 ist Zwangsheirat eine Straftat – auch wenn die Familie dahintersteht.
-> s3b

# zs_b
samira freundlich: Genau. Wer jemanden mit Gewalt oder Drohungen zur Heirat zwingt, macht sich seit 2018 strafbar.
-> s3b

# zs_c
samira ernst: Schläge braucht es nicht. Schon wer mit Drohungen zur Heirat zwingt, macht sich strafbar.
-> s3b

# s3b
hide samira fade 0.4
call notiz3
-> z2

# notiz3
title "Notizkarte 3 – Was Salma schützt"
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
samira notiz-verweisen: Salma will, dass es aufhört. Genau dafür kennt das Gesetz Schutzmaßnahmen.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Die wichtigste für sie ist ein Kontaktverbot: Er darf sie nicht anrufen, ihr nicht schreiben und sich ihr nicht nähern – auf keinem Weg.
samira: Das Verbot kann schon während des Verfahrens gelten, bis das Gericht entschieden hat.
samira: Außerdem kann er förmlich verwarnt werden, seine Drohung nicht wahr zu machen. Er muss sich dann verpflichten, sie nicht anzugreifen.
title "Weitere Schutzmaßnahmen, sofort möglich" "Verbot, über gemeinsames Vermögen zu verfügen · Behandlung im Krankenhaus · Schutzeinrichtung, wenn sie es braucht und will · ein Kind mit der sorgeberechtigten Person in die vom Gericht bestimmte Wohnung zurückbringen"
samira: Sofort möglich ist auch: dem Täter verbieten, über das gemeinsame Vermögen der Eheleute zu verfügen, eine Behandlung im Krankenhaus, eine Schutzeinrichtung, wenn die Frau sie braucht und will, und ein Kind mit der Person, die das Sorgerecht hat, in die Wohnung zurückbringen, die das Gericht bestimmt hat.
return

# z2
show samira notiz-erklaeren at right
: Salma hat eine eigene Wohnung und möchte dort bleiben. Welche Schutzmaßnahme passt am besten zu ihrem Wunsch, dass es aufhört?
? Ein Kontaktverbot: kein Anruf, keine Nachricht, keine Annäherung -> z2_a
? Unterbringung in einer Schutzeinrichtung                         -> z2_b
? Ein gemeinsames Gespräch, damit er sich beruhigt                 -> z2_c

# z2_a
samira freundlich: Genau. Das Kontaktverbot setzt dort an, wo Salma bedrängt wird: bei den Nachrichten und an der Schule.
-> s4

# z2_b
samira nachdenklich: Eine Schutzeinrichtung ist für Frauen da, die sie brauchen und wollen. Salma möchte zu Hause bleiben. Ihr hilft vor allem ein Kontaktverbot.
-> s4

# z2_c
samira ernst: Ein gemeinsames Gespräch bringt sie wieder in Kontakt mit dem Mann, vor dem sie geschützt werden will. Ihr hilft ein Kontaktverbot.
-> s4

# s4
hide samira fade 0.4
call notiz4
-> z3

# notiz4
title "Notizkarte 4 – Wer anordnet und was Sie tun"
show samira notiz-erklaeren at right fade 0.4
samira: Ein Kontaktverbot können wir nicht selbst anordnen. Das tun die Staatsanwaltschaft, der Untersuchungsrichter oder das Gericht.
samira: Die Frau kann es aber selbst beantragen. Dafür muss sie wissen, dass es das gibt.
samira notiz-ernst: Hält er sich nicht an das Kontaktverbot, macht er sich strafbar. Ihm drohen bis zu zwei Jahre Gefängnis.
samira: Ihr Teil ist: aufnehmen, was sie erzählt. Ihr sagen, dass sie ein Kontaktverbot beantragen kann. Und den Fall so weitergeben, wie es Ihre Dienstvorschrift verlangt.
if rolle == "Nadia": samira: Und Salmas Frage nach Vertraulichkeit? Vertraulich heißt nicht, nichts zu tun. Es heißt: Nur die erfahren davon, die es für ihren Schutz wissen müssen.
return

# z3
show samira notiz-erklaeren at right
: Was gehört zu Ihrem Teil, wenn Salma vor Ihnen sitzt?
? Ihr sagen, dass sie ein Kontaktverbot beantragen kann -> z3_a
? Ihren Ex-Mann anrufen und ihm den Kontakt verbieten   -> z3_b
? Abwarten, bis er sie tatsächlich angreift             -> z3_c

# z3_a
samira freundlich: Genau: informieren. Anordnen dürfen Staatsanwaltschaft, Untersuchungsrichter oder Gericht – beantragen darf Salma.
-> s5

# z3_b
samira ernst: Ein Anruf von Ihnen ist kein wirksames Verbot. Er kann Salma sogar gefährden, wenn ihr Ex-Mann dadurch erfährt, dass sie hier war. Ihr Teil ist, Salma zu informieren.
-> s5

# z3_c
samira ernst: Abwarten widerspricht der Pflicht zu schützen. Drohungen sind schon Gewalt. Ihr Teil ist, Salma zu informieren, dass sie ein Kontaktverbot beantragen kann.
-> s5

# s5
hide samira fade 0.4
call notiz5
-> s8

# notiz5
title "Notizkarte 5 – Wohin Salma gehen kann"
show samira notiz-erklaeren at right fade 0.4
samira: Salma muss das nicht allein schaffen. Das Gesetz hat dafür Anlaufstellen für Frauen geschaffen.
samira: Eine davon gibt es {rolle == "Rachid" ? "bei der Gendarmerie royale" : "bei der Sûreté nationale"} – also in Ihrer eigenen Institution. Wo die nächste für Ihre Dienststelle ist, sollten Sie wissen.
samira: Weitere gibt es bei den Gerichten und bei den Diensten für Gesundheit, Jugend und Frauen.
samira: Dort wird sie aufgenommen. Man hört ihr zu, unterstützt sie, zeigt ihr den Weg und begleitet sie.
samira: Wie Sie eine Frau dorthin begleiten, sehen Sie in Modul 3.
hide samira fade 0.4
return

# s8
bg stadt fade 1.5
title "Salma heute"
show salma at center fade 0.8
salma: Ich habe das Kontaktverbot beantragt. Seit ein paar Wochen ist es ruhiger.
salma: Wegen meines Kontos hat mir die Anlaufstelle eine Anwältin genannt.
salma: Geholfen hat mir vor allem ein Satz auf der Wache: „Sie können das beantragen.“ Bis dahin wusste ich nicht, dass ich das darf.
hide salma fade 0.6
show samira rueckblick at right fade 0.5
samira: Drei Fragen helfen Ihnen am Schreibtisch: Welche Gewalt erlebt sie? Welcher Schutz passt? Was sage ich ihr?
samira rueckblick-freundlich: So wird aus der Pflicht zu schützen etwas, das Sie noch heute tun können.
samira rueckblick-freundlich: Und wenn Sie selbst Gewalt erleben oder erlebt haben: Sie sind nicht allein. Vertrauliche Unterstützung bietet der psychologische Dienst Ihrer Institution, außerdem helfen Beratungsstellen für Frauen.
end salma_heute "Salma hat ein Kontaktverbot beantragt."
```

> **Merkhilfe – drei Fragen am Schreibtisch:** Welche Gewalt erlebt sie? · Welcher Schutz passt? · Was sage ich ihr?
>
> **Seit 2018 neu strafbar:** Zwangsheirat · den Ehepartner aus der Wohnung werfen · eigenes Vermögen verschleudern, um Unterhalt zu umgehen · sexuelle Belästigung im öffentlichen Raum und per Nachricht
>
> **Kontaktverbot:** ordnen Staatsanwaltschaft, Untersuchungsrichter oder Gericht an, auch auf Antrag der Frau; ein Verstoß ist strafbar · **Sofort möglich:** förmliche Verwarnung · Verbot, über gemeinsames Vermögen zu verfügen · Behandlung im Krankenhaus · Schutzeinrichtung, wenn sie es braucht und will · ein Kind mit der sorgeberechtigten Person in die vom Gericht bestimmte Wohnung zurückbringen

Nach der Geschichte folgt das Abschlussquiz auf der Seite „Abschlussquiz“.

## Abschlussquiz

Sechs Fragen zu dem, was Sie in Salmas Fall gelernt haben – mit neuen Beispielen. Bestanden ist das Quiz ab 5 von 6 richtigen Antworten (80 %). Sie können es beliebig oft wiederholen. Mit ▶ lassen Sie sich jede Frage samt Antworten vorlesen.

    {{|>}}
*****
**1.** Ein Mann nimmt seiner Frau jeden Monat ihren Lohn ab und gibt ihr nur Geld für Einkäufe. Welche Form der Gewalt ist das nach dem Gesetz 103-13?

<!-- data-solution-button="false" -->
- [( )] körperliche Gewalt
- [( )] sexuelle Gewalt
- [(X)] wirtschaftliche Gewalt
****************************************
**Wirtschaftliche Gewalt:** Er greift in ihre wirtschaftlichen Rechte ein. Anfassen muss er sie dafür nicht.
****************************************
*****

    {{|>}}
*****
**2.** Eine junge Frau erzählt: Ihr Vater und ihr Onkel drohen ihr, damit sie einen Mann heiratet, den sie nicht will. Was ist das?

<!-- data-solution-button="false" -->
- [( )] eine Straftat: den Ehepartner aus der Wohnung werfen
- [(X)] eine Straftat: Zwangsheirat mit Drohungen
- [( )] eine Familiensache, die nicht strafbar ist
****************************************
**Zwangsheirat:** Seit dem Gesetz 103-13 ist es strafbar, jemanden mit Gewalt oder Drohungen zur Heirat zu zwingen.
****************************************
*****

    {{|>}}
*****
**3.** Eine Frau berichtet, ihr Mann wolle das gemeinsame Haus heimlich verkaufen, um ihr zu schaden. Welche Schutzmaßnahme passt?

<!-- data-solution-button="false" -->
- [( )] ihm verbieten, sie anzurufen oder sich ihr zu nähern
- [( )] sie in einer Schutzeinrichtung unterbringen, weg vom Haus
- [(X)] ihm verbieten, über das gemeinsame Vermögen zu verfügen
****************************************
**Vermögen sichern:** Das Gesetz sieht als sofortige Schutzmaßnahme vor, dem Täter zu verbieten, über das gemeinsame Vermögen der Eheleute zu verfügen.
****************************************
*****

    {{|>}}
*****
**4.** Eine Frau kann nach einem Angriff nicht nach Hause zurück und möchte an einen sicheren Ort. Welche Schutzmaßnahme passt?

<!-- data-solution-button="false" -->
- [(X)] sie in einer Schutzeinrichtung unterbringen
- [( )] den Täter förmlich verwarnen lassen, sie nicht anzugreifen
- [( )] ein Kontaktverbot gegen den Täter beantragen
****************************************
**Schutzeinrichtung:** Sie ist für Frauen da, die sie brauchen und wollen. Diese Frau will es ausdrücklich.
****************************************
*****

    {{|>}}
*****
**5.** Ein Kollege sagt: „Das Kontaktverbot sprechen wir einfach selbst aus.“ Wer kann es während des Verfahrens anordnen?

<!-- data-solution-button="false" -->
- [( )] die Dienststelle von Polizei oder Gendarmerie, bei der die Anzeige eingeht
- [( )] die Anlaufstelle für Frauen bei Polizei oder Gendarmerie
- [(X)] die Staatsanwaltschaft, der Untersuchungsrichter oder das Gericht
****************************************
**Staatsanwaltschaft, Untersuchungsrichter oder Gericht.** Die Frau kann es beantragen. Ihr Teil ist, ihr das zu sagen.
****************************************
*****

    {{|>}}
*****
**6.** Zum Schluss ein Fall: Eine Frau zeigt Ihnen Nachrichten ihres früheren Verlobten: „Ich mache dein Leben kaputt.“ Sie will keine große Sache, nur Ruhe. Was tun Sie?

<!-- data-solution-button="false" -->
- [( )] Ich rate ihr, seine Nummer zu sperren – solange er nicht angreift, ist es kein Fall für uns.
- [(X)] Ich nehme die Drohungen auf und sage ihr, dass sie ein Kontaktverbot beantragen kann.
- [( )] Ich rufe ihn an, verwarne ihn selbst und sage ihm, dass er sie in Ruhe lassen soll.
****************************************
**Aufnehmen und informieren.** Drohungen sind schon Gewalt. Eine förmliche Verwarnung ist eine Schutzmaßnahme nach dem Gesetz, kein privater Anruf; ein eigener Anruf ist kein wirksames Verbot und kann sie gefährden. Nennen Sie ihr auch die Anlaufstelle für Frauen.
****************************************
*****

## Quellen

1. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes, Dahir n° 1-18-19 du 22 février 2018; französische Fassung im Bulletin Officiel n° 6688 vom 05.07.2018, S. 1384. Text des Justizministeriums: https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — Art. 1 (Formen der Gewalt), Art. 5 (neue Artikel 88-1, 88-3, 323-1, 323-2, 429-1, 480-1, 503-1-1, 503-2-1, 526-1 des Strafgesetzbuchs), Art. 8 (Art. 82-5-2 der Strafprozessordnung: sofortige Schutzmaßnahmen), Art. 9–10 (Anlaufstellen für Frauen), Art. 18 (Inkrafttreten sechs Monate nach Veröffentlichung)
2. Code pénal (Dahir n° 1-59-413 du 26 novembre 1962), Abschnitt „Des menaces“ — https://adala.justice.gov.ma/api/uploads/2025/01/07/code%20penal-1736256380053.pdf — Art. 425–429 (Drohungen: schriftlich mit einem Verbrechen gegen Personen oder Eigentum, Art. 425; mit Forderung oder Bedingung, Art. 426; mündlich mit Forderung oder Bedingung, Art. 427; andere Drohungen mit Forderung oder Bedingung, Art. 429); Art. 429-1 aus dem Gesetz 103-13 verdoppelt diese Strafen u. a., wenn der Ehemann, der geschiedene Ehemann oder der Verlobte droht
3. Durchführungsdekret Nr. 2-18-856 vom 10.04.2019 (Anlaufstellen für Frauen; französisch im Bulletin Officiel n° 6796 vom 18.07.2019, S. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf
4. Human Rights Watch: Morocco: New Violence Against Women Law (26.02.2018) — https://www.hrw.org/news/2018/02/26/morocco-new-violence-against-women-law
