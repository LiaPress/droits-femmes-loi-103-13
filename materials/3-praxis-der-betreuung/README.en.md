<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  0.1.0
language: en
narrator: UK English Female
comment:  Module 3 of the course “Droits humains, droits des femmes et Loi 103-13” – the next step in first contact with a woman who has experienced violence. Draft version, translated from German (draft translation, to be reviewed).
import:   https://raw.githubusercontent.com/LiaTemplates/pixijs/0.5.1/README.md
script:   ./assets/portraits/portrait-animation.js
link:     https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&family=Noto+Sans+Mono:wght@400;600&display=swap
link:     ./assets/design/design.css

translation: Arabic README.ar.md
translation: French README.fr.md
translation: German README.md
-->

# Support in Practice

![A desk and an empty visitor’s chair in the warmly lit reception area of a station. Dusk is falling outside the window.](assets/images/hintergrund-empfang-abend.jpg)

                                 --{{0}}--
Welcome to Module 3. You will meet Imane. She comes to the station in the evening with her brother. You are on duty as Rachid with the gendarmerie or as Nadia with the police, and you decide what happens next. The module takes about eight minutes, followed by a quiz with six questions. The topic is violence within marriage. A woman says that her husband choked her and threatened to kill her. No violence is shown. You can pause at any time. And if you are affected yourself: you are not alone. The psychological service of your institution offers confidential support, and women’s counselling centres and the women’s helpline 8350 can help as well.

In this module you will meet Imane. She comes to the station in the evening with her brother. You are on duty – as Rachid with the gendarmerie or as Nadia with the police – and you decide what happens next.

* __Duration:__ about 8 minutes, then a final quiz with 6 questions (passed from 80 %, that is 5 correct answers; can be repeated as often as you like).
* __Content:__ The topic is violence within marriage. A woman says that her husband choked her and threatened to kill her. No violence is shown. You can pause at any time – the story will wait for you.
* __Characters:__ Imane, her brother Karim, Samira Bennani and all other characters are fictional, composed from many real experiences.
* __Basis:__ good practice according to the United Nations guidelines for the police and the justice sector, and Law 103-13. Where your service regulations lay down more specific rules, they take precedence.
* __If you are affected yourself:__ You are not alone. The psychological service of your institution offers confidential support; women’s counselling centres and the women’s helpline 8350 (around the clock) can help as well.

__How to use the story:__

* Continue: click, space bar or Enter key
* Decisions: click them, reach them with the Tab key, or press the keys 1 and 2
* 🗣 switches reading aloud on and off, ↶ goes one step back, ↺ starts again
* Esc leaves the stage

The story begins on the page “Imane’s evening”.

## Imane’s evening

