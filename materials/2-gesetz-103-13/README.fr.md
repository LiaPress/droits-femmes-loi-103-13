<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: fr
narrator: French Female
comment:  Module 2 du cours « Droits humains, droits des femmes et Loi 103-13 » – ce que la loi 103-13 change dans le travail quotidien de la police et de la gendarmerie. Version de travail, traduite de l’allemand (projet de traduction, relecture à faire).
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Allemand README.md
translation: Anglais  README.en.md
translation: Arabe    README.ar.md
-->

# Loi 103-13

![Une rue calme de Fès, avec un portail d’école bleu-vert et un arbre dans la lumière du matin.](assets/images/hintergrund-salmas-schule.jpg)

                                 --{{0}}--
Bienvenue dans le module 2. Vous faites la connaissance de Salma, une enseignante menacée après son divorce. À partir de son cas, Samira Bennani explique ce que la loi 103-13 signifie pour votre service. Vous êtes de service en tant que Rachid à la gendarmerie ou en tant que Nadia à la police. Le module dure environ huit minutes, puis vient un quiz de six questions. Il est question de menaces après une séparation, mais aucune violence n’est montrée. Vous pouvez faire une pause à tout moment. Et si vous êtes vous-même concernée ou concerné : personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes peuvent aussi vous aider.

Dans ce module, vous faites la connaissance de Salma, une enseignante menacée après son divorce. À partir de son cas, Samira Bennani explique ce que la loi 103-13 signifie pour votre service. Vous êtes de service – en tant que Rachid à la gendarmerie ou en tant que Nadia à la police.

* __Durée :__ environ 8 minutes, puis un quiz final de 6 questions (réussi à partir de 80 %, soit 5 bonnes réponses ; à refaire autant de fois que vous le souhaitez).
* __Contenu :__ il est question de menaces après une séparation. Aucune violence n’est montrée. Vous pouvez faire une pause à tout moment – l’histoire vous attend.
* __Personnages :__ Salma, Samira Bennani et tous les autres personnages sont fictifs, composés à partir de nombreuses expériences réelles.
* __Si vous êtes vous-même concernée ou concerné :__ personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes peuvent aussi vous aider.

__Utiliser l’histoire :__

* Continuer : clic, barre d’espace ou touche Entrée
* Décisions et questions : cliquer, atteindre avec la touche Tab ou appuyer sur les touches 1, 2 et 3
* 🗣 active ou désactive la lecture à voix haute, ↶ revient d’un pas en arrière, ↺ recommence
* Échap quitte la scène

L’histoire commence à la page « Le cas de Salma ».

## Le cas de Salma

