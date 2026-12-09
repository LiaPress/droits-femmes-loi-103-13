<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: fr
narrator: French Female
comment:  Module 3 du cours « Droits humains, droits des femmes et Loi 103-13 » – la prochaine étape lors du premier contact avec une femme qui a subi des violences. Version de travail, traduite de l’allemand (projet de traduction, relecture à faire).
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Allemand README.md
translation: Anglais  README.en.md
translation: Arabe    README.ar.md
-->

# La prise en charge en pratique

![Un bureau et une chaise vide pour les visiteurs, dans l’accueil d’un poste éclairé d’une lumière chaude. Dehors, la nuit tombe.](assets/images/hintergrund-empfang-abend.png)

                                 --{{0}}--
Bienvenue dans le module 3. Vous faites la connaissance d’Imane. Elle arrive le soir au poste avec son frère. Vous êtes de service en tant que Rachid à la gendarmerie ou en tant que Nadia à la police, et vous décidez de la suite. Le module dure environ huit minutes, puis vient un quiz de six questions. Il est question de violence conjugale. Une femme raconte que son mari lui a serré le cou et l’a menacée de mort. Aucune violence n’est montrée. Vous pouvez faire une pause à tout moment. Et si vous êtes vous-même concernée ou concerné : personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes et la ligne d’écoute pour les femmes 8350 peuvent aussi vous aider.

Dans ce module, vous faites la connaissance d’Imane. Elle arrive le soir au poste avec son frère. Vous êtes de service – en tant que Rachid à la gendarmerie ou en tant que Nadia à la police – et vous décidez de la suite.

* __Durée :__ environ 8 minutes, puis un quiz final de 6 questions (réussi à partir de 80 %, soit 5 bonnes réponses ; à refaire autant de fois que vous le souhaitez).
* __Contenu :__ il est question de violence conjugale. Une femme raconte que son mari lui a serré le cou et l’a menacée de mort. Aucune violence n’est montrée. Vous pouvez faire une pause à tout moment – l’histoire vous attend.
* __Personnages :__ Imane, son frère Karim, Samira Bennani et tous les autres personnages sont fictifs, composés à partir de nombreuses expériences réelles.
* __Base :__ les bonnes pratiques selon le guide des Nations Unies pour la police et la justice, et la loi 103-13. Ce que vos instructions de service règlent plus précisément prévaut.
* __Si vous êtes vous-même concernée ou concerné :__ personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes et la ligne d’écoute pour les femmes 8350 (24 h/24) peuvent aussi vous aider.

__Utiliser l’histoire :__

* Continuer : clic, barre d’espace ou touche Entrée
* Décisions : cliquer, atteindre avec la touche Tab ou appuyer sur les touches 1 et 2
* 🗣 active ou désactive la lecture à voix haute, ↶ revient d’un pas en arrière, ↺ recommence
* Échap quitte la scène

L’histoire commence à la page « La soirée d’Imane ».

## La soirée d’Imane

