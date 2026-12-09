<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: de
narrator: Deutsch Female
comment:  Modul 3 des Kurses „Droits humains, droits des femmes et Loi 103-13“ – der nächste Schritt im Erstkontakt mit einer Frau, die Gewalt erlebt hat. Entwurf, zunächst auf Deutsch.
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Arabisch    README.ar.md
translation: Englisch    README.en.md
translation: Französisch README.fr.md
-->

# Praxis der Betreuung

![Ein Schreibtisch und ein leerer Besucherstuhl im warm beleuchteten Empfang einer Dienststelle. Vor dem Fenster dämmert es.](assets/images/hintergrund-empfang-abend.jpg)

                                 --{{0}}--
Willkommen zu Modul 3. Sie lernen Imane kennen. Sie kommt am Abend mit ihrem Bruder auf die Dienststelle. Sie tun Dienst als Rachid bei der Gendarmerie oder als Nadia bei der Polizei und entscheiden, was als Nächstes geschieht. Das Modul dauert etwa acht Minuten, danach folgt ein Quiz mit sechs Fragen. Es geht um Gewalt in der Ehe. Eine Frau erzählt, dass ihr Mann sie gewürgt und ihr mit dem Tod gedroht hat. Gezeigt wird keine Gewalt. Sie können jederzeit anhalten. Und wenn Sie selbst betroffen sind: Sie sind nicht allein. Vertrauliche Hilfe bietet der psychologische Dienst Ihrer Institution, außerdem helfen Beratungsstellen für Frauen und das Hilfetelefon für Frauen 8350.

In diesem Modul lernen Sie Imane kennen. Sie kommt am Abend mit ihrem Bruder auf die Dienststelle. Sie tun Dienst – als Rachid bei der Gendarmerie oder als Nadia bei der Polizei – und entscheiden, was als Nächstes geschieht.

* __Dauer:__ etwa 8 Minuten, danach ein Abschlussquiz mit 6 Fragen (bestanden ab 80 %, also 5 richtigen Antworten; beliebig oft wiederholbar).
* __Inhalt:__ Es geht um Gewalt in der Ehe. Eine Frau erzählt, dass ihr Mann sie gewürgt und ihr mit dem Tod gedroht hat. Gezeigt wird keine Gewalt. Sie können jederzeit anhalten – die Geschichte wartet auf Sie.
* __Figuren:__ Imane, ihr Bruder Karim, Samira Bennani und alle anderen Figuren sind erfunden, zusammengesetzt aus vielen echten Erfahrungen.
* __Grundlage:__ gute Praxis nach dem Leitfaden der Vereinten Nationen für Polizei und Justiz und das Gesetz 103-13. Was Ihre Dienstvorschrift genauer regelt, gilt vorrangig.
* __Wenn Sie selbst betroffen sind:__ Sie sind nicht allein. Vertrauliche Unterstützung bietet der psychologische Dienst Ihrer Institution; außerdem helfen Beratungsstellen für Frauen und das Hilfetelefon für Frauen 8350 (rund um die Uhr).

__Bedienung der Geschichte:__

* Weiter: Klick, Leertaste oder Eingabetaste
* Entscheidungen: anklicken, mit der Tab-Taste erreichen oder die Tasten 1 und 2 drücken
* 🗣 schaltet das Vorlesen ein und aus, ↶ geht einen Schritt zurück, ↺ beginnt neu
* Esc verlässt die Bühne

Die Geschichte beginnt auf der Seite „Imanes Abend“.

## Imanes Abend