```text @Pixi.story
story modul2-fr "Salma – Module 2"
lang fr-FR
option tts=on dim=on hint=on
// Samira et le symbole de protection viennent du module 1 et se trouvent en local dans le paquet de cours.
bg   empfang assets/images/hintergrund-empfang-schichtende.jpg alt="Vue par-dessus le bureau sur la chaise vide des visiteurs. La lumière de fin d’après-midi entre par la fenêtre dans l’accueil."
bg   stadt   assets/images/hintergrund-salmas-schule.jpg       alt="Une rue calme de Fès, avec un portail d’école bleu-vert et un arbre dans la lumière du matin."
image schuetzen_symbol assets/images/symbol-schuetzen.png type=courseimage height=0.24 y=0.39 alt="Symbole de protéger : un bouclier"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="fr-FR Female"
char salma   "Salma"          assets/images/figur-salma.png talk=assets/images/figur-salma-talk.png blink=assets/images/figur-salma-blink.png height=0.82 idle=none color=#a64d29 voice="fr-FR Female" pitch=1.05
char gedanke "Votre pensée"   base:man   color=#999999 voice="fr-FR" rate=0.9
var rolle = ""

# start
show samira begruessung at center fade 0.6
samira: Bon retour parmi nous. Dans le module 1, vous avez vu que le Maroc s’est engagé à respecter, protéger et garantir les droits des femmes.
show samira neutral at center
samira: Aujourd’hui, il s’agit de l’outil qui permet de protéger concrètement dans le service : la loi 103-13 de 2018.
samira ernst: Vous allez faire la connaissance de Salma. Son histoire aussi est inventée – composée à partir de nombreuses expériences réelles. Il est question de menaces après une séparation. Aucune violence n’est montrée. Vous pouvez faire une pause à tout moment.
samira: Dans quel rôle êtes-vous de service aujourd’hui ?
? En tant que Rachid – gendarme, 49 ans               -> s2 [rolle = "Rachid"]
? En tant que Nadia – inspectrice de police, 34 ans   -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "Peu avant la fin du service"
: Vous êtes {rolle}, de service {rolle == "Rachid" ? "à la brigade de gendarmerie d’une petite ville près de Fès" : "dans un commissariat de Fès"}. Votre service touche à sa fin.
show salma at center from offright 1s
salma: Je suis enseignante. Je suis divorcée depuis un an. Il ne l’a jamais accepté.
salma: Chaque soir, des messages arrivaient. D’abord des reproches. Puis : « Je sais où tu habites. »
salma: Puis il s’est posté devant l’école. Devant mes élèves.
salma: Ma carte bancaire, il l’a toujours. Mon salaire est versé sur un compte auquel lui seul a accès.
salma: Je ne voulais pas d’ennuis. Je voulais seulement que ça s’arrête.
if rolle == "Rachid": gedanke: Divorcée, enseignante, elle se débrouille seule. Est-ce vraiment une affaire pour nous ?
if rolle == "Nadia": salma: J’enseigne aussi à des enfants de policiers. Est-ce que ça reste entre nous ?
hide salma fade 0.4
call notiz1
-> z1

# notiz1
title "Fiche 1 – Ce qui est considéré comme violence"
show samira notiz-erklaeren at right fade 0.4
samira: Ce que vit Salma a un nom. La loi 103-13 commence par des définitions.
samira: La violence faite aux femmes, c’est tout acte – et aussi toute abstention – qui cause un préjudice à une femme en raison de son sexe.
samira: La loi en nomme quatre formes : corporelle, sexuelle, psychologique et économique.
samira: Menacer une femme pour l’intimider, c’est de la violence psychologique. La priver de l’accès à son argent, c’est de la violence économique. Pour cela, personne n’a besoin de la toucher.
if rolle == "Rachid": samira notiz-ernst: Vous vous êtes demandé si c’était une affaire pour nous. La loi répond : oui.
return

# z1
show samira notiz-erklaeren at right
: Quelles formes de violence reconnaissez-vous dans le cas de Salma ?
? Seulement la violence psychologique : les messages de menace -> z1_a
? La violence psychologique et la violence économique         -> z1_b
? Pas encore de violence – il ne l’a pas touchée              -> z1_c

# z1_a
samira nachdenklich: Les messages, oui. Et la carte bancaire ? Sans elle, Salma n’a pas accès à son salaire. C’est de la violence économique.
-> s3

# z1_b
samira freundlich: Exactement. Les messages de menace visent à intimider Salma – violence psychologique. La carte bancaire retenue la prive de l’accès à son salaire – violence économique.
-> s3

# z1_c
samira ernst: La loi voit les choses autrement. La violence n’a pas besoin de coups : les menaces sont de la violence psychologique, la carte bancaire retenue est de la violence économique.
-> s3

# s3
hide samira fade 0.4
call notiz2
-> zs

# notiz2
title "Fiche 2 – Ce qui est désormais puni"
show samira notiz-erklaeren at right fade 0.4
samira: La loi a aussi modifié le Code pénal. Pour Salma, cela signifie : quand l’auteur des menaces est le mari ou l’ex-mari, la peine est portée au double.
title "Puni depuis 2018" "Mariage forcé · expulsion du conjoint du foyer conjugal · dissipation de ses biens pour échapper à la pension alimentaire · harcèlement sexuel dans les espaces publics et par message"
samira: Depuis 2018, sont aussi punis : le mariage forcé, l’expulsion du conjoint du foyer conjugal, la dissipation de ses propres biens pour échapper à la pension alimentaire ou à d’autres droits, et le harcèlement sexuel dans les espaces publics et par message.
samira notiz-ernst: En cas de harcèlement sexuel, la peine est aussi portée au double lorsque l’auteur est un collègue de travail – ou une personne chargée du maintien de l’ordre et de la sécurité.
samira notiz-erklaeren: La loi attend de nous que nous montrions l’exemple.
hide samira fade 0.4
return

# zs
show samira notiz-erklaeren at right
: Une collègue de Salma parle de sa sœur : sa famille la menace pour qu’elle épouse un homme qu’elle ne veut pas. Que dit la loi ?
? Une affaire de famille – c’est la famille qui décide          -> zs_a
? Une infraction : contraindre au mariage par des menaces        -> zs_b
? Pas une infraction, tant que personne n’est frappé             -> zs_c

# zs_a
samira nachdenklich: On l’a longtemps vu ainsi. Depuis 2018, le mariage forcé est une infraction – même quand la famille est derrière.
-> s3b

# zs_b
samira freundlich: Exactement. Depuis 2018, quiconque contraint une personne au mariage en ayant recours à la violence ou à des menaces est puni.
-> s3b

# zs_c
samira ernst: Il n’y a pas besoin de coups. Contraindre quelqu’un au mariage par des menaces suffit déjà pour être puni.
-> s3b

# s3b
hide samira fade 0.4
call notiz3
-> z2

# notiz3
title "Fiche 3 – Ce qui protège Salma"
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
samira notiz-verweisen: Salma veut que ça s’arrête. C’est précisément pour cela que la loi prévoit des mesures de protection.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
samira: La plus importante pour elle est l’interdiction de contact : il n’a pas le droit de l’appeler, de lui écrire ni de s’approcher d’elle – par quelque moyen que ce soit.
samira: Cette interdiction peut s’appliquer dès la procédure, jusqu’à ce que le tribunal ait statué.
samira: En outre, il peut être averti formellement de ne pas passer à l’acte. Il doit alors s’engager à ne pas commettre d’agression.
title "Autres mesures de protection, possibles immédiatement" "Interdiction de disposer des biens communs · traitement à l’hôpital · établissement d’accueil, si elle en a besoin et le désire · ramener l’enfant avec la personne qui en a la garde au logement désigné par le tribunal"
samira: Sont aussi possibles immédiatement : interdire à l’agresseur de disposer des biens communs des époux, un placement à l’hôpital pour traitement, un établissement d’accueil si la femme en a besoin et le désire, et ramener l’enfant avec la personne qui en a la garde au logement désigné par le tribunal.
return

# z2
show samira notiz-erklaeren at right
: Salma a son propre logement et veut y rester. Quelle mesure de protection répond le mieux à son souhait que cela s’arrête ?
? Une interdiction de contact : ni appel, ni message, ni approche -> z2_a
? Un placement dans un établissement d’accueil                    -> z2_b
? Un entretien commun, pour qu’il se calme                        -> z2_c

# z2_a
samira freundlich: Exactement. L’interdiction de contact agit là où Salma subit la pression : sur les messages et devant l’école.
-> s4

# z2_b
samira nachdenklich: Un établissement d’accueil est là pour les femmes qui en ont besoin et le désirent. Salma veut rester chez elle. Ce qui l’aide avant tout, c’est une interdiction de contact.
-> s4

# z2_c
samira ernst: Un entretien commun la remet en contact avec l’homme dont elle veut être protégée. Ce qui l’aide, c’est une interdiction de contact.
-> s4

# s4
hide samira fade 0.4
call notiz4
-> z3

# notiz4
title "Fiche 4 – Qui ordonne, et quel est votre rôle"
show samira notiz-erklaeren at right fade 0.4
samira: Une interdiction de contact, nous ne pouvons pas l’ordonner nous-mêmes. C’est le ministère public, le juge d’instruction ou le tribunal qui le fait.
samira: Mais la femme peut la demander elle-même. Pour cela, elle doit savoir que cela existe.
samira notiz-ernst: S’il ne respecte pas l’interdiction de contact, il commet une infraction. Il risque jusqu’à deux ans de prison.
samira: Votre rôle : enregistrer ce qu’elle raconte. Lui dire qu’elle peut demander une interdiction de contact. Et transmettre l’affaire comme l’exigent vos instructions de service.
if rolle == "Nadia": samira: Et la question de Salma sur la confidentialité ? Confidentiel ne veut pas dire ne rien faire. Cela veut dire : seules les personnes qui doivent le savoir pour la protéger en sont informées.
return

# z3
show samira notiz-erklaeren at right
: Qu’est-ce qui relève de votre rôle quand Salma est assise en face de vous ?
? Lui dire qu’elle peut demander une interdiction de contact -> z3_a
? Appeler son ex-mari et lui interdire tout contact           -> z3_b
? Attendre qu’il l’agresse réellement                         -> z3_c

# z3_a
samira freundlich: Exactement : informer. Ordonner, cela revient au ministère public, au juge d’instruction ou au tribunal – demander, c’est le droit de Salma.
-> s5

# z3_b
samira ernst: Un appel de votre part n’a pas la valeur d’une interdiction. Il peut même mettre Salma en danger, si son ex-mari apprend ainsi qu’elle est venue ici. Votre rôle, c’est d’informer Salma.
-> s5

# z3_c
samira ernst: Attendre va à l’encontre de l’obligation de protéger. Les menaces sont déjà de la violence. Votre rôle, c’est d’informer Salma qu’elle peut demander une interdiction de contact.
-> s5

# s5
hide samira fade 0.4
call notiz5
-> s8

# notiz5
title "Fiche 5 – Où Salma peut s’adresser"
show samira notiz-erklaeren at right fade 0.4
samira: Salma n’a pas à s’en sortir seule. Pour cela, la loi a créé des cellules de prise en charge des femmes victimes de violence.
samira: Il en existe une {rolle == "Rachid" ? "à la Gendarmerie royale" : "à la Sûreté nationale"} – donc dans votre propre institution. Vous devriez savoir où se trouve la plus proche de votre poste.
samira: D’autres existent auprès des tribunaux et des services chargés de la santé, de la jeunesse et de la femme.
samira: Là, elle est accueillie. On l’écoute, on la soutient, on l’oriente et on l’accompagne.
samira: Comment accompagner une femme jusque-là, vous le verrez dans le module 3.
hide samira fade 0.4
return

# s8
bg stadt fade 1.5
title "Salma aujourd’hui"
show salma at center fade 0.8
salma: J’ai demandé l’interdiction de contact. Depuis quelques semaines, c’est plus calme.
salma: Pour mon compte, la cellule m’a indiqué une avocate.
salma: Ce qui m’a le plus aidée, c’est une phrase entendue au poste : « Vous pouvez le demander. » Jusque-là, je ne savais pas que j’en avais le droit.
hide salma fade 0.6
show samira rueckblick at right fade 0.5
samira: Trois questions vous aident à votre bureau : quelle violence subit-elle ? Quelle protection convient ? Que lui dis-je ?
samira rueckblick-freundlich: Ainsi, l’obligation de protéger devient quelque chose que vous pouvez faire dès aujourd’hui.
samira rueckblick-freundlich: Et si vous vivez ou avez vécu vous-même de la violence : personne ne devrait porter cela seul. Le service psychologique de votre institution offre un soutien confidentiel ; les centres d’écoute pour femmes peuvent aussi vous aider.
end salma_heute "Salma a demandé une interdiction de contact."
```