```text @Pixi.story
story modul3-fr "Imane – Module 3"
lang fr-FR
option tts=on dim=on hint=on
// Samira et les symboles viennent du module 1 et se trouvent en local dans le paquet de cours.
bg   empfang   assets/images/hintergrund-empfang-abend.png       alt="Vue par-dessus le bureau sur la chaise des visiteurs. À l’intérieur, une lumière chaude ; dehors, la nuit tombe."
bg   gespraech assets/images/hintergrund-gespraechsraum-abend.png alt="Une salle d’entretien calme, porte fermée, avec deux chaises et une carafe d’eau. Par la fenêtre, on voit le ciel du soir."
bg   stadt     assets/images/hintergrund-imanes-quartier.png     alt="Une ruelle calme dans la lumière du matin, avec une petite boutique et un store bleu-vert."
image achten_symbol         assets/images/symbol-achten.png         type=courseimage height=0.24 y=0.39 alt="Symbole de respecter : une main ouverte"
image schuetzen_symbol      assets/images/symbol-schuetzen.png      type=courseimage height=0.24 y=0.39 alt="Symbole de protéger : un bouclier"
image gewaehrleisten_symbol assets/images/symbol-gewaehrleisten.png type=courseimage height=0.24 y=0.39 alt="Symbole de garantir : une porte ouverte avec de la lumière"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="fr-FR Female"
char imane   "Imane"          type=courseportrait portrait=imane height=0.79 idle=none color=#a64d29 voice="fr-FR Female" pitch=1.1
char karim   "Karim"          type=courseportrait portrait=karim height=0.82 idle=none color=#8a7a5a voice="fr-FR Male" pitch=0.9
char ich     "Vous"           base:man   color=#555555 voice="fr-FR" pitch=0.95
char gedanke "Votre pensée"   base:man   color=#999999 voice="fr-FR" rate=0.9
var rolle = ""
var achten = 0
var schuetzen = 0
var gewaehrleisten = 0

# start
show samira begruessung at center fade 0.6
samira: Bienvenue dans le module 3. Vous connaissez les trois obligations – respecter, protéger, garantir – et la loi 103-13 avec ses cellules de prise en charge des femmes victimes de violence.
show samira neutral at center
samira: Aujourd’hui, il s’agit des quelques minutes pendant lesquelles une femme se tient devant vous. Quelle est la prochaine étape ?
samira ernst: Vous allez faire la connaissance d’Imane. Son histoire aussi est inventée – composée à partir de nombreuses expériences réelles. Il est question de violence conjugale : Imane parle d’étranglement et d’une menace de mort. Aucune violence n’est montrée. Vous pouvez faire une pause à tout moment.
samira: Dans quel rôle êtes-vous de service aujourd’hui ?
? En tant que Rachid – gendarme, 49 ans               -> s2 [rolle = "Rachid"]
? En tant que Nadia – inspectrice de police, 34 ans   -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "Un soir de printemps"
: Vous êtes {rolle}, de service ce soir {rolle == "Rachid" ? "à la brigade de gendarmerie d’une petite ville près de Fès" : "dans un commissariat de Fès"}. Une jeune femme et un homme s’approchent de votre bureau.
show karim at 25% fade 0.5
show imane at 54% fade 0.5
karim: Bonsoir. Je suis Karim, son frère. Mon beau-frère a perdu ses nerfs aujourd’hui.
karim: On va régler ça en famille. Elle a juste besoin d’un papier, pour qu’il voie que c’est sérieux.
: Imane ne dit rien. Elle tire sa manche sur son poignet.
if rolle == "Rachid": gedanke: Le frère est là. La famille s’en occupe. N’est-ce pas suffisant ?
if rolle == "Nadia": gedanke: Le commissariat est plein. Le frère parle clairement – ça fait gagner du temps.
-> d1

# d1
: Imane se tient devant votre bureau, Karim à côté d’elle. Que faites-vous ?
? Je demande à Karim d’attendre dehors et je parle en tête-à-tête avec Imane. -> s3a [achten += 1]
? Je laisse Karim raconter – il connaît la situation et parle pour les deux.   -> s3b
hotspot 0.72,0.08,0.22,0.30 -> pause1 "Fenêtre – respirer un instant"

# pause1
: Vous pouvez faire une pause à tout moment. L’histoire vous attend ici.
-> d1

# notiz1
title "Fiche 1 – respecter : seule et sans pression"
hide imane fade 0.3
hide karim fade 0.3
show achten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if achten == 1: samira notiz-verweisen: Vous avez donné à Imane la possibilité de parler pour elle-même. Respecter, c’est : elle est une femme adulte, pas l’affaire de sa famille.
if achten == 0: samira notiz-verweisen-ernst: Karim a de bonnes intentions. Mais tant qu’il parle, vous n’entendez pas Imane. Respecter, c’est : elle parle pour elle-même.
hide achten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Les bonnes pratiques veulent qu’une femme puisse raconter ce qui s’est passé dans un lieu sûr et confidentiel.
samira: C’est elle qui décide qui est présent – même s’il s’agit de sa propre famille. Écoutez sans juger.
samira: Et posez vos questions de sorte qu’elle n’ait à raconter son histoire qu’une seule fois, si possible. Chaque nouvelle fois fait de nouveau mal.
hide samira fade 0.4
return

# s3a
call notiz1
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
if rolle == "Rachid": ich: Votre frère attend dehors. Si vous préférez parler à une femme, j’essaie de joindre une collègue.
if rolle == "Nadia": ich: Votre frère attend dehors. Ici, personne ne nous entend.
imane: Ce n’était pas juste une dispute. Ses mains étaient sur mon cou. Je n’arrivais plus à respirer.
imane: Il dit : si tu pars, je te tue. Depuis que j’ai repris le travail, c’est pire.
imane: Mon fils est chez ma mère. Il a quatre ans.
imane: J’ai juste besoin d’un certificat médical, c’est ça ? Après, je m’en vais.
-> d2a

# d2a
if rolle == "Rachid": gedanke: Pas de certificat, pas de dossier. On a toujours fait comme ça.
if rolle == "Nadia": gedanke: Le certificat, elle peut l’apporter demain. Aujourd’hui, il est tard.
: Imane veut partir. Que faites-vous ?
? Je l’interroge sur le danger et je veille à ce qu’elle reçoive des soins dès aujourd’hui. -> s4a [schuetzen += 1]
? Je lui dis : « Revenez demain avec un certificat médical. »                          -> s4b
hotspot 0.72,0.08,0.22,0.30 -> pause2a "Fenêtre – respirer un instant"

# pause2a
: Vous pouvez faire une pause à tout moment. L’histoire vous attend ici.
-> d2a

# s3b
call notiz1
show karim at 25% fade 0.4
show imane at 54% fade 0.4
karim: Une dispute entre époux. Il l’a bousculée. Rien de grave.
karim: Si les gens l’apprennent … On veut seulement qu’il se calme.
: Imane regarde le sol. Elle n’a encore rien dit.
-> d2b

# d2b
if rolle == "Rachid": gedanke: Bousculée. Ça arrive dans les meilleures familles.
if rolle == "Nadia": gedanke: Dehors, trois personnes attendent encore.
: Que faites-vous ?
? J’invite Imane dans une pièce calme et je l’interroge elle-même sur le danger.               -> s4c [schuetzen += 1]
? Je note « dispute entre époux » et je lui conseille de revenir avec un certificat médical. -> s4d
hotspot 0.72,0.08,0.22,0.30 -> pause2b "Fenêtre – respirer un instant"

# pause2b
: Vous pouvez faire une pause à tout moment. L’histoire vous attend ici.
-> d2b

# notiz2
title "Fiche 2 – protéger : s’enquérir du danger, ne pas renvoyer"
hide imane fade 0.3
hide karim fade 0.3
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if schuetzen == 1: samira notiz-verweisen: Vous avez demandé quel était le danger avant qu’Imane ne parte. Cela la protège.
if schuetzen == 0: samira notiz-verweisen-ernst: Un certificat médical est important. Mais souvent, celle qu’on renvoie ne revient pas.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
title "Signes d’alerte graves" "Étranglement · menace de la tuer · une arme · la violence augmente · elle veut se séparer"
samira: Certains signes sont particulièrement graves : l’étranglement. La menace de la tuer. Une arme. Une violence qui augmente. Et la période où une femme veut se séparer.
samira notiz-ernst: L’étranglement laisse souvent à peine des traces. Pourtant, c’est l’un des signes les plus forts qu’un homme pourrait tuer plus tard.
samira: Posez la question. Demandez où sont les enfants – et où elle sera en sécurité cette nuit : chez des proches en qui elle a confiance, ou dans un établissement d’accueil.
samira notiz-ernst: Personne ne doit attendre ni être renvoyé avant que nous l’ayons écouté.
samira: Le certificat médical, elle l’obtient auprès de la cellule de l’hôpital. Là, elle est soignée et examinée. Le certificat devrait être gratuit pour elle.
hide samira fade 0.4
return

# s4a
call notiz2
show imane at center
ich: Vous a-t-il déjà menacée ainsi ? Y a-t-il une arme à la maison ?
imane: Une fois, il a déjà eu un couteau à la main. Depuis, je dors mal.
: Vous faites en sorte qu’Imane soit examinée à l’hôpital dès ce soir. Avant de partir, elle dit :
-> s5

# s4b
call notiz2
show imane at center
imane: Demain. D’accord.
: Imane se lève. Dehors, Karim attend. Vous ne savez pas où elle dormira cette nuit. À la porte, elle se retourne encore une fois :
-> s5

# s4c
call notiz2
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
imane: Il ne m’a pas juste bousculée. Ses mains étaient sur mon cou.
imane: Il dit : si tu pars, je te tue. Mon fils est chez ma mère.
: Vous faites en sorte qu’Imane soit examinée à l’hôpital dès ce soir. Avant de partir, elle dit :
-> s5

# s4d
call notiz2
show karim at 25% fade 0.4
show imane at 54% fade 0.4
: Vous notez « dispute entre époux ». Karim hoche la tête, satisfait, et se dirige vers la porte. Imane le suit, puis s’arrête :
hide karim fade 0.3
-> s5

# s5
show imane at center
imane: Je ne veux pas porter plainte. C’est le père de mon fils.
if rolle == "Nadia": imane: Est-ce que mon frère doit tout savoir ?
if rolle == "Rachid": gedanke: Pas de plainte, pas de dossier. Alors c’est son affaire.
if rolle == "Nadia": gedanke: Sans plainte, ce sera un dossier que personne ne lit.
: Imane se tourne vers la porte. Que faites-vous ?
? Je respecte sa décision, je consigne ce qu’elle a raconté et je la mets en relation avec la cellule. -> s5_ok [gewaehrleisten += 1]
? Je lui dis franchement : « Sans plainte, nous ne pouvons rien faire pour vous. »                    -> s5_nein
hotspot 0.72,0.08,0.22,0.30 -> pause3 "Fenêtre – respirer un instant"

# pause3
: Vous pouvez faire une pause à tout moment. L’histoire vous attend ici.
-> s5

# s5_ok
ich: Vous n’avez pas à porter plainte aujourd’hui. Je note ce que vous m’avez dit. Cela reste consigné, si vous changez d’avis plus tard.
ich: Je vous mets maintenant en relation avec la cellule de prise en charge des femmes victimes de violence. On vous y expliquera quelle protection existe.
if rolle == "Nadia": ich: Votre frère ne l’apprendra pas par nous.
call notiz3
-> ende

# s5_nein
imane: Alors je m’en vais.
: Imane sort. Dehors, Karim attend.
call notiz3
-> ende

# notiz3
title "Fiche 3 – garantir : une prochaine étape, même sans plainte"
hide imane fade 0.3
hide karim fade 0.3
show gewaehrleisten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if gewaehrleisten == 1: samira notiz-verweisen: Imane ne repart pas les mains vides. Elle a une prochaine étape.
if gewaehrleisten == 0: samira notiz-verweisen-ernst: « Sans plainte, nous ne pouvons rien faire » – c’est faux. Et cela ferme une porte.
hide gewaehrleisten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Porter plainte ou non, c’est Imane qui le décide – avec toutes les informations dont elle a besoin pour cela.
samira: Elle doit notamment savoir qu’elle peut aussi porter plainte plus tard – chez vous ou directement auprès du ministère public.
samira: La cellule de prise en charge des femmes l’accueille, l’écoute, la soutient, l’oriente et l’accompagne. C’est ce que prévoit la loi 103-13.
samira: Et consigner ce qu’elle raconte, vous pouvez le faire malgré tout. Les bonnes pratiques veulent que toute violence signalée contre une femme soit consignée.
if rolle == "Rachid": samira: Toutes les brigades n’ont pas leur propre cellule. Appelez alors la cellule compétente – une simple adresse n’est pas encore une prochaine étape.
samira notiz-ernst: Comment et à qui transmettre l’affaire, ce sont vos instructions de service qui le disent.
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
title "Imane aujourd’hui"
show imane at center fade 0.8
imane: Aujourd’hui, je travaille de nouveau à la boutique. Mon fils va à l’école, nous habitons chez ma mère.
imane: J’ai porté plainte deux semaines plus tard. Ce que j’avais raconté ce soir-là avait été consigné. Je n’ai pas eu à tout recommencer.
call rueckblick
end e1_neuanfang "Imane a pris un nouveau départ avec son fils."

# e2
bg stadt fade 1.5
title "Imane aujourd’hui"
show imane at center fade 0.8
imane: Ce soir-là, quelqu’un m’a aidée – mais pas jusqu’au bout. Le reste du chemin, je l’ai trouvé moi-même.
imane: Aujourd’hui, mon fils et moi habitons chez ma mère. Ça a pris plus de temps qu’il n’aurait fallu.
call rueckblick
end e2_umweg "Imane a trouvé son chemin – par des détours."

# e3
bg stadt fade 1.5
title "Imane aujourd’hui"
show imane at center fade 0.8
imane: Je suis rentrée chez lui, pour quelques mois. Puis une collègue de la boutique m’a donné le numéro de la ligne d’écoute.
imane: Aujourd’hui, je sais où trouver de l’aide. À l’époque, je ne le savais pas.
call rueckblick
end e3_spaet "Imane a trouvé de l’aide – des mois plus tard, ailleurs."

# e4
bg stadt fade 1.5
title "Imane aujourd’hui"
show imane at center fade 0.8
imane: Je suis rentrée chez lui. Mon frère dit que c’est mieux comme ça.
imane: Sur le papier de l’époque, il est écrit : dispute entre époux. Parfois, je me demande qui l’a écrit ainsi.
call rueckblick
end e4_zurueck "Imane est rentrée chez son mari."

# rueckblick
hide imane fade 0.6
bg gespraech fade 1
show samira rueckblick at right fade 0.5
samira: Revenons sur votre parcours.
show achten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Respecter : {achten > 0 ? "obligation remplie" : "obligation manquée"}.
if achten == 0: samira: Respecter, c’est : Imane parle pour elle-même – seule, si elle le souhaite.
hide achten_symbol fade 0.3
show schuetzen_symbol at 28% fade 0.3
samira rueckblick-verweisen: Protéger : {schuetzen > 0 ? "obligation remplie" : "obligation manquée"}.
if schuetzen == 0: samira: Protéger, c’est : s’enquérir du danger et la faire soigner aujourd’hui – pas remettre à demain.
hide schuetzen_symbol fade 0.3
show gewaehrleisten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Garantir : {gewaehrleisten > 0 ? "obligation remplie" : "obligation manquée"}.
if gewaehrleisten == 0: samira: Garantir, c’est : elle repart avec une prochaine étape – même sans plainte.
hide gewaehrleisten_symbol fade 0.3
show samira rueckblick at right
title "Trois étapes au premier contact" "parler en tête-à-tête · s’enquérir du danger · donner une prochaine étape"
samira: Trois étapes vous aident, au commissariat comme à la brigade : parler en tête-à-tête. S’enquérir du danger. Donner une prochaine étape.
if achten + schuetzen + gewaehrleisten < 2: samira rueckblick-ernst: Si Imane est rentrée chez lui, ce n’était pas son échec. C’est l’aide qui a manqué.
if rolle == "Rachid": samira rueckblick-ernst: « La famille s’en occupe » – c’est souvent vrai. Mais si Imane y est en sécurité, seule Imane peut le dire.
if rolle == "Nadia": samira rueckblick-ernst: Un commissariat plein, un frère qui parle clairement – ça fait gagner du temps. Mais le temps dont Imane a besoin n’est pas du temps perdu.
samira: L’histoire d’Imane est inventée. Les soirées au poste, elles, sont réelles. Vous pouvez recommencer à tout moment et choisir un autre chemin.
samira rueckblick-freundlich: Et si vous vivez ou avez vécu vous-même de la violence : personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes et la ligne d’écoute 8350 peuvent aussi vous aider.
return
```