```text @Pixi.story
story modul3 "Imane – Modul 3"
lang de-DE
option tts=on dim=on hint=on
// Samira und die Symbole stammen aus Modul 1 und liegen lokal im Lernpaket.
bg   empfang   assets/images/hintergrund-empfang-abend.jpg       alt="Blick über den Schreibtisch zum Besucherstuhl. Drinnen brennt warmes Licht, draußen dämmert es."
bg   gespraech assets/images/hintergrund-gespraechsraum-abend.jpg alt="Ein ruhiger Gesprächsraum mit geschlossener Tür, zwei Stühlen und einer Wasserkaraffe. Am Fenster ist der Abendhimmel zu sehen."
bg   stadt     assets/images/hintergrund-imanes-quartier.jpg     alt="Eine ruhige Gasse im Morgenlicht mit einem kleinen Laden und einer blaugrünen Markise."
image achten_symbol         assets/images/symbol-achten.png         type=courseimage height=0.24 y=0.39 alt="Symbol für achten: eine offene Hand"
image schuetzen_symbol      assets/images/symbol-schuetzen.png      type=courseimage height=0.24 y=0.39 alt="Symbol für schützen: ein Schutzschild"
image gewaehrleisten_symbol assets/images/symbol-gewaehrleisten.png type=courseimage height=0.24 y=0.39 alt="Symbol für gewährleisten: eine offene Tür mit Licht"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="de-DE Female"
char imane   "Imane"          type=courseportrait portrait=imane height=0.79 idle=none color=#a64d29 voice="de-DE Female" pitch=1.1
char karim   "Karim"          type=courseportrait portrait=karim height=0.82 idle=none color=#8a7a5a voice="de-DE Male" pitch=0.9
char ich     "Sie"            base:man   color=#555555 voice="de-DE" pitch=0.95
char gedanke "Ihr Gedanke"    base:man   color=#999999 voice="de-DE" rate=0.9
var rolle = ""
var achten = 0
var schuetzen = 0
var gewaehrleisten = 0

# start
show samira begruessung at center fade 0.6
samira: Willkommen zu Modul 3. Sie kennen die drei Pflichten – achten, schützen, gewährleisten – und das Gesetz 103-13 mit seinen Anlaufstellen für Frauen.
show samira neutral at center
samira: Heute geht es um die wenigen Minuten, in denen eine Frau vor Ihnen steht. Was ist der nächste Schritt?
samira ernst: Sie lernen Imane kennen. Auch ihre Geschichte ist erfunden – zusammengesetzt aus vielen echten Erfahrungen. Es geht um Gewalt in der Ehe: Imane erzählt von Würgen und einer Morddrohung. Gezeigt wird keine Gewalt. Sie können jederzeit anhalten.
samira: In welcher Rolle tun Sie heute Dienst?
? Als Rachid – Gendarm, 49 Jahre   -> s2 [rolle = "Rachid"]
? Als Nadia – Inspektorin, 34 Jahre -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "Ein Abend im Frühling"
: Sie sind {rolle} und haben Abenddienst {rolle == "Rachid" ? "bei der Gendarmerie in einer Kleinstadt bei Fès" : "auf einer Polizeiwache in Fès"}. Eine junge Frau und ein Mann treten an Ihren Schreibtisch.
show karim at 25% fade 0.5
show imane at 54% fade 0.5
karim: Guten Abend. Ich bin Karim, ihr Bruder. Mein Schwager hat heute die Nerven verloren.
karim: Wir klären das in der Familie. Sie braucht nur ein Papier, damit er sieht, dass es ernst ist.
: Imane sagt nichts. Sie zieht den Ärmel über ihr Handgelenk.
if rolle == "Rachid": gedanke: Der Bruder ist da. Die Familie kümmert sich. Ist das nicht genug?
if rolle == "Nadia": gedanke: Die Wache ist voll. Der Bruder redet klar – das spart Zeit.
-> d1

# d1
: Imane steht vor Ihrem Schreibtisch, Karim neben ihr. Was tun Sie?
? Ich bitte Karim, draußen zu warten, und spreche mit Imane allein. -> s3a [achten += 1]
? Ich lasse Karim erzählen – er kennt die Lage und spricht für beide. -> s3b
hotspot 0.72,0.08,0.22,0.30 -> pause1 "Fenster – kurz durchatmen"

# pause1
: Sie können jederzeit unterbrechen. Die Geschichte wartet hier auf Sie.
-> d1

# notiz1
title "Notizkarte 1 – achten: allein und ohne Druck"
hide imane fade 0.3
hide karim fade 0.3
show achten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if achten == 1: samira notiz-verweisen: Sie haben Imane die Möglichkeit gegeben, für sich selbst zu sprechen. Achten heißt: Sie ist eine erwachsene Frau, nicht der Fall ihrer Familie.
if achten == 0: samira notiz-verweisen-ernst: Karim meint es gut. Aber solange er spricht, hören Sie nicht Imane. Achten heißt: Sie spricht für sich selbst.
hide achten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Gute Praxis heißt: Eine Frau soll an einem sicheren, vertraulichen Ort erzählen können.
samira: Sie bestimmt, wer dabei ist – auch wenn es die eigene Familie ist. Hören Sie zu, ohne zu urteilen.
samira: Und fragen Sie so, dass sie ihre Geschichte möglichst nur einmal erzählen muss. Jedes weitere Mal tut wieder weh.
hide samira fade 0.4
return

# s3a
call notiz1
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
if rolle == "Rachid": ich: Ihr Bruder wartet draußen. Wenn Sie lieber mit einer Frau sprechen, versuche ich, eine Kollegin zu erreichen.
if rolle == "Nadia": ich: Ihr Bruder wartet draußen. Hier hört uns niemand zu.
imane: Es war nicht nur ein Streit. Seine Hände waren an meinem Hals. Ich habe keine Luft bekommen.
imane: Er sagt: Wenn du gehst, bringe ich dich um. Seit ich wieder arbeite, wird es schlimmer.
imane: Mein Sohn ist bei meiner Mutter. Er ist vier.
imane: Ich brauche nur ein Attest, oder? Dann gehe ich.
-> d2a

# d2a
if rolle == "Rachid": gedanke: Ohne Attest keine Akte. So haben wir das immer gemacht.
if rolle == "Nadia": gedanke: Ein Attest kann sie morgen bringen. Heute ist es spät.
: Imane will gehen. Was tun Sie?
? Ich frage nach der Gefahr und sorge dafür, dass sie heute versorgt wird. -> s4a [schuetzen += 1]
? Ich sage ihr: „Kommen Sie morgen mit einem ärztlichen Attest wieder.“    -> s4b
hotspot 0.72,0.08,0.22,0.30 -> pause2a "Fenster – kurz durchatmen"

# pause2a
: Sie können jederzeit unterbrechen. Die Geschichte wartet hier auf Sie.
-> d2a

# s3b
call notiz1
show karim at 25% fade 0.4
show imane at 54% fade 0.4
karim: Ein Streit unter Eheleuten. Er hat sie geschubst. Nichts Schlimmes.
karim: Wenn das die Leute erfahren … Wir wollen nur, dass er sich beruhigt.
: Imane schaut auf den Boden. Sie hat noch kein Wort gesagt.
-> d2b

# d2b
if rolle == "Rachid": gedanke: Geschubst. Das kommt in den besten Familien vor.
if rolle == "Nadia": gedanke: Draußen warten noch drei Leute.
: Was tun Sie?
? Ich bitte Imane in einen ruhigen Raum und frage sie selbst nach der Gefahr. -> s4c [schuetzen += 1]
? Ich notiere „Streit unter Eheleuten“ und rate ihr, mit einem Attest wiederzukommen. -> s4d
hotspot 0.72,0.08,0.22,0.30 -> pause2b "Fenster – kurz durchatmen"

# pause2b
: Sie können jederzeit unterbrechen. Die Geschichte wartet hier auf Sie.
-> d2b

# notiz2
title "Notizkarte 2 – schützen: Gefahr erfragen, nicht wegschicken"
hide imane fade 0.3
hide karim fade 0.3
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if schuetzen == 1: samira notiz-verweisen: Sie haben nach der Gefahr gefragt, bevor Imane gegangen ist. Das schützt sie.
if schuetzen == 0: samira notiz-verweisen-ernst: Ein Attest ist wichtig. Aber wer weggeschickt wird, kommt oft nicht wieder.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
title "Ernste Warnzeichen" "Würgen · Drohung, sie zu töten · eine Waffe · die Gewalt nimmt zu · sie will sich trennen"
samira: Manche Zeichen sind besonders ernst: Würgen. Die Drohung, sie zu töten. Eine Waffe. Gewalt, die zunimmt. Und die Zeit, in der eine Frau sich trennen will.
samira notiz-ernst: Würgen sieht man oft kaum. Trotzdem ist es eines der stärksten Zeichen dafür, dass ein Mann später töten könnte.
samira: Fragen Sie danach. Fragen Sie, wo die Kinder sind – und wo sie heute Nacht sicher ist: bei Verwandten, denen sie vertraut, oder in einer Schutzeinrichtung.
samira notiz-ernst: Niemand soll warten müssen oder weggeschickt werden, bevor wir zuhören.
samira: Das Attest bekommt sie in der Anlaufstelle im Krankenhaus. Dort wird sie behandelt und untersucht. Das Attest sollte für sie kostenlos sein.
hide samira fade 0.4
return

# s4a
call notiz2
show imane at center
ich: Hat er Ihnen schon einmal so gedroht? Gibt es zu Hause eine Waffe?
imane: Ein Messer hatte er schon einmal in der Hand. Seitdem schlafe ich schlecht.
: Sie sorgen dafür, dass Imane heute Abend noch im Krankenhaus untersucht wird. Bevor sie aufbricht, sagt sie:
-> s5

# s4b
call notiz2
show imane at center
imane: Morgen. Gut.
: Imane steht auf. Draußen wartet Karim. Sie wissen nicht, wo sie heute Nacht schläft. An der Tür dreht sie sich noch einmal um:
-> s5

# s4c
call notiz2
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
imane: Es war nicht nur geschubst. Seine Hände waren an meinem Hals.
imane: Er sagt: Wenn du gehst, bringe ich dich um. Mein Sohn ist bei meiner Mutter.
: Sie sorgen dafür, dass Imane heute Abend noch im Krankenhaus untersucht wird. Bevor sie aufbricht, sagt sie:
-> s5

# s4d
call notiz2
show karim at 25% fade 0.4
show imane at 54% fade 0.4
: Sie notieren „Streit unter Eheleuten“. Karim nickt zufrieden und geht zur Tür. Imane folgt ihm, dann bleibt sie stehen:
hide karim fade 0.3
-> s5

# s5
show imane at center
imane: Eine Anzeige will ich nicht. Er ist der Vater meines Sohnes.
if rolle == "Nadia": imane: Muss mein Bruder alles erfahren?
if rolle == "Rachid": gedanke: Keine Anzeige, keine Akte. Dann ist es ihre Sache.
if rolle == "Nadia": gedanke: Ohne Anzeige wird es eine Akte, die niemand liest.
: Imane wendet sich zur Tür. Was tun Sie?
? Ich respektiere das, halte fest, was sie erzählt hat, und verbinde sie mit der Anlaufstelle. -> s5_ok [gewaehrleisten += 1]
? Ich sage ihr ehrlich: „Ohne Anzeige können wir nichts für Sie tun.“                     -> s5_nein
hotspot 0.72,0.08,0.22,0.30 -> pause3 "Fenster – kurz durchatmen"

# pause3
: Sie können jederzeit unterbrechen. Die Geschichte wartet hier auf Sie.
-> s5

# s5_ok
ich: Sie müssen heute keine Anzeige erstatten. Ich schreibe auf, was Sie mir gesagt haben. Das bleibt, wenn Sie sich später anders entscheiden.
ich: Ich verbinde Sie jetzt mit der Anlaufstelle für Frauen. Dort erklärt man Ihnen, welchen Schutz es gibt.
if rolle == "Nadia": ich: Ihr Bruder erfährt es nicht von uns.
call notiz3
-> ende

# s5_nein
imane: Dann gehe ich.
: Imane geht hinaus. Draußen wartet Karim.
call notiz3
-> ende

# notiz3
title "Notizkarte 3 – gewährleisten: ein nächster Schritt, auch ohne Anzeige"
hide imane fade 0.3
hide karim fade 0.3
show gewaehrleisten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if gewaehrleisten == 1: samira notiz-verweisen: Imane geht nicht mit leeren Händen. Sie hat einen nächsten Schritt.
if gewaehrleisten == 0: samira notiz-verweisen-ernst: „Ohne Anzeige können wir nichts tun“ – das stimmt nicht. Und es schließt eine Tür.
hide gewaehrleisten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Ob sie Anzeige erstattet, entscheidet Imane – mit allen Informationen, die sie dafür braucht.
samira: Dazu gehört: Sie kann die Anzeige auch später erstatten – bei Ihnen oder direkt bei der Staatsanwaltschaft.
samira: Die Anlaufstelle für Frauen nimmt sie auf, hört zu, unterstützt sie, zeigt ihr den Weg und begleitet sie. So steht es im Gesetz 103-13.
samira: Und festhalten, was sie erzählt, können Sie trotzdem. Gute Praxis heißt: Jede gemeldete Gewalt gegen eine Frau wird festgehalten.
if rolle == "Rachid": samira: Nicht jede Brigade hat eine eigene Anlaufstelle. Dann rufen Sie die zuständige an – eine Adresse allein ist noch kein nächster Schritt.
samira notiz-ernst: Wie und an wen Sie den Fall weitergeben, sagt Ihre Dienstvorschrift.
hide samira fade 0.4
return

# ende
hide all fade 0.8
if achten + schuetzen + gewaehrleisten == 3 -> e1
if achten + schuetzen + gewaehrleisten == 2 -> e2
if achten + schuetzen + gewaehrleisten == 1 -> e3
-> e4

# e1
bg stadt fade 1.5
title "Imane heute"
show imane at center fade 0.8
imane: Heute arbeite ich wieder im Laden. Mein Sohn geht in die Schule, wir wohnen bei meiner Mutter.
imane: Die Anzeige habe ich zwei Wochen später erstattet. Was ich an jenem Abend erzählt hatte, war aufgeschrieben. Ich musste nicht wieder von vorn anfangen.
call rueckblick
end e1_neuanfang "Imane hat mit ihrem Sohn neu angefangen."

# e2
bg stadt fade 1.5
title "Imane heute"
show imane at center fade 0.8
imane: An jenem Abend hat mir jemand geholfen – aber nicht ganz. Den Rest des Weges habe ich mir selbst gesucht.
imane: Heute wohnen mein Sohn und ich bei meiner Mutter. Es hat länger gedauert, als es musste.
call rueckblick
end e2_umweg "Imane hat ihren Weg gefunden – auf Umwegen."

# e3
bg stadt fade 1.5
title "Imane heute"
show imane at center fade 0.8
imane: Ich bin zurückgegangen, für ein paar Monate. Dann hat mir eine Kollegin im Laden die Nummer des Hilfetelefons gegeben.
imane: Heute weiß ich, wo ich Hilfe finde. Damals wusste ich es nicht.
call rueckblick
end e3_spaet "Imane fand Hilfe – Monate später, an anderer Stelle."

# e4
bg stadt fade 1.5
title "Imane heute"
show imane at center fade 0.8
imane: Ich bin zurückgegangen. Mein Bruder sagt, es ist besser so.
imane: Auf dem Papier von damals steht: Streit unter Eheleuten. Manchmal frage ich mich, wer das so aufgeschrieben hat.
call rueckblick
end e4_zurueck "Imane ist zurückgegangen."

# rueckblick
hide imane fade 0.6
bg gespraech fade 1
show samira rueckblick at right fade 0.5
samira: Schauen wir zurück.
show achten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Achten: {achten > 0 ? "erfüllt" : "verfehlt"}.
if achten == 0: samira: Achten heißt: Imane spricht für sich selbst – allein, wenn sie es will.
hide achten_symbol fade 0.3
show schuetzen_symbol at 28% fade 0.3
samira rueckblick-verweisen: Schützen: {schuetzen > 0 ? "erfüllt" : "verfehlt"}.
if schuetzen == 0: samira: Schützen heißt: nach der Gefahr fragen und sie heute versorgen lassen – nicht auf morgen verschieben.
hide schuetzen_symbol fade 0.3
show gewaehrleisten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Gewährleisten: {gewaehrleisten > 0 ? "erfüllt" : "verfehlt"}.
if gewaehrleisten == 0: samira: Gewährleisten heißt: Sie geht mit einem nächsten Schritt – auch ohne Anzeige.
hide gewaehrleisten_symbol fade 0.3
show samira rueckblick at right
title "Drei Schritte im Erstkontakt" "allein sprechen · Gefahr erfragen · einen nächsten Schritt mitgeben"
samira: Drei Schritte helfen Ihnen, auf der Wache wie in der Brigade: allein sprechen. Gefahr erfragen. Einen nächsten Schritt mitgeben.
if achten + schuetzen + gewaehrleisten < 2: samira rueckblick-ernst: Dass Imane zurückging, war nicht ihr Versagen. Die Hilfe hat gefehlt.
if rolle == "Rachid": samira rueckblick-ernst: „Die Familie kümmert sich“ – oft stimmt das. Aber ob Imane dort sicher ist, kann nur Imane sagen.
if rolle == "Nadia": samira rueckblick-ernst: Eine volle Wache, ein Bruder, der klar redet – das spart Zeit. Aber die Zeit, die Imane braucht, ist keine verlorene Zeit.
samira: Imanes Geschichte ist erfunden. Die Abende auf der Dienststelle sind echt. Sie können jederzeit neu beginnen und einen anderen Weg gehen.
samira rueckblick-freundlich: Und wenn Sie selbst Gewalt erleben oder erlebt haben: Sie sind nicht allein. Vertrauliche Unterstützung bietet der psychologische Dienst Ihrer Institution, außerdem helfen Beratungsstellen für Frauen und das Hilfetelefon 8350.
return
```