> **Aide-mémoire – trois questions au bureau :** Quelle violence subit-elle ? · Quelle protection convient ? · Que lui dis-je ?
>
> **Puni depuis 2018 :** mariage forcé · expulsion du conjoint du foyer conjugal · dissipation de ses biens pour échapper à la pension alimentaire · harcèlement sexuel dans les espaces publics et par message
>
> **Interdiction de contact :** ordonnée par le ministère public, le juge d’instruction ou le tribunal, aussi à la demande de la femme ; toute violation est punie · **Possibles immédiatement :** avertissement formel · interdiction de disposer des biens communs · traitement à l’hôpital · établissement d’accueil, si elle en a besoin et le désire · ramener l’enfant avec la personne qui en a la garde au logement désigné par le tribunal

Après l’histoire vient le quiz final, à la page « Quiz final ».

## Quiz final

Six questions sur ce que vous avez appris dans le cas de Salma – avec de nouveaux exemples. Le quiz est réussi à partir de 5 bonnes réponses sur 6 (80 %). Vous pouvez le refaire autant de fois que vous le souhaitez. Avec ▶, vous pouvez écouter chaque question et ses réponses.

    {{|>}}
*****
**1.** Chaque mois, un homme prend le salaire de sa femme et ne lui laisse que de l’argent pour les courses. Selon la loi 103-13, de quelle forme de violence s’agit-il ?