> **Aide-mémoire – trois étapes au premier contact :** parler en tête-à-tête · s’enquérir du danger · donner une prochaine étape
>
> **Signes d’alerte graves :** étranglement (même sans traces visibles) · menace de la tuer · une arme · la violence augmente · elle veut se séparer. Demandez aussi : où sont les enfants ? Où est-elle en sécurité cette nuit ?
>
> **Ne pas renvoyer :** l’écouter aujourd’hui et la faire soigner. Le certificat médical est délivré par la cellule de l’hôpital ; il devrait être gratuit pour la femme.
>
> **Même sans plainte :** consigner ce qu’elle raconte · l’informer de ses possibilités (plainte possible plus tard, aussi directement auprès du ministère public) · la mettre en relation avec la cellule de prise en charge des femmes · transmettre l’affaire comme l’exigent vos instructions de service
>
> **Ligne d’écoute pour les femmes :** 8350, 24 h/24 (état : septembre 2026)

Après l’histoire vient le quiz final, à la page « Quiz final ».

## Quiz final

Six questions sur ce que vous avez appris dans l’histoire d’Imane – avec de nouveaux exemples. Le quiz est réussi à partir de 5 bonnes réponses sur 6 (80 %). Vous pouvez le refaire autant de fois que vous le souhaitez. Avec ▶, vous pouvez écouter chaque question et ses réponses.

    {{|>}}