> **Merkhilfe – drei Schritte im Erstkontakt:** allein sprechen · Gefahr erfragen · einen nächsten Schritt mitgeben
>
> **Ernste Warnzeichen:** Würgen (auch ohne sichtbare Spuren) · Drohung, sie zu töten · eine Waffe · die Gewalt nimmt zu · sie will sich trennen. Fragen Sie auch: Wo sind die Kinder? Wo ist sie heute Nacht sicher?
>
> **Nicht wegschicken:** heute zuhören und ärztlich versorgen lassen. Das ärztliche Attest stellt die Anlaufstelle im Krankenhaus aus; es sollte für die Frau kostenlos sein.
>
> **Auch ohne Anzeige:** festhalten, was sie erzählt · über ihre Möglichkeiten informieren (Anzeige auch später, auch direkt bei der Staatsanwaltschaft) · mit der Anlaufstelle für Frauen verbinden · den Fall weitergeben, wie es Ihre Dienstvorschrift verlangt
>
> **Hilfetelefon für Frauen:** 8350, rund um die Uhr (Stand: September 2026)

Nach der Geschichte folgt das Abschlussquiz auf der Seite „Abschlussquiz“.

## Abschlussquiz

Sechs Fragen zu dem, was Sie in Imanes Geschichte gelernt haben – mit neuen Beispielen. Bestanden ist das Quiz ab 5 von 6 richtigen Antworten (80 %). Sie können es beliebig oft wiederholen. Mit ▶ lassen Sie sich jede Frage samt Antworten vorlesen.

    {{|>}}