<!-- data-solution-button="false" -->
- [( )] violence corporelle
- [( )] violence sexuelle
- [(X)] violence économique
****************************************
**Violence économique :** il porte atteinte à ses droits économiques. Il n’a pas besoin de la toucher pour cela.
****************************************
*****

    {{|>}}
*****
**2.** Une jeune femme raconte que son père et son oncle la menacent pour qu’elle épouse un homme qu’elle ne veut pas. De quoi s’agit-il ?

<!-- data-solution-button="false" -->
- [( )] une infraction : l’expulsion du conjoint du foyer conjugal
- [(X)] une infraction : le mariage forcé par des menaces
- [( )] une affaire de famille, qui n’est pas punissable
****************************************
**Mariage forcé :** depuis la loi 103-13, contraindre une personne au mariage en ayant recours à la violence ou à des menaces est puni.
****************************************
*****

    {{|>}}
*****
**3.** Une femme rapporte que son mari veut vendre en secret la maison commune pour lui nuire. Quelle mesure de protection convient ?

<!-- data-solution-button="false" -->
- [( )] lui interdire de l’appeler ou de s’approcher d’elle
- [( )] la placer dans un établissement d’accueil, loin de la maison
- [(X)] lui interdire de disposer des biens communs
****************************************
**Protéger les biens :** la loi prévoit, comme mesure de protection immédiate, d’interdire à l’agresseur de disposer des biens communs des époux.
****************************************
*****

    {{|>}}
