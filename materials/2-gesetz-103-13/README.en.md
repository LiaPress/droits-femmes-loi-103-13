<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: en
narrator: UK English Female
comment:  Module 2 of the course “Droits humains, droits des femmes et Loi 103-13” – what Law 103-13 changes in the everyday work of the police and the gendarmerie. Draft version, translated from German (draft translation, to be reviewed).
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Arabic README.ar.md
translation: French README.fr.md
translation: German README.md
-->

# Law 103-13

![A quiet street in Fès with a blue-green school gate and a tree in the morning light.](assets/images/hintergrund-salmas-schule.jpg)

                                 --{{0}}--
Welcome to Module 2. You will meet Salma, a teacher who is being threatened after her divorce. Using her case, Samira Bennani explains what Law 103-13 means for your work. You are on duty as Rachid with the gendarmerie or as Nadia with the police. The module takes about eight minutes, followed by a quiz with six questions. The topic is threats after a separation, but no violence is shown. You can pause at any time. And if you are affected yourself: you are not alone. The psychological service of your institution offers confidential support, and women’s counselling centres can help as well.

In this module you will meet Salma, a teacher who is being threatened after her divorce. Using her case, Samira Bennani explains what Law 103-13 means for your work. You are on duty – as Rachid with the gendarmerie or as Nadia with the police.

* __Duration:__ about 8 minutes, then a final quiz with 6 questions (passed from 80 %, that is 5 correct answers; can be repeated as often as you like).
* __Content:__ The topic is threats after a separation. No violence is shown. You can pause at any time – the story will wait for you.
* __Characters:__ Salma, Samira Bennani and all other characters are fictional, composed from many real experiences.
* __If you are affected yourself:__ You are not alone. The psychological service of your institution offers confidential support; women’s counselling centres can help as well.

__How to use the story:__

* Continue: click, space bar or Enter key
* Decisions and questions: click them, reach them with the Tab key, or press the keys 1, 2 and 3
* 🗣 switches reading aloud on and off, ↶ goes one step back, ↺ starts again
* Esc leaves the stage

The story begins on the page “Salma’s case”.

## Salma’s case