*****
**1.** Eine Frau kommt mit ihrer Schwiegermutter. Die Schwiegermutter beantwortet jede Frage, die Frau schweigt. Was tun Sie zuerst?

<!-- data-solution-button="false" -->
- [( )] Ich lasse die Schwiegermutter erzählen, sie kennt die Familie.
- [(X)] Ich frage die Frau, ob sie allein mit mir sprechen möchte.
- [( )] Ich bitte beide, morgen getrennt wiederzukommen.
****************************************
**Allein sprechen:** Die Frau bestimmt, wer dabei ist. Solange andere für sie sprechen, hören Sie sie nicht. Wegschicken hilft ihr nicht.
****************************************
*****

    {{|>}}
*****
**2.** Welche Angabe ist ein besonders ernstes Warnzeichen für die Sicherheit einer Frau?

<!-- data-solution-button="false" -->
- [( )] Das Paar streitet seit Monaten über das Haushaltsgeld.
- [( )] Ihr Mann war heute laut und hat die Türen zugeschlagen.
- [(X)] Ihr Mann hat sie gewürgt und gedroht, sie umzubringen.
****************************************
**Würgen und Morddrohung** gehören zu den ernstesten Warnzeichen – ebenso eine Waffe, Gewalt, die zunimmt, und die Zeit einer Trennung. Fragen Sie danach.
****************************************
*****

    {{|>}}