```text @Pixi.story
story modul3-en "Imane – Module 3"
lang en-GB
option tts=on dim=on hint=on
// Samira and the symbols come from Module 1 and are stored locally in the learning package.
bg   empfang   assets/images/hintergrund-empfang-abend.jpg       alt="View across the desk to the visitor’s chair. Inside, a warm light is on; outside, dusk is falling."
bg   gespraech assets/images/hintergrund-gespraechsraum-abend.jpg alt="A quiet interview room with a closed door, two chairs and a water carafe. The evening sky can be seen through the window."
bg   stadt     assets/images/hintergrund-imanes-quartier.jpg     alt="A quiet lane in the morning light with a small shop and a blue-green awning."
image achten_symbol         assets/images/symbol-achten.png         type=courseimage height=0.24 y=0.39 alt="Symbol for respect: an open hand"
image schuetzen_symbol      assets/images/symbol-schuetzen.png      type=courseimage height=0.24 y=0.39 alt="Symbol for protect: a shield"
image gewaehrleisten_symbol assets/images/symbol-gewaehrleisten.png type=courseimage height=0.24 y=0.39 alt="Symbol for fulfil: an open door with light"
char samira  "Samira Bennani" type=courseportrait portrait=samira height=0.85 idle=none color=#2f6f8f voice="en-GB Female"
char imane   "Imane"          type=courseportrait portrait=imane height=0.79 idle=none color=#a64d29 voice="en-GB Female" pitch=1.1
char karim   "Karim"          type=courseportrait portrait=karim height=0.82 idle=none color=#8a7a5a voice="en-GB Male" pitch=0.9
char ich     "You"            base:man   color=#555555 voice="en-GB" pitch=0.95
char gedanke "Your thought"   base:man   color=#999999 voice="en-GB" rate=0.9
var rolle = ""
var achten = 0
var schuetzen = 0
var gewaehrleisten = 0

# start
show samira begruessung at center fade 0.6
samira: Welcome to Module 3. You know the three obligations – respect, protect, fulfil – and Law 103-13 with its support units for women.
show samira neutral at center
samira: Today is about the few minutes in which a woman is standing in front of you. What is the next step?
samira ernst: You will meet Imane. Her story, too, is invented – composed from many real experiences. The topic is violence within marriage: Imane talks about being choked and about a death threat. No violence is shown. You can pause at any time.
samira: In which role are you on duty today?
? As Rachid – gendarme, 49 years old         -> s2 [rolle = "Rachid"]
? As Nadia – police inspector, 34 years old  -> s2 [rolle = "Nadia"]

# s2
hide samira fade 0.4
bg empfang fade 1
title "An evening in spring"
: You are {rolle}, on evening duty {rolle == "Rachid" ? "with the gendarmerie in a small town near Fès" : "at a police station in Fès"}. A young woman and a man step up to your desk.
show karim at 25% fade 0.5
show imane at 54% fade 0.5
karim: Good evening. I’m Karim, her brother. My brother-in-law lost his temper today.
karim: We’ll sort this out within the family. She just needs a piece of paper, so that he sees it is serious.
: Imane says nothing. She pulls her sleeve down over her wrist.
if rolle == "Rachid": gedanke: Her brother is here. The family is taking care of it. Isn’t that enough?
if rolle == "Nadia": gedanke: The station is full. The brother speaks clearly – that saves time.
-> d1

# d1
: Imane is standing in front of your desk, Karim next to her. What do you do?
? I ask Karim to wait outside and speak with Imane alone.             -> s3a [achten += 1]
? I let Karim explain – he knows the situation and speaks for both.   -> s3b
hotspot 0.72,0.08,0.22,0.30 -> pause1 "Window – take a breath"

# pause1
: You can pause at any time. The story will wait for you here.
-> d1

# notiz1
title "Note card 1 – respect: alone and without pressure"
hide imane fade 0.3
hide karim fade 0.3
show achten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if achten == 1: samira notiz-verweisen: You gave Imane the chance to speak for herself. Respect means: she is an adult woman, not her family’s case.
if achten == 0: samira notiz-verweisen-ernst: Karim means well. But as long as he is talking, you are not hearing Imane. Respect means: she speaks for herself.
hide achten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Good practice means: a woman should be able to tell her story in a safe, confidential place.
samira: She decides who is present – even if it is her own family. Listen without judging.
samira: And ask your questions in such a way that, if possible, she has to tell her story only once. Every further telling hurts again.
hide samira fade 0.4
return

# s3a
call notiz1
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
if rolle == "Rachid": ich: Your brother is waiting outside. If you would rather talk to a woman, I will try to reach a female colleague.
if rolle == "Nadia": ich: Your brother is waiting outside. Nobody can hear us here.
imane: It wasn’t just an argument. His hands were on my throat. I couldn’t breathe.
imane: He says: if you leave, I’ll kill you. Since I went back to work, it has been getting worse.
imane: My son is with my mother. He is four.
imane: I only need a medical certificate, don’t I? Then I’ll go.
-> d2a

# d2a
if rolle == "Rachid": gedanke: No certificate, no file. That’s how we have always done it.
if rolle == "Nadia": gedanke: She can bring a certificate tomorrow. It’s late today.
: Imane wants to leave. What do you do?
? I ask about the danger and make sure she receives care today.      -> s4a [schuetzen += 1]
? I tell her: “Come back tomorrow with a medical certificate.”        -> s4b
hotspot 0.72,0.08,0.22,0.30 -> pause2a "Window – take a breath"

# pause2a
: You can pause at any time. The story will wait for you here.
-> d2a

# s3b
call notiz1
show karim at 25% fade 0.4
show imane at 54% fade 0.4
karim: An argument between husband and wife. He pushed her. Nothing serious.
karim: If people find out about this … We just want him to calm down.
: Imane looks at the floor. She has not said a word yet.
-> d2b

# d2b
if rolle == "Rachid": gedanke: Pushed. That happens in the best of families.
if rolle == "Nadia": gedanke: Three more people are waiting outside.
: What do you do?
? I ask Imane into a quiet room and ask her myself about the danger. -> s4c [schuetzen += 1]
? I note down “argument between spouses” and advise her to come back with a medical certificate. -> s4d
hotspot 0.72,0.08,0.22,0.30 -> pause2b "Window – take a breath"

# pause2b
: You can pause at any time. The story will wait for you here.
-> d2b

# notiz2
title "Note card 2 – protect: ask about the danger, do not send her away"
hide imane fade 0.3
hide karim fade 0.3
show schuetzen_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if schuetzen == 1: samira notiz-verweisen: You asked about the danger before Imane left. That protects her.
if schuetzen == 0: samira notiz-verweisen-ernst: A medical certificate is important. But a woman who is sent away often does not come back.
hide schuetzen_symbol fade 0.3
show samira notiz-erklaeren at right
title "Serious warning signs" "Strangulation · a threat to kill her · a weapon · the violence is getting worse · she wants to separate"
samira: Some signs are particularly serious: strangulation. The threat to kill her. A weapon. Violence that is getting worse. And the period when a woman wants to separate.
samira notiz-ernst: Strangulation often leaves hardly any visible trace. Yet it is one of the strongest signs that a man may later kill.
samira: Ask about it. Ask where the children are – and where she will be safe tonight: with relatives she trusts, or in a shelter.
samira notiz-ernst: Nobody should have to wait or be sent away before we have listened.
samira: She can get the medical certificate at the support unit in the hospital. There she is treated and examined. The certificate should be free of charge for her.
hide samira fade 0.4
return

# s4a
call notiz2
show imane at center
ich: Has he ever threatened you like this before? Is there a weapon at home?
imane: He once had a knife in his hand. Since then I have been sleeping badly.
: You make sure that Imane is examined at the hospital this very evening. Before she sets off, she says:
-> s5

# s4b
call notiz2
show imane at center
imane: Tomorrow. All right.
: Imane stands up. Karim is waiting outside. You do not know where she will sleep tonight. At the door she turns round once more:
-> s5

# s4c
call notiz2
hide karim fade 0.4
bg gespraech fade 1
show imane at center fade 0.5
imane: He didn’t just push me. His hands were on my throat.
imane: He says: if you leave, I’ll kill you. My son is with my mother.
: You make sure that Imane is examined at the hospital this very evening. Before she sets off, she says:
-> s5

# s4d
call notiz2
show karim at 25% fade 0.4
show imane at 54% fade 0.4
: You note down “argument between spouses”. Karim nods, satisfied, and walks to the door. Imane follows him, then stops:
hide karim fade 0.3
-> s5

# s5
show imane at center
imane: I don’t want to file a complaint. He is my son’s father.
if rolle == "Nadia": imane: Does my brother have to know everything?
if rolle == "Rachid": gedanke: No complaint, no file. Then it’s her business.
if rolle == "Nadia": gedanke: Without a complaint, it will be a file nobody reads.
: Imane turns towards the door. What do you do?
? I respect that, record what she has told me and connect her with the support unit. -> s5_ok [gewaehrleisten += 1]
? I tell her honestly: “Without a complaint, we can’t do anything for you.”            -> s5_nein
hotspot 0.72,0.08,0.22,0.30 -> pause3 "Window – take a breath"

# pause3
: You can pause at any time. The story will wait for you here.
-> s5

# s5_ok
ich: You don’t have to file a complaint today. I will write down what you have told me. It stays on record if you decide differently later.
ich: I will now put you in touch with the support unit for women. They will explain to you what protection is available.
if rolle == "Nadia": ich: Your brother will not hear about it from us.
call notiz3
-> ende

# s5_nein
imane: Then I’ll go.
: Imane goes out. Karim is waiting outside.
call notiz3
-> ende

# notiz3
title "Note card 3 – fulfil: a next step, even without a complaint"
hide imane fade 0.3
hide karim fade 0.3
show gewaehrleisten_symbol at 28% fade 0.4
show samira notiz-verweisen at right fade 0.4
if gewaehrleisten == 1: samira notiz-verweisen: Imane does not leave empty-handed. She has a next step.
if gewaehrleisten == 0: samira notiz-verweisen-ernst: “Without a complaint, we can’t do anything” – that is not true. And it closes a door.
hide gewaehrleisten_symbol fade 0.3
show samira notiz-erklaeren at right
samira: Whether she files a complaint is for Imane to decide – with all the information she needs to do so.
samira: That includes: she can also file the complaint later – with you or directly with the public prosecutor.
samira: The support unit for women receives her, listens to her, supports her, shows her the way and accompanies her. That is what Law 103-13 says.
samira: And you can still record what she tells you. Good practice means: every reported act of violence against a woman is recorded.
if rolle == "Rachid": samira: Not every brigade has its own support unit. In that case, call the responsible one – an address alone is not yet a next step.
samira notiz-ernst: How and to whom you pass the case on is set out in your service regulations.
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
title "Imane today"
show imane at center fade 0.8
imane: Today I work in the shop again. My son goes to school; we live with my mother.
imane: I filed the complaint two weeks later. What I had said that evening had been written down. I didn’t have to start all over again.
call rueckblick
end e1_neuanfang "Imane has made a new start with her son."

# e2
bg stadt fade 1.5
title "Imane today"
show imane at center fade 0.8
imane: That evening someone helped me – but not completely. I had to find the rest of the way myself.
imane: Today my son and I live with my mother. It took longer than it needed to.
call rueckblick
end e2_umweg "Imane found her way – by a detour."

# e3
bg stadt fade 1.5
title "Imane today"
show imane at center fade 0.8
imane: I went back, for a few months. Then a colleague at the shop gave me the number of the helpline.
imane: Today I know where to find help. Back then I didn’t.
call rueckblick
end e3_spaet "Imane found help – months later, somewhere else."

# e4
bg stadt fade 1.5
title "Imane today"
show imane at center fade 0.8
imane: I went back. My brother says it’s better this way.
imane: The paper from back then says: argument between spouses. Sometimes I wonder who wrote it down like that.
call rueckblick
end e4_zurueck "Imane went back."

# rueckblick
hide imane fade 0.6
bg gespraech fade 1
show samira rueckblick at right fade 0.5
samira: Let us look back.
show achten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Respect: {achten > 0 ? "fulfilled" : "missed"}.
if achten == 0: samira: Respect means: Imane speaks for herself – alone, if she wants to.
hide achten_symbol fade 0.3
show schuetzen_symbol at 28% fade 0.3
samira rueckblick-verweisen: Protect: {schuetzen > 0 ? "fulfilled" : "missed"}.
if schuetzen == 0: samira: Protect means: asking about the danger and making sure she receives care today – not putting it off until tomorrow.
hide schuetzen_symbol fade 0.3
show gewaehrleisten_symbol at 28% fade 0.3
samira rueckblick-verweisen: Fulfil: {gewaehrleisten > 0 ? "fulfilled" : "missed"}.
if gewaehrleisten == 0: samira: Fulfil means: she leaves with a next step – even without a complaint.
hide gewaehrleisten_symbol fade 0.3
show samira rueckblick at right
title "Three steps in first contact" "speak with her alone · ask about the danger · give her a next step"
samira: Three steps help you, at the police station just as at the gendarmerie brigade: speak with her alone. Ask about the danger. Give her a next step.
if achten + schuetzen + gewaehrleisten < 2: samira rueckblick-ernst: That Imane went back was not her failure. The help was missing.
if rolle == "Rachid": samira rueckblick-ernst: “The family is taking care of it” – often that is true. But whether Imane is safe there, only Imane can say.
if rolle == "Nadia": samira rueckblick-ernst: A full station, a brother who speaks clearly – that saves time. But the time Imane needs is not time lost.
samira: Imane’s story is invented. The evenings at the station are real. You can start again at any time and choose a different path.
samira rueckblick-freundlich: And if you are experiencing or have experienced violence yourself: you are not alone. The psychological service of your institution offers confidential support, and women’s counselling centres and the helpline 8350 can help as well.
return
```