```text @Pixi.story
story modul2-en "Salma – Module 2"
lang en-GB
option tts=on dim=on hint=on
// Samira and the protect symbol come from Module 1 and are stored locally in the learning package.
bg   empfang assets/images/hintergrund-empfang-schichtende.jpg alt="View across the desk to the empty visitor’s chair. Late sunlight falls through the window into the reception area."
bg   stadt   assets/images/hintergrund-salmas-schule.jpg       alt="A quiet street in Fès with a blue-green school gate and a tree in the morning light."
image schuetzen_symbol assets/images/symbol-schuetzen.png type=courseimage height=0.24 y=0.39 alt="Symbol for protect: a shield"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="en-GB Female"
char salma   "Salma"          assets/images/figur-salma.png talk=assets/images/figur-salma-talk.png blink=assets/images/figur-salma-blink.png height=0.82 idle=none color=#a64d29 voice="en-GB Female" pitch=1.05
char gedanke "Your thought"   base:man   color=#999999 voice="en-GB" rate=0.9
var rolle = ""

# start
show samira begruessung at center fade 0.6
samira: Welcome back. In Module 1 you saw: Morocco has committed itself to respecting, protecting and fulfilling women’s rights.
show samira neutral at center
samira: Today is about the tool that makes protection work in your daily duty: Law 103-13 of 2018.
samira ernst: You will meet Salma. Her story, too, is invented – composed from many real experiences. The topic is threats after a separation. No violence is shown. You can pause at any time.
samira: In which role are you on duty today?
? As Rachid – gendarme, 49 years old         -> s2 [rolle = "Rachid"]
? As Nadia – police inspector, 34 years old  -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "Shortly before the end of the shift"
: You are {rolle}, on duty {rolle == "Rachid" ? "with the gendarmerie in a small town near Fès" : "at a police station in Fès"}. It is shortly before the end of your shift.
show salma at center from offright 1s
salma: I am a teacher. I have been divorced for a year. He has never accepted it.
salma: Every evening there were messages. First accusations. Then: “I know where you live.”
salma: Then he stood outside the school. In front of my pupils.
salma: He still has my bank card. My salary goes into an account that only he can access.
salma: I didn’t want any trouble. I just wanted it to stop.
if rolle == "Rachid": gedanke: Divorced, a teacher, she can manage on her own. Is this really a case for us?
if rolle == "Nadia": salma: I also teach the children of police officers. Will this stay between us?
hide salma fade 0.4
call notiz1
-> z1

# notiz1
title "Note card 1 – What counts as violence"
show samira notiz-erklaeren at right fade 0.4
samira: What Salma is experiencing has a name. Law 103-13 begins with a definition.
samira: Violence against women is any act – and also any omission – that harms a woman because of her sex.
samira: The law names four forms: physical, sexual, psychological and economic.
samira: Anyone who threatens a woman to intimidate her commits psychological violence. Anyone who takes away her access to her money commits economic violence. Nobody has to touch her for that.
if rolle == "Rachid": samira notiz-ernst: You asked yourself whether this is a case for us. The law says: yes.
return

# z1
show samira notiz-erklaeren at right
: Which forms of violence do you recognise in Salma’s case?
? Only psychological violence: the threatening messages -> z1_a
? Psychological and economic violence                   -> z1_b
? No violence yet – he has not touched her              -> z1_c

# z1_a
samira nachdenklich: The messages, yes. And the bank card? Without it, Salma cannot get to her salary. That is economic violence.
-> s3

# z1_b
samira freundlich: Exactly. The threatening messages are meant to intimidate Salma – psychological violence. The withheld bank card cuts her off from her salary – economic violence.
-> s3

# z1_c
samira ernst: The law sees it differently. Violence does not need a blow: threats are psychological violence, and the withheld bank card is economic violence.
-> s3

# s3
hide samira fade 0.4
call notiz2
-> zs

# notiz2
title "Note card 2 – What is now a criminal offence"
show samira notiz-erklaeren at right fade 0.4
samira: The law also amended the Penal Code. For Salma this means: if a husband or a divorced husband makes threats, the penalty is doubled.
title "New criminal offences since 2018" "Forced marriage · throwing a spouse out of the home · squandering one’s own assets to avoid paying maintenance · sexual harassment in public spaces and by message"
samira: Since 2018, the following have also been criminal offences: forced marriage, throwing a spouse out of the shared home, squandering one’s own assets to avoid maintenance or other claims, and sexual harassment in public spaces and by message.
samira notiz-ernst: For sexual harassment, the penalty is also doubled if the perpetrator is a work colleague – or someone responsible for maintaining order and security.
samira notiz-erklaeren: The law expects us to set an example.
hide samira fade 0.4
return

# zs
show samira notiz-erklaeren at right
: A colleague of Salma’s talks about her sister: the family is threatening her so that she will marry a man she does not want. What does the law say?
? A family matter – it is for the family to decide     -> zs_a
? A criminal offence: forcing a marriage with threats  -> zs_b
? Not a criminal offence, as long as nobody is beaten  -> zs_c

# zs_a
samira nachdenklich: That is how it was seen for a long time. Since 2018, forced marriage has been a criminal offence – even when the family is behind it.
-> s3b

# zs_b
samira freundlich: Exactly. Since 2018, anyone who forces someone into marriage through violence or threats has been committing a criminal offence.
-> s3b

# zs_c
samira ernst: No beating is needed. Forcing someone into marriage with threats is already a criminal offence.
-> s3b

# s3b
hide samira fade 0.4
call notiz3
-> z2

# notiz3
title "Note card 3 – What protects Salma"
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
samira notiz-verweisen: Salma wants it to stop. That is exactly what the law’s protective measures are for.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
samira: The most important one for her is a no-contact order: he may not call her, write to her or approach her – by any means.
samira: The order can already apply during the proceedings, until the court has reached its decision.
samira: In addition, he can be formally warned not to carry out his threat. He must then undertake not to attack her.
title "Further protective measures, possible immediately" "Ban on disposing of joint assets · treatment in hospital · a shelter, if she needs and wants it · returning a child with the person who has custody to the home designated by the court"
samira: Also possible immediately: banning the perpetrator from disposing of the spouses’ joint assets, treatment in hospital, a shelter if the woman needs and wants one, and returning a child with the person who has custody to the home designated by the court.
return

# z2
show samira notiz-erklaeren at right
: Salma has her own flat and wants to stay there. Which protective measure best fits her wish for it to stop?
? A no-contact order: no calls, no messages, no approaching her -> z2_a
? Placement in a shelter                                        -> z2_b
? A joint conversation so that he calms down                    -> z2_c

# z2_a
samira freundlich: Exactly. The no-contact order targets exactly where Salma is being harassed: the messages and the school.
-> s4

# z2_b
samira nachdenklich: A shelter is there for women who need and want one. Salma wants to stay at home. What helps her most is a no-contact order.
-> s4

# z2_c
samira ernst: A joint conversation brings her back into contact with the very man she wants to be protected from. What helps her is a no-contact order.
-> s4

# s4
hide samira fade 0.4
call notiz4
-> z3

# notiz4
title "Note card 4 – Who orders it, and what you do"
show samira notiz-erklaeren at right fade 0.4
samira: We cannot impose a no-contact order ourselves. That is done by the public prosecutor, the investigating judge or the court.
samira: But the woman can apply for it herself. To do so, she has to know that it exists.
samira notiz-ernst: If he breaches the no-contact order, he commits a criminal offence. He faces up to two years in prison.
samira: Your part is: record what she tells you. Tell her that she can apply for a no-contact order. And pass the case on as your service regulations require.
if rolle == "Nadia": samira: And Salma’s question about confidentiality? Confidential does not mean doing nothing. It means: only those who need to know for her protection find out about it.
return

# z3
show samira notiz-erklaeren at right
: What is part of your role when Salma is sitting in front of you?
? Telling her that she can apply for a no-contact order -> z3_a
? Calling her ex-husband and forbidding him any contact -> z3_b
? Waiting until he actually attacks her                 -> z3_c

# z3_a
samira freundlich: Exactly: inform her. The public prosecutor, the investigating judge or the court may order it – Salma may apply for it.
-> s5

# z3_b
samira ernst: A call from you is not an effective ban. It can even put Salma at risk if her ex-husband learns from it that she was here. Your part is to inform Salma.
-> s5

# z3_c
samira ernst: Waiting goes against the duty to protect. Threats already are violence. Your part is to inform Salma that she can apply for a no-contact order.
-> s5

# s5
hide samira fade 0.4
call notiz5
-> s8

# notiz5
title "Note card 5 – Where Salma can go"
show samira notiz-erklaeren at right fade 0.4
samira: Salma does not have to manage this alone. For this purpose, the law has created support units for women.
samira: There is one {rolle == "Rachid" ? "within the Gendarmerie royale" : "within the Sûreté nationale"} – that is, in your own institution. You should know where the nearest one for your station is.
samira: Others exist at the courts and in the services responsible for health, youth and women.
samira: There she is received. Staff listen to her, support her, show her the way and accompany her.
samira: You will see how to accompany a woman there in Module 3.
hide samira fade 0.4
return

# s8
bg stadt fade 1.5
title "Salma today"
show salma at center fade 0.8
salma: I applied for the no-contact order. For a few weeks now, things have been calmer.
salma: About my account, the support unit gave me the name of a lawyer.
salma: What helped me most was one sentence at the station: “You can apply for that.” Until then I didn’t know I was allowed to.
hide salma fade 0.6
show samira rueckblick at right fade 0.5
samira: Three questions help you at the desk: What violence is she experiencing? Which protection fits? What do I tell her?
samira rueckblick-freundlich: This turns the duty to protect into something you can do today.
samira rueckblick-freundlich: And if you are experiencing or have experienced violence yourself: you are not alone. The psychological service of your institution offers confidential support, and women’s counselling centres can help as well.
end salma_heute "Salma applied for a no-contact order."
```