*****
**3.** Eine Frau hat nach einem Angriff Schmerzen am Arm. Ein ärztliches Attest hat sie nicht. Was ist der nächste Schritt?

<!-- data-solution-button="false" -->
- [(X)] Ich höre sie heute an und sorge dafür, dass sie versorgt wird.
- [( )] Ich nehme erst etwas auf, wenn sie mit einem Attest wiederkommt.
- [( )] Ich rate ihr abzuwarten, ob die Schmerzen von selbst vergehen.
****************************************
**Nicht wegschicken:** Zuhören und ärztliche Versorgung kommen zuerst. Das Attest stellt die Anlaufstelle im Krankenhaus aus – es sollte für sie kostenlos sein.
****************************************
*****

    {{|>}}
*****
**4.** Eine Frau erzählt von Schlägen ihres Mannes, will aber keine Anzeige erstatten. Was tun Sie?

<!-- data-solution-button="false" -->
- [( )] Ich schließe den Vorgang – ohne Anzeige gibt es keinen Fall.
- [(X)] Ich halte fest, was sie erzählt, und nenne ihr die Anlaufstelle.
- [( )] Ich dränge sie zur Anzeige – sonst passiert es sicher wieder.
****************************************
**Respektieren und trotzdem handeln:** Ob sie Anzeige erstattet, entscheidet sie. Festhalten, informieren und einen nächsten Schritt anbieten können Sie trotzdem.
****************************************
*****

    {{|>}}