> **Memory aid – three steps in first contact:** speak with her alone · ask about the danger · give her a next step
>
> **Serious warning signs:** strangulation (even without visible marks) · a threat to kill her · a weapon · the violence is getting worse · she wants to separate. Also ask: Where are the children? Where will she be safe tonight?
>
> **Do not send her away:** listen today and make sure she receives medical care. The medical certificate is issued by the support unit in the hospital; it should be free of charge for the woman.
>
> **Even without a complaint:** record what she tells you · inform her of her options (a complaint can also be filed later, including directly with the public prosecutor) · connect her with the support unit for women · pass the case on as your service regulations require
>
> **Women’s helpline:** 8350, around the clock (as of September 2026)

After the story comes the final quiz on the page “Final quiz”.

## Final quiz

Six questions about what you learned in Imane’s story – with new examples. You pass the quiz with 5 out of 6 correct answers (80 %). You can repeat it as often as you like. With ▶ you can have each question and its answers read aloud.

    {{|>}}
*****
**1.** A woman comes in with her mother-in-law. The mother-in-law answers every question; the woman stays silent. What do you do first?

<!-- data-solution-button="false" -->
- [( )] I let the mother-in-law explain – she knows the family.
- [(X)] I ask the woman whether she would like to speak with me alone.
- [( )] I ask them both to come back separately tomorrow.
****************************************
**Speak with her alone:** The woman decides who is present. As long as others speak for her, you do not hear her. Sending her away does not help her.
****************************************
*****

    {{|>}}