> **Memory aid – three questions at the desk:** What violence is she experiencing? · Which protection fits? · What do I tell her?
>
> **New criminal offences since 2018:** forced marriage · throwing a spouse out of the home · squandering one’s own assets to avoid paying maintenance · sexual harassment in public spaces and by message
>
> **No-contact order:** ordered by the public prosecutor, the investigating judge or the court, also at the woman’s request; a breach is a criminal offence · **Possible immediately:** formal warning · ban on disposing of joint assets · treatment in hospital · a shelter, if she needs and wants it · returning a child with the person who has custody to the home designated by the court

After the story comes the final quiz on the page “Final quiz”.

## Final quiz

Six questions about what you learned in Salma’s case – with new examples. You pass the quiz with 5 out of 6 correct answers (80 %). You can repeat it as often as you like. With ▶ you can have each question and its answers read aloud.

    {{|>}}
*****
**1.** Every month, a man takes his wife’s wages from her and gives her money only for shopping. Which form of violence is this under Law 103-13?

<!-- data-solution-button="false" -->
- [( )] physical violence
- [( )] sexual violence
- [(X)] economic violence
****************************************
**Economic violence:** He interferes with her economic rights. He does not have to touch her for that.
****************************************
*****

    {{|>}}
*****
**2.** A young woman tells you that her father and her uncle are threatening her so that she will marry a man she does not want. What is this?