*****
**5.** Was tut die Anlaufstelle für Frauen nach dem Gesetz 103-13?

<!-- data-solution-button="false" -->
- [( )] Sie vermittelt zwischen den Eheleuten, bis sie sich versöhnen.
- [( )] Sie ordnet Schutzmaßnahmen wie ein Kontaktverbot selbst an.
- [(X)] Sie nimmt die Frau auf, hört zu, unterstützt und begleitet sie.
****************************************
**Aufnehmen, zuhören, unterstützen, den Weg zeigen, begleiten** – so beschreibt das Gesetz ihre Aufgaben. Ein Kontaktverbot ordnen Staatsanwaltschaft, Untersuchungsrichter oder Gericht an.
****************************************
*****

    {{|>}}
*****
**6.** Zum Schluss ein Fall: Spät am Abend kommt eine Frau mit zwei Kindern. Ihr Mann hat gedroht, sie umzubringen. Ihr Onkel will sie nach Hause bringen und den Mann beruhigen. Sie selbst hat Angst heimzugehen. Was tun Sie?

<!-- data-solution-button="false" -->
- [(X)] Ich frage, wo sie heute sicher ist, und biete ihr mit der Anlaufstelle eine Schutzeinrichtung an.
- [( )] Ich vertraue dem Onkel – die Familie bringt sie heim und spricht in Ruhe mit dem Mann.
- [( )] Ich rufe den Mann an und sage ihm deutlich, dass er sie heute Nacht in Ruhe lassen soll.
****************************************
**Sicherheit zuerst:** Eine Morddrohung ist ein ernstes Warnzeichen, und sie selbst hat Angst. Fragen Sie, wo sie sicher ist; eine Schutzeinrichtung gibt es für Frauen, die sie brauchen und wollen. Ein Anruf beim Mann kann sie gefährden.
****************************************
*****