*****
**1.** Une femme vient avec sa belle-mère. La belle-mère répond à chaque question, la femme se tait. Que faites-vous d’abord ?

<!-- data-solution-button="false" -->
- [( )] Je laisse la belle-mère raconter, elle connaît la famille.
- [(X)] Je demande à la femme si elle souhaite me parler en tête-à-tête.
- [( )] Je leur demande de revenir demain, chacune de son côté.
****************************************
**Parler en tête-à-tête :** c’est la femme qui décide qui est présent. Tant que d’autres parlent pour elle, vous ne l’entendez pas. La renvoyer ne l’aide pas.
****************************************
*****

    {{|>}}
*****
**2.** Quelle information est un signe d’alerte particulièrement grave pour la sécurité d’une femme ?

<!-- data-solution-button="false" -->
- [( )] Le couple se dispute depuis des mois au sujet de l’argent du ménage.
- [( )] Son mari a crié aujourd’hui et a claqué les portes.
- [(X)] Son mari lui a serré le cou et a menacé de la tuer.
****************************************
**L’étranglement et la menace de mort** font partie des signes d’alerte les plus graves – tout comme une arme, une violence qui augmente et la période d’une séparation. Posez la question.
****************************************
*****

    {{|>}}
*****
**3.** Après une agression, une femme a mal au bras. Elle n’a pas de certificat médical. Quelle est la prochaine étape ?