<!-- data-solution-button="false" -->
- [( )] a criminal offence: throwing a spouse out of the home
- [(X)] a criminal offence: forced marriage with threats
- [( )] a family matter that is not a criminal offence
****************************************
**Forced marriage:** Since Law 103-13, it has been a criminal offence to force someone into marriage through violence or threats.
****************************************
*****

    {{|>}}
*****
**3.** A woman reports that her husband wants to sell the shared house secretly in order to harm her. Which protective measure fits?

<!-- data-solution-button="false" -->
- [( )] banning him from calling her or approaching her
- [( )] placing her in a shelter, away from the house
- [(X)] banning him from disposing of the joint assets
****************************************
**Securing assets:** The law provides, as an immediate protective measure, for banning the perpetrator from disposing of the spouses’ joint assets.
****************************************
*****

    {{|>}}
*****
**4.** After an attack, a woman cannot return home and wants to go somewhere safe. Which protective measure fits?

<!-- data-solution-button="false" -->
- [(X)] placing her in a shelter
- [( )] having the perpetrator formally warned not to attack her
- [( )] applying for a no-contact order against the perpetrator
****************************************
**Shelter:** It is there for women who need and want it. This woman explicitly wants it.
****************************************
*****

    {{|>}}
*****
**5.** A colleague says: “We’ll just issue the no-contact order ourselves.” Who can order it during the proceedings?

<!-- data-solution-button="false" -->
- [( )] the police or gendarmerie station where the complaint is received
- [( )] the support unit for women at the police or gendarmerie
- [(X)] the public prosecutor, the investigating judge or the court
****************************************
**The public prosecutor, the investigating judge or the court.** The woman can apply for it. Your part is to tell her so.
****************************************
*****

    {{|>}}
*****
**6.** Finally, a case: A woman shows you messages from her former fiancé: “I’ll ruin your life.” She does not want a big fuss, just peace. What do you do?

<!-- data-solution-button="false" -->
- [( )] I advise her to block his number – as long as he does not attack her, it is not a case for us.
- [(X)] I record the threats and tell her that she can apply for a no-contact order.
- [( )] I call him, warn him myself and tell him to leave her alone.
****************************************
**Record and inform.** Threats already are violence. A formal warning is a protective measure under the law, not a private phone call; a call from you is not an effective ban and can put her at risk. Also tell her about the support unit for women.
****************************************
*****

## Sources

1. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes, Dahir n° 1-18-19 du 22 février 2018; French version in Bulletin Officiel n° 6688 of 5 July 2018, p. 1384. Text published by the Ministry of Justice: https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — Art. 1 (forms of violence), Art. 5 (new Articles 88-1, 88-3, 323-1, 323-2, 429-1, 480-1, 503-1-1, 503-2-1, 526-1 of the Penal Code), Art. 8 (Art. 82-5-2 of the Code of Criminal Procedure: immediate protective measures), Art. 9–10 (support units for women), Art. 18 (entry into force six months after publication)
2. Code pénal (Dahir n° 1-59-413 du 26 novembre 1962), section “Des menaces” — https://adala.justice.gov.ma/api/uploads/2025/01/07/code%20penal-1736256380053.pdf — Art. 425–429 (threats: in writing, of a crime against persons or property, Art. 425; with an order or a condition, Art. 426; orally, with an order or a condition, Art. 427; other threats with an order or a condition, Art. 429); Art. 429-1, introduced by Law 103-13, doubles these penalties, among other cases, when the threat is made by the husband, the divorced husband or the fiancé
3. Implementing Decree No. 2-18-856 of 10 April 2019 (support units for women; French in Bulletin Officiel n° 6796 of 18 July 2019, p. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf
4. Human Rights Watch: Morocco: New Violence Against Women Law (26 February 2018) — https://www.hrw.org/news/2018/02/26/morocco-new-violence-against-women-law