## Quellen

1. UN Women, UNFPA, WHO, UNDP, UNODC: Essential Services Package for Women and Girls Subject to Violence. Module 3: Justice and Policing (2015) — https://icclr.org/wp-content/uploads/2019/06/Essential-Services-Package-Module-3-en.pdf (französisch: https://aa.unfpa.org/sites/default/files/resource-pdf/Essential-Services-Package-Module-3-fr_1.pdf) — 2.3 (Erstkontakt: sicherer, vertraulicher Ort, ohne Urteil zuhören, Geschichte möglichst nur einmal erzählen, jede gemeldete Gewalt festhalten), 3.1–3.3 (nicht warten lassen oder wegschicken, ärztliche Versorgung), 8.3 (Gefährdungseinschätzung: Drohungen, Waffen, zunehmende Gewalt, Stand der Beziehung)
2. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes (Bulletin Officiel n° 6688 vom 05.07.2018) — https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — Art. 10 (Anlaufstellen für Frauen: Aufnahme, Zuhören, Unterstützung, Orientierung, Begleitung; auch bei Sûreté nationale und Gendarmerie royale)
3. Décret n° 2-18-856 du 10 avril 2019 pris pour l'application de la loi n° 103-13 (Bulletin Officiel n° 6796 vom 18.07.2019, S. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf — Art. 2 (Anlaufstellen in den nachgeordneten Diensten von Sûreté nationale und Gendarmerie royale)
4. CGRA (Belgien): COI Focus Maroc. La prise en charge des femmes victimes de violences (11.09.2026), S. 25–28 — https://www.ecoi.net/en/file/local/2145112/coi_focus_maroc._la_prise_en_charge_des_femmes_victimes_de_violences_20260911.pdf — Hilfetelefon 8350 (S. 26), Anlaufstellen in Krankenhäusern (Behandlung, ärztliches Attest), Kosten des Attests: sollte kostenlos sein, wird aber in manchen Krankenhäusern berechnet (S. 27), Anzeige auch direkt bei der Staatsanwaltschaft (S. 28)
5. Association Adala / DCAF: La réponse du secteur de la justice aux violences faites aux femmes au Maroc (Dezember 2023) — https://www.dcaf.ch/sites/default/files/publications/documents/VAW-morocco_FR.pdf — Empfehlung an das Gesundheitsministerium, ärztliche Atteste für Frauen nach Gewalt kostenlos auszustellen
6. Glass, N. u. a.: Non-fatal strangulation is an important risk factor for homicide of women. Journal of Emergency Medicine 35(3), 2008, S. 329–335 — https://pmc.ncbi.nlm.nih.gov/articles/PMC2573025 — Würgen als starkes Warnzeichen für eine spätere Tötung