<!-- data-solution-button="false" -->
- [(X)] Je l’écoute aujourd’hui et je veille à ce qu’elle reçoive des soins.
- [( )] Je n’enregistre rien tant qu’elle ne revient pas avec un certificat.
- [( )] Je lui conseille d’attendre de voir si la douleur passe d’elle-même.
****************************************
**Ne pas renvoyer :** l’écoute et les soins médicaux passent en premier. Le certificat est délivré par la cellule de l’hôpital – il devrait être gratuit pour elle.
****************************************
*****

    {{|>}}
*****
**4.** Une femme raconte que son mari la frappe, mais elle ne veut pas porter plainte. Que faites-vous ?

<!-- data-solution-button="false" -->
- [( )] Je classe l’affaire – sans plainte, il n’y a pas d’affaire.
- [(X)] Je consigne ce qu’elle raconte et je lui indique la cellule de prise en charge.
- [( )] Je la pousse à porter plainte – sinon, cela recommencera à coup sûr.
****************************************
**Respecter et agir malgré tout :** porter plainte ou non, c’est elle qui le décide. Consigner, informer et proposer une prochaine étape, vous pouvez le faire malgré tout.
****************************************
*****

    {{|>}}
*****
**5.** Selon la loi 103-13, que fait la cellule de prise en charge des femmes victimes de violence ?