*****
**4.** Après une agression, une femme ne peut pas rentrer chez elle et souhaite aller dans un lieu sûr. Quelle mesure de protection convient ?

<!-- data-solution-button="false" -->
- [(X)] la placer dans un établissement d’accueil
- [( )] faire avertir formellement l’agresseur de ne pas l’agresser
- [( )] demander une interdiction de contact contre l’agresseur
****************************************
**Établissement d’accueil :** il est là pour les femmes qui en ont besoin et le désirent. Cette femme le souhaite expressément.
****************************************
*****

    {{|>}}
*****
**5.** Un collègue dit : « L’interdiction de contact, on la prononce nous-mêmes, tout simplement. » Qui peut l’ordonner pendant la procédure ?

<!-- data-solution-button="false" -->
- [( )] le commissariat ou la brigade de gendarmerie qui reçoit la plainte
- [( )] la cellule de prise en charge des femmes de la police ou de la gendarmerie
- [(X)] le ministère public, le juge d’instruction ou le tribunal
****************************************
**Le ministère public, le juge d’instruction ou le tribunal.** La femme peut la demander. Votre rôle, c’est de le lui dire.
****************************************
*****

    {{|>}}
*****
**6.** Pour finir, un cas : une femme vous montre des messages de son ancien fiancé : « Je vais détruire ta vie. » Elle ne veut pas faire d’histoires, seulement avoir la paix. Que faites-vous ?

<!-- data-solution-button="false" -->
- [( )] Je lui conseille de bloquer son numéro – tant qu’il ne l’agresse pas, ce n’est pas une affaire pour nous.
- [(X)] J’enregistre les menaces et je lui dis qu’elle peut demander une interdiction de contact.
- [( )] Je l’appelle, je l’avertis moi-même et je lui dis de la laisser tranquille.
****************************************
**Enregistrer et informer.** Les menaces sont déjà de la violence. Un avertissement formel est une mesure de protection prévue par la loi, pas un appel privé ; un appel de votre part n’a pas la valeur d’une interdiction et peut la mettre en danger. Indiquez-lui aussi la cellule de prise en charge des femmes.
****************************************
*****

## Sources

1. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes, Dahir n° 1-18-19 du 22 février 2018 ; version française au Bulletin officiel n° 6688 du 5 juillet 2018, p. 1384. Texte du ministère de la Justice : https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — art. 1 (formes de violence), art. 5 (nouveaux articles 88-1, 88-3, 323-1, 323-2, 429-1, 480-1, 503-1-1, 503-2-1, 526-1 du Code pénal), art. 8 (art. 82-5-2 de la loi relative à la procédure pénale : mesures de protection prises immédiatement), art. 9–10 (cellules de prise en charge des femmes victimes de violences), art. 18 (entrée en vigueur six mois après la publication)
2. Code pénal (Dahir n° 1-59-413 du 26 novembre 1962), section « Des menaces » — https://adala.justice.gov.ma/api/uploads/2025/01/07/code%20penal-1736256380053.pdf — art. 425–429 (menaces : menace écrite d’un crime contre les personnes ou les biens, art. 425 ; avec ordre ou sous condition, art. 426 ; menace verbale avec ordre ou sous condition, art. 427 ; autres menaces avec ordre ou sous condition, art. 429) ; l’art. 429-1, issu de la loi 103-13, porte ces peines au double, notamment lorsque l’auteur est l’époux, le conjoint divorcé ou le fiancé
3. Décret n° 2-18-856 du 10 avril 2019 pris pour l’application de la loi n° 103-13 relative à la lutte contre les violences faites aux femmes (cellules de prise en charge des femmes victimes de violences ; Bulletin officiel n° 6796 du 18 juillet 2019, p. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf
4. Human Rights Watch : Morocco: New Violence Against Women Law (26 février 2018) — https://www.hrw.org/news/2018/02/26/morocco-new-violence-against-women-law