*****
**2.** Which piece of information is a particularly serious warning sign for a woman’s safety?

<!-- data-solution-button="false" -->
- [( )] The couple have been arguing about housekeeping money for months.
- [( )] Her husband was loud today and slammed the doors.
- [(X)] Her husband choked her and threatened to kill her.
****************************************
**Strangulation and a death threat** are among the most serious warning signs – as are a weapon, violence that is getting worse, and the period of a separation. Ask about them.
****************************************
*****

    {{|>}}
*****
**3.** After an attack, a woman has pain in her arm. She does not have a medical certificate. What is the next step?

<!-- data-solution-button="false" -->
- [(X)] I listen to her today and make sure she receives care.
- [( )] I only record anything once she comes back with a medical certificate.
- [( )] I advise her to wait and see whether the pain goes away by itself.
****************************************
**Do not send her away:** Listening and medical care come first. The certificate is issued by the support unit in the hospital – it should be free of charge for her.
****************************************
*****

    {{|>}}
*****
**4.** A woman tells you that her husband beats her, but she does not want to file a complaint. What do you do?

<!-- data-solution-button="false" -->
- [( )] I close the matter – without a complaint, there is no case.
- [(X)] I record what she tells me and tell her about the support unit.
- [( )] I press her to file a complaint – otherwise it is sure to happen again.
****************************************
**Respect her decision and still act:** Whether she files a complaint is her decision. You can still record, inform and offer a next step.
****************************************
*****

    {{|>}}