<!-- data-solution-button="false" -->
- [( )] Elle sert de médiatrice entre les époux jusqu’à ce qu’ils se réconcilient.
- [( )] Elle ordonne elle-même des mesures de protection, comme une interdiction de contact.
- [(X)] Elle accueille la femme, l’écoute, la soutient et l’accompagne.
****************************************
**Accueil, écoute, soutien, orientation, accompagnement** – c’est ainsi que la loi décrit ses missions. Une interdiction de contact est ordonnée par le ministère public, le juge d’instruction ou le tribunal.
****************************************
*****

    {{|>}}
*****
**6.** Pour finir, un cas : tard le soir, une femme arrive avec deux enfants. Son mari a menacé de la tuer. Son oncle veut la ramener à la maison et calmer le mari. Elle-même a peur de rentrer. Que faites-vous ?

<!-- data-solution-button="false" -->
- [(X)] Je lui demande où elle est en sécurité aujourd’hui et, avec la cellule, je lui propose un établissement d’accueil.
- [( )] Je fais confiance à l’oncle – la famille la ramène chez elle et parle calmement avec le mari.
- [( )] J’appelle le mari et je lui dis clairement de la laisser tranquille cette nuit.
****************************************
**La sécurité d’abord :** une menace de mort est un signe d’alerte grave, et elle-même a peur. Demandez-lui où elle est en sécurité ; un établissement d’accueil existe pour les femmes qui en ont besoin et le désirent. Un appel au mari peut la mettre en danger.
****************************************
*****

## Sources

1. ONU Femmes, UNFPA, OMS, PNUD, ONUDC : Paquet de services essentiels pour les femmes et les filles victimes de violence. Module 3 : Justice et police (2015) ; en anglais : Essential Services Package for Women and Girls Subject to Violence — https://icclr.org/wp-content/uploads/2019/06/Essential-Services-Package-Module-3-en.pdf (version française : https://aa.unfpa.org/sites/default/files/resource-pdf/Essential-Services-Package-Module-3-fr_1.pdf) — 2.3 (premier contact : lieu sûr et confidentiel, écouter sans juger, ne faire raconter l’histoire qu’une seule fois si possible, consigner toute violence signalée), 3.1–3.3 (ne pas faire attendre ni renvoyer, soins médicaux), 8.3 (évaluation des risques : menaces, armes, violence croissante, état de la relation)
2. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes (Bulletin officiel n° 6688 du 5 juillet 2018) — https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — art. 10 (cellules de prise en charge des femmes victimes de violences : accueil, écoute, soutien, orientation et accompagnement ; également au sein de la Direction générale de la sûreté nationale et du Haut commandement de la Gendarmerie royale)
3. Décret n° 2-18-856 du 10 avril 2019 pris pour l’application de la loi n° 103-13 (Bulletin officiel n° 6796 du 18 juillet 2019, p. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf — art. 2 (cellules créées au sein des services déconcentrés, notamment de la Sûreté nationale et de la Gendarmerie royale)
4. CGRA (Belgique) : COI Focus Maroc. La prise en charge des femmes victimes de violences (11 septembre 2026), p. 25–28 — https://www.ecoi.net/en/file/local/2145112/coi_focus_maroc._la_prise_en_charge_des_femmes_victimes_de_violences_20260911.pdf — ligne d’écoute 8350 (p. 26), cellules dans les hôpitaux (soins, certificat médical), coût du certificat : il devrait être gratuit, mais il est facturé dans certains hôpitaux (p. 27), plainte possible aussi directement auprès du ministère public (p. 28)
5. Association Adala / DCAF : La réponse du secteur de la justice aux violences faites aux femmes au Maroc (décembre 2023) — https://www.dcaf.ch/sites/default/files/publications/documents/VAW-morocco_FR.pdf — recommandation au ministère de la Santé de délivrer gratuitement les certificats médicaux aux femmes victimes de violence
6. Glass, N. et al. : Non-fatal strangulation is an important risk factor for homicide of women. Journal of Emergency Medicine 35(3), 2008, p. 329–335 — https://pmc.ncbi.nlm.nih.gov/articles/PMC2573025 — l’étranglement, signe d’alerte fort d’un homicide ultérieur