*****
**5.** What does the support unit for women do under Law 103-13?

<!-- data-solution-button="false" -->
- [( )] It mediates between the spouses until they are reconciled.
- [( )] It orders protective measures such as a no-contact order itself.
- [(X)] It receives the woman, listens to her, supports and accompanies her.
****************************************
**Receiving, listening, supporting, showing the way, accompanying** – that is how the law describes its tasks. A no-contact order is issued by the public prosecutor, the investigating judge or the court.
****************************************
*****

    {{|>}}
*****
**6.** Finally, a case: Late in the evening, a woman comes in with two children. Her husband has threatened to kill her. Her uncle wants to take her home and calm the husband down. She herself is afraid to go home. What do you do?

<!-- data-solution-button="false" -->
- [(X)] I ask where she will be safe tonight and, together with the support unit, offer her a place in a shelter.
- [( )] I trust the uncle – the family will take her home and talk calmly with the husband.
- [( )] I call the husband and tell him clearly that he must leave her alone tonight.
****************************************
**Safety first:** A death threat is a serious warning sign, and she herself is afraid. Ask where she will be safe; shelters exist for women who need and want them. A call to the husband can put her at risk.
****************************************
*****

## Sources

1. UN Women, UNFPA, WHO, UNDP, UNODC: Essential Services Package for Women and Girls Subject to Violence. Module 3: Justice and Policing (2015) — https://icclr.org/wp-content/uploads/2019/06/Essential-Services-Package-Module-3-en.pdf (French: https://aa.unfpa.org/sites/default/files/resource-pdf/Essential-Services-Package-Module-3-fr_1.pdf) — 2.3 (first contact: safe, confidential place, listening without judgement, telling the story only once if possible, recording every reported act of violence), 3.1–3.3 (no waiting and no sending away, medical care), 8.3 (risk assessment: threats, weapons, escalating violence, state of the relationship)
2. Loi n° 103-13 relative à la lutte contre les violences faites aux femmes (Bulletin Officiel n° 6688 of 5 July 2018) — https://adala.justice.gov.ma/api/uploads/2024/02/29/lutte%20contre%20les%20violences%20faites%20aux%20femmes-1709213422103.pdf — Art. 10 (support units for women: reception, listening, support, guidance, accompaniment; also within the Sûreté nationale and the Gendarmerie royale)
3. Décret n° 2-18-856 du 10 avril 2019 pris pour l'application de la loi n° 103-13 (Bulletin Officiel n° 6796 of 18 July 2019, p. 1676) — https://adala.justice.gov.ma/api/uploads/2025/10/23/decret%20%20n%C2%B0%202-18-856%20pris%20pour%20l'application%20de%20la%20loi%20n%C2%B0%20103-13-1761207383620.pdf — Art. 2 (support units in the decentralised services of the Sûreté nationale and the Gendarmerie royale)
4. CGRA (Belgium): COI Focus Maroc. La prise en charge des femmes victimes de violences (11 September 2026), pp. 25–28 — https://www.ecoi.net/en/file/local/2145112/coi_focus_maroc._la_prise_en_charge_des_femmes_victimes_de_violences_20260911.pdf — helpline 8350 (p. 26), support units in hospitals (treatment, medical certificate), cost of the certificate: should be free of charge, but some hospitals charge for it (p. 27), complaint also possible directly with the public prosecutor (p. 28)
5. Association Adala / DCAF: La réponse du secteur de la justice aux violences faites aux femmes au Maroc (December 2023) — https://www.dcaf.ch/sites/default/files/publications/documents/VAW-morocco_FR.pdf — recommendation to the Ministry of Health to issue medical certificates free of charge to women who have experienced violence
6. Glass, N. et al.: Non-fatal strangulation is an important risk factor for homicide of women. Journal of Emergency Medicine 35(3), 2008, pp. 329–335 — https://pmc.ncbi.nlm.nih.gov/articles/PMC2573025 — strangulation as a strong warning sign for later homicide
