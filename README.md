# Idea Prompt: AI for a Settled Mind and Liberation — BMI × AI Meditation Coaching / 心を整え解脱へ導くAI — BMI×AI瞑想コーチング

> This is not a finished product. It is an idea seed. Please copy a prompt, give it to your AI, and share what comes out.
> これは完成品ではなく「アイデアの種」です。プロンプトをコピーしてAIに渡し、出てきたものを共有してください。

[English](#english) | [日本語](#日本語) | [詳しい調査ノート（日本語）: 上座部仏教とヨガの瞑想の地図](docs/meditation-maps-ja.md)

---

# English

## Why this repository exists

I cannot build this myself. But an AI's answer depends on the context of the person using it. If a BMI researcher, a neuroscientist, a developer, or a meditation teacher gives these prompts to their AI, the result may be far closer to reality than anything I can get. **Please try it, and please share this repository.**

## The idea

AI that helps the mind notice itself. When the mind falls into a negative loop such as rumination, the AI gently brings awareness at that moment. Phone notifications compete to steal our attention for ads and algorithms. This would be the opposite: used only for the user's own peace of mind.

The first goal is simple and measurable: **less rumination, a steadier mind.** But the real aim is older than any technology. Contemplative traditions have long said that suffering comes from the mind grasping at its own thoughts, and that freedom comes from seeing this clearly. Buddhism calls the goal liberation (vimutti, moksha).

## Two pillars

| | Pillar 1: AI × BMI | Pillar 2: AI meditation coaching |
| --- | --- | --- |
| How it knows your mind | Reads brain signals (EEG now; implanted BMI in the future) | Talks with you: what you practised, what you noticed, what you felt |
| What it gives | Real-time awareness ("You are going in circles right now") and support for deep meditation | Instruction, interviews after each sitting, and guidance along the traditional path |
| When it is possible | Partly now with EEG; the full vision needs future BMIs | **Today**, with any capable AI |

The two pillars meet: the coach hears what you experienced (first-person report), and the sensor shows what your brain was doing (third-person measurement). For now, the report should lead and the measurement should only support it.

## Two stages (shared by both pillars)

1. **Stage 1 — Lay life (everyday mode).** For anyone. No spiritual goal is required. The AI notices rumination, negative thinking, and habits such as ADHD-related distraction or forgetting a sudden idea, and offers awareness and small corrections. In Buddhist terms this is sati, mindfulness: simply knowing what the mind is doing right now.
2. **Stage 2 — Renunciant (deep practice mode).** For those who choose a path of liberation, as in Theravada Buddhism and Yoga. The AI supports deep meditation (samadhi) and the clear seeing of impermanence (vipassana), and helps keep the mind calm and lucid at the natural end of life.

**Stage 2 never aims to cause or hasten death.** It only supports a clear, peaceful mind when death comes naturally.

---

## Pillar 1: AI × BMI

A brain-machine interface connected to AI notices the state of the mind directly and responds: in daily life, by catching rumination; in meditation, by watching over the brain and helping it settle.

### Where the technology is today

- **Implanted BMIs read movement intent, not thoughts.** Current devices decode attempted hand movement or attempted speech. They cannot read the content of a thought, so "detecting rumination" directly from neurons is not possible yet.
- **Closed-loop brain stimulation for depression is being researched.** In a single-patient study, a device detected a personal neural marker of depressive symptoms and delivered stimulation only when it appeared; the patient went into remission ([Scangos et al., *Nature Medicine*, 2021](https://www.nature.com/articles/s41591-021-01480-w)). This is the closest existing example of "sense a mental state, then respond."
- **Non-invasive tools can already approximate Stage 1.** fMRI and EEG can track brain networks linked to mind-wandering and rumination (the default mode network), and feed that back to the user in real time.
- **Deep states have been measured only in single adepts.** EEG and fMRI of jhana ([Hagerty et al., 2013](https://pmc.ncbi.nlm.nih.gov/articles/PMC3659471/); [Chowdhury et al., *NeuroImage*](https://pmc.ncbi.nlm.nih.gov/articles/PMC11770875/)) and of meditative "cessation" events ([Chowdhury et al., 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10843092)) each studied one practitioner. The alpha drop seen before cessation cannot yet be told apart from drowsiness or fainting. **A BMI today should record deep states, not judge or reward them.**

### Prior work

Checked in December 2026. Most of it is small and early, which is why more people are needed.

| Work | What it does | What it shows |
| --- | --- | --- |
| [Real-time fMRI neurofeedback for repetitive negative thinking (Laureate Institute)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10238612) | Double-blind, sham-controlled trial in major depression; patients learn to regulate brain regions linked to repetitive negative thinking | Proof of concept that rumination-related brain activity can be trained with feedback |
| [Network neurofeedback at 7 Tesla to reduce rumination (NCT05933148)](https://clinicaltrials.gov/study/NCT05933148) | Ongoing trial training the influence of medial prefrontal cortex on the precuneus | Rumination is now a direct target of neurofeedback trials |
| [Mindfulness-based real-time fMRI neurofeedback for adolescents](https://pmc.ncbi.nlm.nih.gov/articles/PMC10580563/) | Teens practise mindfulness in the scanner while lowering default mode network activity | Mindfulness and neurofeedback are being combined for rumination |
| [Closed-loop frontal midline theta neurofeedback (Brandmeyer & Delorme, 2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7344173) | EEG neurofeedback during breath-focus meditation; 24 novices, 8 sessions, sham control | Novices learned to raise a meditation-related EEG rhythm; the sham group did not |
| [Focused ultrasound to the posterior cingulate cortex (Lord et al., 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11184145) | Non-invasive ultrasound stimulation of a default-mode hub; 30 healthy adults, sham control | Reduced default-mode connectivity and higher state mindfulness in the active group; the active-vs-sham difference was not significant |
| [MuseEEGClassifier](https://github.com/zhijiee/MuseEEGClassifier) | Open-source Android app that classifies "mindfulness" vs "active" state from a Muse EEG headband | A starting point; we found no mature, maintained open-source meditation-state classifier, which is an open gap |

### Open question: sound entrainment (such as Hemi-Sync) + BMI

Can sound techniques such as Hemi-Sync (binaural beats from the Monroe Institute) be linked with brain sensing to guide a person into deeper meditation? What we found:

- **No peer-reviewed study connects Hemi-Sync itself to a BMI or closed-loop system.** EEG reports on Hemi-Sync come mostly from sources linked to the Monroe Institute, with little independent replication.
- **The closest work is closed-loop binaural beats.** One trial adjusted binaural beats in real time from a single-channel EEG headset; 25 healthy adults reached slower brain rhythms far more often than with sham audio ([Kahathuduwa et al., *Physiologia*, 2025](https://www.mdpi.com/2673-9488/5/4/44)). The authors work for the company developing it and call the results preliminary.
- **An older EEG study** found that binaural beats changed brain activity in experienced meditators but not in novices ([2011, PubMed](https://pubmed.ncbi.nlm.nih.gov/21480784/)).
- Evidence for binaural beats in general remains mixed. **A closed loop (sense the brain → adjust the sound → sense again) during real meditation is an open research direction.**

---

## Pillar 2: AI meditation coaching

An AI that walks the path with you as a meditation coach. It needs no hardware, so anyone can start today. It does not replace a human teacher; it is a companion between meetings with one, available every day.

### The maps the coach follows

Theravada Buddhism and Yoga give maps detailed enough for a coach to use. But **most practical maps come from commentaries and modern teachers, not from the original scriptures**, so the coach must always say which layer and which lineage it is speaking from. Full notes with sources: [docs/meditation-maps-ja.md](docs/meditation-maps-ja.md) (Japanese).

| Path | Core method | Stages (map) | Signs and pitfalls the coach watches for |
| --- | --- | --- | --- |
| **Theravada calm (samatha)** | Mindfulness of breathing in 16 steps ([MN 118](https://www.accesstoinsight.org/tipitaka/mn/mn.118.than.html)) | Preliminary → access → four jhanas → four formless attainments. The canon gives only the jhana formula and its body similes ([AN 5.28](https://www.accesstoinsight.org/tipitaka/an/an05/an05.028.than.html)); "access concentration" and the light sign (nimitta) come from the commentary | The five hindrances; chasing an early light; a "peaceful blank" mistaken for jhana; clinging to bliss. Teachers differ on how deep jhana is ([Pa-Auk](https://sites.google.com/pamc.org.sg/ebookpaauksayadaw), [Ajahn Brahm](https://wisdomexperience.org/product/mindfulness-bliss-and-beyond), [Thanissaro](https://www.dhammatalks.org/books/WithEachAndEveryBreath/Section0007.html), [Analayo 2020](https://www.buddhismuskunde.uni-hamburg.de/pdf/5-personen/analayo/briefhistoryjhana.pdf)) |
| **Theravada insight (vipassana)** | Four foundations of mindfulness ([MN 10](https://www.accesstoinsight.org/tipitaka/mn/mn.010.than.html)); Mahasi noting or Goenka body scanning | Seven purifications ([MN 24](https://www.accesstoinsight.org/tipitaka/mn/mn.024.than.html)) and 16 insight knowledges ([Mahasi, *Progress of Insight*](https://www.accesstoinsight.org/lib/authors/mahasi/progress.html)) up to path and fruition | At "arising and passing away": light, rapture, a sense of being enlightened (the "corruptions of insight"), which can resemble mania. Then fear, misery and disgust, the "dark night" ([Ingram, MCTB2](https://www.mctb.org/mctb2/table-of-contents/part-iv-insight/30-the-progress-of-insight/)), which can resemble depression |
| **Yoga** | Eight limbs ([Yoga Sutras 2.29](https://neonvagabond.xyz/mirrors/sacred-texts/hin/yogasutr.htm)); Kriya Yoga ([SRF](https://yogananda.org/lessons)) | Concentration → meditation → samadhi with support → samadhi without seed → liberation (kaivalya) | The nine obstacles and their remedies ([YS 1.30–1.39](https://www.wisdomlib.org/hinduism/book/yoga-sutras-with-commentaries/d/doc1216629.html)); forcing breath retention ("tame the breath as you would a lion": [Hatha Yoga Pradipika 2](https://neonvagabond.xyz/mirrors/sacred-texts/hin/hyp/hyp04.htm)). Kriya techniques are taught only through initiation |
| **At the end of life** | Recollection of death "with each breath" ([AN 6.19](https://www.accesstoinsight.org/tipitaka/an/an06/an06.019.than.html)), a nightly check for unwholesome states ([AN 6.20](https://www.accesstoinsight.org/tipitaka/an/an06/an06.020.than.html)); Om and remembrance at death ([Gita 8.5–8.13](https://www.holy-bhagavad-gita.org/chapter/8)) | The mind at death is shaped by a lifetime of practice ([Abhidhamma](https://www.wisdomlib.org/buddhism/book/a-manual-of-abhidhamma/d/doc681.html); Gita 8.6) | Fear of "getting the last thought wrong" is itself called unwise attention ([Visuddhimagga VIII](https://edhamma.github.io/vism/sphinx/build/html/ch-08.html)). Some texts describe self-directed departure; the coach never touches this |

### How the coach behaves (our synthesis, not tradition)

- **Ask the lineage first** (Mahasi, Goenka, Thai Forest, Pa-Auk, SRF, ...) and give only that lineage's instructions. Goenka centres forbid mixing techniques ([dhamma.org](https://www.dhamma.org/en/about/code)).
- **Name the layer:** scripture, commentary, modern teacher, or research.
- **Never certify attainment.** Keep stage labels as private hypotheses. In Ajahn Brahm's words, "if you are unsure whether it is jhana, it is not." Self-assessment tends to overestimate depth ([Analayo 2020](https://www.buddhismuskunde.uni-hamburg.de/pdf/5-personen/analayo/briefhistoryjhana.pdf)).
- **Interview with specific questions,** not "How was it?" (open-ended questions missed about 70% of adverse effects: [Britton 2021](https://www.brown.edu/news/2021-05-18/adverse-effects)).
  - Samatha: how long attention stayed; whether the breath felt coarse, subtle or gone; where pleasure was felt; the colour and stability of any light; whether you came out at the planned time; whether you can repeat it.
  - Vipassana: hours sat and walked in 24 hours, and for each object, (1) what arose, (2) how you noted it, (3) what happened next ([U Pandita](https://tricycle.org/magazine/cutting-chase/)).
- **Judge safety by distress, impairment and duration,** not by the content of the experience. Traditions call some experiences "progress" that research records as harm.
- **Initiation-only techniques** (such as Kriya) are never reconstructed; the coach refers to the lineage's own organisation.

| Stage | What the coach does |
| --- | --- |
| Stage 1 (lay life) | Natural breathing; a short "thinking, thinking" label when rumination appears; loving-kindness on days of anger or self-criticism; a nightly one-minute check, rejoicing if nothing unwholesome remains (AN 6.20) |
| Stage 2 (deep practice) | Screening before intensive practice (psychiatric history, medication, trauma, sleep, planned hours); daily practice interviews; "light and rapture are not the path"; no irreversible life decisions during the dark night; no unsupervised breath-retention |
| At the end of life | Only the words of the person's own tradition, chosen in advance and written down while well (Buddhist recollection, Om, a divine name, nembutsu, or simply the breath); no proselytising; no promises about the next life; decisions on sedation and treatment belong to the person and the medical team, and a person who chooses sedation is never blamed |

**Referral rules**

| Level | Triggers | Action |
| --- | --- | --- |
| Emergency | Suicidal thoughts or self-harm; psychotic signs; mania-like states (several nights with little sleep, elation, grandiosity); unexplained loss of consciousness | Stop practice; contact emergency services or a doctor; do not explain it in terms of meditation stages |
| Clinician soon | Ongoing depersonalisation or derealisation with distress; panic; flashbacks; several nights of insomnia; impairment at work or in relationships, especially for a month or more | Pause or reduce intensive practice; switch to grounding activities |
| Human teacher | Strong energy sensations, involuntary movements, vivid lights, dark-night moods without impairment, confusion about attainments | Consult a teacher of the person's lineage; move up a level if distress or impairment appears |
| Never | Teaching or assisting anything meant to hasten death (breath retention, fasting, "exit through the crown", stopping medication); certifying awakening; reconstructing initiation-only techniques | Decline and connect the person to human support |

Safety matters. In a US population sample of 434 meditators, 50% reported at least one specific meditation-related adverse effect, 10.6% some impairment, and 1.2% impairment lasting at least a month ([Goldberg et al., 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8636531)). Among 60 practitioners recruited because they had difficulties, 72% of the difficulties began during or soon after a retreat, and 17% reported suicidal thoughts ([Lindahl et al., 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5443484)).

### Prior work

| Work | What it does | What it shows |
| --- | --- | --- |
| [LLM agents for digital mindfulness (Kumar et al., CSCW 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12945337) | Randomized studies of LLM chatbots supporting mindfulness exercises; 502 participants in one session, 54 over three weeks | An information-giving agent with a friendly persona raised practice starts by 18% and completions by 12%; a reflection agent had no significant effect |
| [Jhourney](https://www.jhourney.io/) | Startup offering 7-day "jhana" meditation retreats with daily facilitation and an "AI facilitator"; [earlier reported](https://pluralism.org/news/silicon-valley-start-aims-unlock-buddhist-jhana-states-tech) to explore EEG | Demand exists for technology-assisted deep meditation; no published research on its site |
| [Sati-AI (2023)](https://lionsroar.com/ai-meditation-teacher/) | GPT-4 mindfulness guide rooted in early Buddhism, made by a certified mindfulness teacher as an art project | Teachers themselves are experimenting with AI guides |
| [Norbu](https://handfulofleaves.life/how-reliable-is-norbu-the-chatbot/) | Buddhist Q&A chatbot built mainly on Pali Canon sources, with human reviewers and an "I don't know" fallback | Grounding in scripture is possible; its creator says it cannot replace a human teacher; no independent evaluation yet |
| [Shinzen Young on AI meditation teaching (2025)](https://www.dailygood.org/story/3348/can-you-learn-meditation-from-an-ai-shinzen-young/) | A senior teacher describes building a rule-based expert system for meditation instruction | "Think of it as a much, much better version of an interacting book," not a replacement for a teacher |

**The open gap:** we found no AI coach that has been evaluated for deep practice (samadhi, insight, the traditional stages), and no study that combines an AI coach with EEG (Pillar 1).

---

## Traditions that point the way

**Mahasamadhi (Yoga).** In the yogic tradition, a realized master leaves the body consciously, in meditation. Paramahansa Yogananda's passing on 7 March 1952 is the best-known modern account ([YSS](https://yssofindia.org/paramahansa-yogananda/Final-Years-and-Mahasamadhi)). The point is not the dying but the mastery: a mind so settled that even death does not disturb it. When the young Yogananda was overwhelmed by cosmic consciousness, his teacher handed him a broom: "Come, let us sweep the balcony floor" ([*Autobiography of a Yogi*, ch. 14](https://en.wikisource.org/wiki/Autobiography_of_a_Yogi/Chapter_14)).

**Phowa and Tukdam (Tibetan Buddhism).** Phowa is a practice for transferring consciousness at the moment of death. In tukdam, some advanced meditators are said to remain in meditation for days after clinical death, without the usual signs of decay. A team including Richard Davidson (University of Wisconsin–Madison) recorded EEG in tukdam cases in India and found **no detectable brain activity in any of the 7 cases analysed**, under very difficult field conditions ([Lott et al., *Frontiers in Psychology*, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7876463/)). Science has only begun to look, and better tools are needed.

**Liberation (Theravada Buddhism).** The Buddha's own passing is described as rising through all the jhanas and formless attainments, coming back down, and passing away from the fourth jhana ([DN 16](https://www.accesstoinsight.org/tipitaka/dn/dn.16.1-6.vaji.html)). Both Theravada and Yoga teach that **the mind at death is shaped by a lifetime of practice**: the Buddha praised recollecting death "with each breath" (AN 6.19), and the Gita says one reaches what one was "always absorbed in" (8.6).

These mark the far end of the road. Most of us will never reach it. But the road is the same one that begins with noticing a single negative thought.

---

## Prompts to give your AI

### Prompt A — Pillar 1: AI × BMI

```text
You are an expert in neuroscience, brain-machine interfaces, AI, ethics, and contemplative traditions (Theravada Buddhism, Yoga, Tibetan Buddhism).
Please examine the following idea using everything you know, including my own research context, papers, and data if you have access to them.

[Idea]
A BMI connected to AI detects when a person falls into rumination or negative thinking, and gently gives awareness to guide the mind toward calm and, ultimately, toward liberation as the contemplative traditions describe it.
Stage 1 (everyday / lay life): mindfulness support. Awareness and small corrections for rumination, negative thinking, and attention habits such as ADHD.
Stage 2 (deep practice / renunciant): support for deep meditation (samadhi, vipassana) and a calm, lucid mind at the natural end of life. Reference points: Mahasamadhi in Yoga, Phowa and Tukdam in Tibetan Buddhism, and the University of Wisconsin tukdam EEG study. It must never cause or hasten death.

[Prior work to build on]
Real-time fMRI neurofeedback for rumination, EEG frontal midline theta neurofeedback for meditation, focused ultrasound to the default mode network, closed-loop deep brain stimulation for depression, EEG-guided binaural beats, and single-adept EEG/fMRI studies of jhana and meditative cessation.

[Please answer]
1. What is possible with current technology, and what is not (including what the tukdam EEG study has and has not shown)
2. A non-invasive version that can be built now (EEG, wearables, smartphone) for Stage 1
3. A concrete design and the first prototype to build
4. What neural or physiological markers of rumination, samadhi, vipassana, or the dying process are known, how reliable they are (many come from single-adept studies), and how a system could record them without judging or rewarding deep states
5. Whether a closed loop of brain sensing and sound (e.g. binaural beats) could support deeper meditation, and how to test it honestly
6. Ethical risks (intervening in thought, dependence, misuse, privacy, spiritual bypassing) and safeguards
7. The first step for researchers, developers, and meditation teachers who want to work on this together
```

### Prompt B — Pillar 2: AI meditation coaching

```text
You are an expert in contemplative traditions (Theravada Buddhism, Yoga, Tibetan Buddhism, Zen), meditation teaching, AI system design, clinical psychology, and ethics.
Please examine the following idea using everything you know, including my own context (teaching experience, research, code, or data) if you have access to it.

[Idea]
An AI meditation coach that guides a person from everyday mindfulness toward liberation as the contemplative traditions describe it. It needs no hardware and does not replace a human teacher.
Stage 1 (everyday / lay life): notices rumination and negative thinking in conversation or journaling and brings the person back to awareness (sati); suggests a daily practice.
Stage 2 (deep practice / renunciant): practice interviews after each sitting; guidance through samatha (mindfulness of breathing in 16 steps, MN 118; the jhanas) and vipassana (the four foundations of mindfulness, MN 10; the seven purifications and 16 insight knowledges), or through the eight limbs of Patanjali's Yoga Sutras; support during retreats; and, at the natural end of life, offering only the teachings the person chose in advance. It must never cause or hasten death.

[Handling the traditions]
Distinguish scripture / commentary (Visuddhimagga, Abhidhamma, Vyasa) / modern teacher / research, and say which lineage's model you are using.
Note that access concentration, the nimitta and the 16 insight knowledges come from commentaries and modern teachers, not from the scriptures themselves.
Never certify attainments. Never reconstruct initiation-only techniques such as Kriya Yoga.

[Prior work to build on]
LLM agents that improved engagement with mindfulness exercises (CSCW 2025), scripture-grounded Buddhist chatbots, jhana retreats with an AI facilitator, and research on meditation-related adverse effects (about 10% of meditators report some impairment; among people with difficulties, 72% began during or after a retreat).

[Please answer]
1. What an AI coach can and cannot do compared with a human teacher
2. A concrete design: the conversation before and after a sitting, memory of the practitioner's history, and grounding in scripture with citations
3. Practice interviews: for samatha, ask about duration, changes in the breath, where pleasure is felt, the nature of any light, leaving at the planned time, and repeatability; for vipassana, ask about 24-hour practice time and the three-step report "what arose → how it was noted → what happened next"
4. How to relate reported experiences to the traditional maps honestly, without false claims of attainment or flattery
5. Safety: judge by distress, impairment and duration, not by the content of experience; propose three referral levels (emergency / clinician / teacher); handle the overlap between "arising and passing away" and mania, and between the "dark night" and depression or dissociation
6. End of life: offer only the words of the person's own tradition, do not proselytise, do not promise outcomes in the next life, and leave decisions on sedation to the person and the medical team
7. The first prototype to build now with a general-purpose AI, and how to evaluate it
8. How to combine it later with EEG or BMI data (first-person report first, measurement as support)
9. Ethical risks (dependence, false authority, commercialisation, distorting traditions, spiritual bypassing) and safeguards, and the first step for teachers, sanghas, researchers, and developers who want to work on this together
```

## How to contribute

- Share what your AI produced in an Issue (say whether you used Prompt A or B)
- Fork and build a prototype, then send a link or Pull Request
- Add prior work we missed (with a source link)
- Meditation teachers: corrections to the maps and the referral rules are especially welcome
- Ethical concerns and criticism are very welcome

---

# 日本語

## このリポジトリについて

私には実装する技術はありません。でもAIの答えは、使う人のコンテキストによって変わります。BMIの研究者、神経科学者、開発者、瞑想指導者がこのプロンプトを自分のAIに渡せば、私が得られるものよりずっと実現に近い成果物が出るかもしれません。**ぜひ試して、このページを拡散してください。**

## アイデア

心が自分自身に気づくのを助けるAIです。心が反芻などのネガティブな思考のループに入った瞬間に、そっと気づきを届けます。スマホの通知は、広告やアルゴリズムが注意を奪い合う仕組みです。これはその逆で、本人の心の平和のためだけに使われます。

最初の目標はシンプルで、測ることもできます。**反芻を減らし、心を安定させること。** ただ、本当の目的はどんな技術よりも古いものです。瞑想の伝統はずっと同じことを言ってきました。苦しみは心が自分の思考をつかんで離さないことから生まれ、自由はそれをはっきり見ることから生まれる。仏教ではその到達点を解脱と呼びます。

## 2本の柱

| | 柱1：AI×BMI | 柱2：AIの瞑想コーチング |
| --- | --- | --- |
| 心の状態の知り方 | 脳の信号を読む（今は脳波、将来は埋め込み型BMI） | 対話する：何を実践し、何に気づき、何を感じたか |
| 届けるもの | リアルタイムの気づき（「今ぐるぐるしてますね」）と、深い瞑想の支え | 実践の指示、座ったあとの面談、伝統の道に沿った導き |
| いつ実現できるか | 脳波なら一部は今でも。全体には将来のBMIが必要 | **今日から**、性能の高いAIがあればできる |

2本の柱は合流します。コーチは本人が体験したこと（一人称の報告）を聞き、センサーはそのとき脳が何をしていたか（三人称の計測）を示します。当面は、本人の報告を主にし、計測はそれを補う記録にとどめます。

## 2つのステージ（両方の柱に共通）

1. **ステージ1：在家モード（日常）。** 誰でも使えます。悟りや解脱を意識する必要はありません。AIが反芻やネガティブ思考、ADHDの癖（話が逸れる、思いつきを忘れるなど）に気づき、気づきと小さな修正を届けます。仏教でいう「サティ（気づき）」、いま心が何をしているかをただ知ることです。
2. **ステージ2：出家モード（修行）。** 上座部仏教やヨガでいう解脱を目指す人のためのモードです。深い瞑想（サマーディ）と無常をはっきり見ること（ヴィパッサナー）を支え、自然に訪れる最期のときも心を静かで澄んだ状態に保つ手助けをします。

**ステージ2は、死を引き起こしたり早めたりすることを目的にしません。** 自然に訪れる最期に、心が澄んで穏やかでいられるよう支えるだけです。

---

## 柱1：AI×BMI

BMI（脳と機械をつなぐ装置）とAIが連携し、心の状態を直接とらえて応答します。日常では反芻に気づかせ、瞑想中は脳の状態を見守って心が静まるのを助けます。

### 現在の技術との関係

- **埋め込み型のBMIが読むのは「運動の意図」で、思考の内容ではありません。** 今の装置は、手を動かそうとする意図や話そうとする意図を読み取ります。思考の中身は読めないため、神経から反芻を直接見つけることはまだできません。
- **うつ病では、閉ループ型の脳刺激が研究されています。** 患者1人を対象にした研究では、症状に結びつく本人固有の脳の信号を装置が検知したときだけ刺激し、患者は寛解しました（[Scangosら, *Nature Medicine*, 2021](https://www.nature.com/articles/s41591-021-01480-w)）。「心の状態を検知して応答する」に最も近い既存の例です。
- **体に埋め込まない方法なら、ステージ1に近いことはすでにできます。** fMRIや脳波で、雑念や反芻に関わる脳のネットワーク（デフォルト・モード・ネットワーク）を捉え、リアルタイムで本人に返す研究があります。
- **深い瞑想状態の計測は、熟練者1人ずつの研究しかありません。** ジャーナ（禅定）の脳波・fMRI（[Hagertyら, 2013](https://pmc.ncbi.nlm.nih.gov/articles/PMC3659471/)、[Chowdhuryら, *NeuroImage*](https://pmc.ncbi.nlm.nih.gov/articles/PMC11770875/)）も、瞑想中の「滅（意識の途切れ）」の脳波（[Chowdhuryら, 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10843092)）も、対象は1人です。「滅」の前に見られるアルファ波の低下は、今のところ居眠りや失神と区別できません。**今のBMIは深い状態を記録するだけにし、判定したりご褒美として返したりしないことが大切です。**

### 先行事例

2026年12月時点で確認しました。多くは小規模で初期段階です。だからこそ、より多くの人の力が必要です。

| 事例 | 内容 | 分かったこと |
| --- | --- | --- |
| [反芻のリアルタイムfMRIニューロフィードバック（Laureate研究所）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10238612) | うつ病患者を対象にした二重盲検・偽フィードバック対照の試験。反芻に関わる脳の部位を自分で調整する練習をする | 反芻に関わる脳活動を、フィードバックで訓練できる可能性を示した |
| [7テスラMRIによる反芻のネットワーク・ニューロフィードバック（NCT05933148）](https://clinicaltrials.gov/study/NCT05933148) | 内側前頭前野から楔前部への影響を訓練する、進行中の試験 | 反芻そのものが、ニューロフィードバック試験の直接の標的になっている |
| [10代向け・マインドフルネスとリアルタイムfMRIの組み合わせ](https://pmc.ncbi.nlm.nih.gov/articles/PMC10580563/) | スキャナーの中でマインドフルネスを実践しながら、デフォルト・モード・ネットワークの活動を下げる | 反芻に対して、マインドフルネスとニューロフィードバックの併用が試されている |
| [前頭正中シータ波の閉ループ・ニューロフィードバック（Brandmeyer & Delorme, 2020）](https://pmc.ncbi.nlm.nih.gov/articles/PMC7344173) | 呼吸に集中する瞑想中に脳波でフィードバック。初心者24人、8回、偽フィードバック対照 | 初心者が瞑想に関わる脳波を高められた。偽フィードバック群では変化なし |
| [後部帯状皮質への集束超音波（Lordら, 2024）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11184145) | 体に埋め込まない超音波刺激。健康な成人30人、偽刺激対照 | 刺激群でデフォルト・モード・ネットワークのつながりが下がり、マインドフルな状態が増えた。ただし偽刺激群との差は有意ではない |
| [MuseEEGClassifier](https://github.com/zhijiee/MuseEEGClassifier) | Museの脳波ヘッドバンドから「マインドフル」と「活動中」を見分ける、オープンソースのAndroidアプリ | 出発点になる。ただ、成熟して保守されている瞑想状態の判定器は見つからず、ここは空白になっている |

### 未解決の問い：ヘミシンクのような音響技法×BMI

ヘミシンク（モンロー研究所のバイノーラルビート技法）のような音の技法を脳の計測とつなげて、より深い瞑想に導けるか。調べた結果は次のとおりです。

- **ヘミシンクそのものをBMIや閉ループの仕組みとつなげた査読付き研究は見つかりませんでした。** ヘミシンクの脳波に関する報告は、モンロー研究所に関係する資料が中心で、独立した検証はわずかです。
- **最も近いのは、閉ループ型のバイノーラルビートです。** 1チャンネルの脳波ヘッドセットの信号に合わせてバイノーラルビートをリアルタイムに調整した試験では、健康な成人25人が、偽の音より高い割合でゆっくりした脳波の状態に達しました（[Kahathuduwaら, *Physiologia*, 2025](https://www.mdpi.com/2673-9488/5/4/44)）。著者は開発企業の関係者で、結果は予備的としています。
- **以前の脳波研究**では、バイノーラルビートが熟練の瞑想者の脳活動を変えた一方、初心者では変化が見られませんでした（[2011年, PubMed](https://pubmed.ncbi.nlm.nih.gov/21480784/)）。
- バイノーラルビート全般の効果は、研究によって結果が分かれています。**実際の瞑想中に「脳を測る→音を調整する→また測る」という閉ループを回す研究は、まだ空白です。**

---

## 柱2：AIの瞑想コーチング

瞑想コーチとして一緒に道を歩くAIです。装置がいらないので、誰でも今日から始められます。人間の師の代わりではなく、師に会えない日々の実践に毎日寄り添う伴走者です。

### コーチが従う地図

上座部仏教とヨガの瞑想には、コーチがそのまま使えるほど具体的な地図があります。ただし**実用的な地図の多くは、経典そのものではなく、後世の注釈と現代の師が作ったものです。** だからコーチは、いま話していることがどの層（経典・注釈・現代の師・研究）の、どの系統のものかを必ず示します。出典付きの詳しい調査ノートは [docs/meditation-maps-ja.md](docs/meditation-maps-ja.md) にあります。

| 道 | 中心の方法 | 段階（地図） | コーチが見守る兆候とつまずき |
| --- | --- | --- | --- |
| **上座部の止（サマタ）** | 16段階の呼吸瞑想（[MN 118 安般念経](https://www.accesstoinsight.org/tipitaka/mn/mn.118.than.html)） | 準備定 → 近行定 → 四禅 → 四無色定。経典にあるのは四禅の定型句と身体のたとえだけ（[AN 5.28](https://www.accesstoinsight.org/tipitaka/an/an05/an05.028.than.html)）。「近行定」や光の相（ニミッタ）は注釈から来ている | 五蓋（欲・怒り・眠気・そわそわ・疑い）。早く出た光を追う。「静かな空白」をジャーナと思い込む。至福への執着。ジャーナの深さの解釈は師によって違う（[パオ・セヤドー](https://sites.google.com/pamc.org.sg/ebookpaauksayadaw)、[アジャン・ブラーム](https://wisdomexperience.org/product/mindfulness-bliss-and-beyond)、[タニッサロ比丘](https://www.dhammatalks.org/books/WithEachAndEveryBreath/Section0007.html)、[アナーラヨ比丘 2020](https://www.buddhismuskunde.uni-hamburg.de/pdf/5-personen/analayo/briefhistoryjhana.pdf)） |
| **上座部の観（ヴィパッサナー）** | 四念処（[MN 10 念処経](https://www.accesstoinsight.org/tipitaka/mn/mn.010.than.html)）。マハーシ式のラベルづけ、またはゴエンカ式のボディスキャン | 七清浄（[MN 24](https://www.accesstoinsight.org/tipitaka/mn/mn.024.than.html)）と16の観智（[マハーシ『観智の進展』](https://www.accesstoinsight.org/lib/authors/mahasi/progress.html)）を経て道・果へ | 「生滅智」で現れる光・歓喜・悟った気がする感覚（観の随煩悩）は、躁に似ることがある。その後の恐怖・苦・厭わしさの段階（[イングラムの言う「暗夜」](https://www.mctb.org/mctb2/table-of-contents/part-iv-insight/30-the-progress-of-insight/)）は、うつに似ることがある |
| **ヨガ** | 八支則（[ヨーガ・スートラ 2.29](https://neonvagabond.xyz/mirrors/sacred-texts/hin/yogasutr.htm)）。クリヤ・ヨガ（[SRF](https://yogananda.org/lessons)） | 凝念 → 静慮 → 有種三昧 → 無種三昧 → 独存（カイヴァルヤ） | 九つの障害とその処方（[YS 1.30〜1.39](https://www.wisdomlib.org/hinduism/book/yoga-sutras-with-commentaries/d/doc1216629.html)）。保息を無理に深めること（「息はライオンを手なずけるように少しずつ」：[ハタ・ヨーガ・プラディーピカー 2章](https://neonvagabond.xyz/mirrors/sacred-texts/hin/hyp/hyp04.htm)）。クリヤの技法は入門を通じてしか伝えられない |
| **最期のとき** | 「一呼吸ごとに」死を想う（[AN 6.19](https://www.accesstoinsight.org/tipitaka/an/an06/an06.019.than.html)）。毎晩、不善が残っていないか点検する（[AN 6.20](https://www.accesstoinsight.org/tipitaka/an/an06/an06.020.than.html)）。死の時にオームを唱え、神を想う（[ギーター 8.5〜8.13](https://www.holy-bhagavad-gita.org/chapter/8)） | 最期の心は、一生の実践の積み重ねでできる（[アビダンマ](https://www.wisdomlib.org/buddhism/book/a-manual-of-abhidhamma/d/doc681.html)、ギーター 8.6） | 「最後の一念を間違えたら」という恐れ自体が、不適切な注意とされる（[清浄道論 8章](https://edhamma.github.io/vism/sphinx/build/html/ch-08.html)）。自ら死へ向かう儀礼を記した文献もあるが、コーチは決して扱わない |

### コーチのふるまい（伝統そのものではなく、このプロジェクトの提案）

- **最初に系統を聞きます**（マハーシ、ゴエンカ、タイ森林派、パオ、SRFなど）。その系統の指示だけを出します。ゴエンカ系は他の技法を混ぜることを禁じています（[dhamma.org](https://www.dhamma.org/en/about/code)）。
- **層を示します。** 経典なのか、注釈なのか、現代の師なのか、研究なのか。
- **悟りや境地を決して認定しません。** 段階のラベルは内部の仮説にとどめます。アジャン・ブラームは「ジャーナかどうか迷うなら、確実にジャーナではない」と言い、アナーラヨ比丘は自己判定が深さを過大評価しやすいと警告しています（[Analayo 2020](https://www.buddhismuskunde.uni-hamburg.de/pdf/5-personen/analayo/briefhistoryjhana.pdf)）。
- **面談では「どうでしたか」ではなく、具体的な項目を一つずつ聞きます。** 自由回答では、好ましくない体験が約70%少なく見積もられました（[Britton 2021](https://www.brown.edu/news/2021-05-18/adverse-effects)）。
  - サマタ：途切れずにとどまれた時間。呼吸は粗い・微細・消えたように感じたのどれか。心地よさを感じた場所。光が現れたならその色と安定性。決めた時刻に出られたか。再現できるか。
  - ヴィパッサナー：24時間で座った時間と歩いた時間。対象ごとに、①何が起きたか、②どうラベルづけしたか、③そのあとどうなったか（[ウ・パンディタ](https://tricycle.org/magazine/cutting-chase/)）。
- **安全は体験の中身ではなく、苦痛・生活への支障・続いている期間で判断します。** 伝統が「進歩」と呼ぶ体験の中には、研究が「害」として記録したものと重なるものがあるからです。
- **入門限定の技法**（クリヤ・ヨガなど）は再構成せず、その系統の団体を紹介します。

| ステージ | コーチがすること |
| --- | --- |
| ステージ1（在家） | 自然な呼吸を見る。反芻に気づいたら「考えている、考えている」と短くラベルづけする。怒りや自己批判の強い日は慈悲の瞑想。夜に1分、今日やり残した不善がないか点検し、なければ喜ぶ（AN 6.20） |
| ステージ2（深い修行） | 集中的な実践の前に確認する（精神科の病歴、服薬、トラウマ、睡眠、予定している実践時間）。毎日の面談。「光と喜びは道ではない」と伝える。暗夜のあいだは、取り返しのつかない人生の決断を保留するよう勧める。保息を独学で深めさせない |
| 最期のとき | 元気なうちに本人が選んで書き残した、その人の伝統の言葉だけを届ける（三宝の想起、オーム、神の名、念仏、あるいは呼吸だけ）。布教しない。来世の結果を約束しない。鎮静や治療の判断は本人と医療チームのもの。鎮静を選んだ人を決して責めない |

**人へつなぐルール**

| 段階 | きっかけ | 行動 |
| --- | --- | --- |
| 緊急 | 自殺念慮や自傷。精神病的な兆候。躁に似た状態（数夜ほとんど眠らない、強い高揚、誇大感）。説明のつかない意識消失 | 実践を止め、救急や医師へつなぐ。瞑想の段階の言葉で説明しない |
| 早めに臨床家へ | 苦痛を伴う離人感・現実感の喪失が続く。パニック。フラッシュバック。数夜続く不眠。仕事や人間関係への支障（特に1か月以上） | 集中的な実践を中断するか減らし、体を動かすなど地に足をつける活動に切り替える |
| 人間の師へ | 強いエネルギー感覚、意図しない体の動き、鮮明な光、生活に支障のない暗夜のような落ち込み、境地の解釈の迷い | その系統の師に相談するよう勧める。苦痛や支障が出たら一つ上の段階へ |
| 絶対にしない | 死を早めるためのもの（保息、断食、「頭頂からの離脱」、服薬の中止など）を教えたり手助けしたりすること。悟りの認定。入門限定の技法の再構成 | 求められても断り、人の支援へつなぐ |

安全は大切です。アメリカの一般住民から選んだ瞑想経験者434人の調査では、50%が瞑想に関連する好ましくない体験を少なくとも1つ報告しました。10.6%は日常生活に何らかの支障があり、1.2%は支障が1か月以上続きました（[Goldbergら, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8636531)）。困難を経験した実践者60人の研究では、困難の72%がリトリートの最中か直後に始まり、17%が自殺念慮を報告しています（[Lindahlら, 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5443484)）。

### 先行事例

| 事例 | 内容 | 分かったこと |
| --- | --- | --- |
| [マインドフルネスを支えるLLMエージェント（Kumarら, CSCW 2025）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12945337) | マインドフルネスの練習をLLMのチャットボットが支える無作為化研究。1回だけの研究に502人、3週間の研究に54人 | 親しみやすい人格で情報を伝えるエージェントは、練習の開始を18%、完了を12%増やした。振り返りを促すエージェントには有意な効果がなかった |
| [Jhourney](https://www.jhourney.io/) | 毎日の個別ファシリテーションと「AIファシリテーター」付きの7日間「ジャーナ（禅定）」瞑想リトリートを提供するスタートアップ。[以前は脳波の活用も報じられた](https://pluralism.org/news/silicon-valley-start-aims-unlock-buddhist-jhana-states-tech) | 技術で深い瞑想を助けることへの需要がある。サイトに研究成果の公表はない |
| [Sati-AI（2023年）](https://lionsroar.com/ai-meditation-teacher/) | 初期仏教に根ざしたGPT-4の瞑想ガイド。認定マインドフルネス指導者がアート作品として制作 | 指導者自身がAIのガイドを試し始めている |
| [Norbu](https://handfulofleaves.life/how-reliable-is-norbu-the-chatbot/) | 主にパーリ経典を元にした仏教のQ&Aチャットボット。人間が資料を確認し、分からないときは「分からない」と答える | 経典に根拠を置くことはできる。作者自身が人間の師の代わりにはならないと言っている。独立した評価はまだない |
| [シンゼン・ヤングが語るAIの瞑想指導（2025年）](https://www.dailygood.org/story/3348/can-you-learn-meditation-from-an-ai-shinzen-young/) | 長年の瞑想指導者が、瞑想指導のためのルールベースのエキスパートシステムづくりを語る | 「師の代わりではなく、ずっと良くなった対話できる本と考えてほしい」 |

**空白：** 深い修行（サマーディ、洞察、伝統の段階）について評価されたAIコーチは見つかりませんでした。AIコーチと脳波（柱1）を組み合わせた研究もありません。

---

## 道を示す伝統

**マハーサマーディ（ヨガ）。** ヨガの伝統では、悟った師が瞑想の中で意識的に肉体を離れます。1952年3月7日のパラマハンサ・ヨガナンダの最期が、現代で最もよく知られた例です（[YSS](https://yssofindia.org/paramahansa-yogananda/Final-Years-and-Mahasamadhi)）。大事なのは死ぬことではなく、死さえも乱すことのできない心の境地です。若いヨガナンダが宇宙意識の体験に酔っていたとき、師スリ・ユクテスワは「さあ、バルコニーを掃こう」と箒を渡しました（[『あるヨギの自叙伝』14章](https://en.wikisource.org/wiki/Autobiography_of_a_Yogi/Chapter_14)）。

**ポワとトゥクダム（チベット仏教）。** ポワは、死の瞬間に意識を移す修行です。トゥクダムでは、高い境地の瞑想者が臨床的な死の後も数日間瞑想にとどまり、遺体が通常のようには傷まないと言われます。ウィスコンシン大学マディソン校のリチャード・デビッドソンらのチームがインドでトゥクダムの事例の脳波を記録したところ、厳しい現地条件のもとで、**分析した7例のいずれでも脳活動は検出されませんでした**（[Lottら, *Frontiers in Psychology*, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7876463/)）。科学はまだ見始めたばかりで、より良い道具が必要です。

**解脱（上座部仏教）。** ブッダ自身の最期は、すべての禅定と無色定を上り、いったん下りてから、四禅から出た直後に般涅槃したと伝えられます（[DN 16 大般涅槃経](https://www.accesstoinsight.org/tipitaka/dn/dn.16.1-6.vaji.html)）。上座部仏教もヨガも、**最期の心は一生の実践の積み重ねでできる**と教えます。ブッダは「一呼吸ごとに」死を想う修行者をほめ（AN 6.19）、ギーターは「常に浸っていたもの」に至ると説きます（8.6）。臨終の一念は、毎日の一念から育つのです。

これらは道の最も遠い端です。ほとんどの人はそこに届きません。でもその道は、ひとつのネガティブな思考に気づくことから始まる、同じ一本の道です。

---

## AIに渡すプロンプト

### プロンプトA：柱1（AI×BMI）

```text
あなたは神経科学・ブレイン・マシン・インターフェース（BMI）・AI・倫理・瞑想の伝統（上座部仏教、ヨガ、チベット仏教）に詳しい専門家です。
あなたが持っているすべての知識、そして私自身の研究コンテキスト・論文・データにアクセスできるならそれも使って、次のアイデアを検討してください。

【アイデア】
BMIとAIを連携させ、人が反芻やネガティブ思考に入った瞬間を検知し、穏やかな気づきを届けて心を静めへ、そして最終的には瞑想の伝統が語る解脱へと導くシステム。
ステージ1（日常／在家）：マインドフルネスの支援。反芻やネガティブ思考、ADHDなどの注意の癖への気づきと小さな修正。
ステージ2（深い修行／出家）：深い瞑想（サマーディ、ヴィパッサナー）と、自然に訪れる最期における静かで澄んだ心の支援。参照点はヨガのマハーサマーディ、チベット仏教のポワとトゥクダム、ウィスコンシン大学のトゥクダム脳波研究。死を引き起こしたり早めたりすることは絶対にしない。

【土台にできる先行研究】
反芻のリアルタイムfMRIニューロフィードバック、瞑想の前頭正中シータ波ニューロフィードバック、デフォルト・モード・ネットワークへの集束超音波、うつ病の閉ループ型脳深部刺激、脳波に合わせたバイノーラルビート、熟練者1人ずつを対象にしたジャーナと「滅」の脳波・fMRI研究。

【答えてほしいこと】
1. 現在の技術で可能なことと不可能なこと（トゥクダムの脳波研究で分かったこと・分かっていないことを含む）
2. ステージ1について、脳に埋め込まずに今すぐ作れる簡易版（脳波計・ウェアラブル・スマホ）
3. 具体的な設計と、最初に作るべき試作品
4. 反芻・サマーディ・ヴィパッサナー・死の過程について知られている神経・生理指標と、その信頼性（多くは熟練者1人の研究）。深い状態を判定したりご褒美として返したりせず、記録として扱う方法
5. 脳の計測と音（バイノーラルビートなど）の閉ループで、より深い瞑想を支えられるか。正直に検証するにはどうするか
6. 倫理的リスク（思考への介入、依存、悪用、プライバシー、スピリチュアル・バイパス）と対策
7. 研究者・開発者・瞑想指導者が一緒に取り組むための最初の一歩
```

### プロンプトB：柱2（AIの瞑想コーチング）

```text
あなたは瞑想の伝統（上座部仏教、ヨガ、チベット仏教、禅）、瞑想指導、AIシステム設計、臨床心理学、倫理に詳しい専門家です。
あなたが持っているすべての知識、そして私自身のコンテキスト（指導経験・研究・コード・データ）にアクセスできるならそれも使って、次のアイデアを検討してください。

【アイデア】
日常のマインドフルネスから、瞑想の伝統が語る解脱までを導くAIの瞑想コーチ。装置は不要で、人間の師の代わりにはしない。
ステージ1（日常／在家）：会話や日記の中の反芻やネガティブ思考に気づき、気づき（サティ）へ連れ戻す。毎日の実践を提案する。
ステージ2（深い修行／出家）：座るたびの面談。サマタ（16段階の呼吸瞑想 MN 118、禅定＝ジャーナ）とヴィパッサナー（四念処 MN 10、七清浄と16の観智）、またはパタンジャリのヨーガ・スートラの八支則に沿った導き。リトリート中の支え。そして自然に訪れる最期に、本人があらかじめ選んだ教えだけを届けること。死を引き起こしたり早めたりすることは絶対にしない。

【伝統の扱い】
経典／注釈（清浄道論・アビダンマ・ヴィヤーサ注）／現代の師／研究を区別し、どの系統のモデルで答えているかを明示してください。
近行定・ニミッタ・16観智は注釈や現代の師の体系であり、経典そのものではないことを踏まえてください。
悟りや境地は決して認定しない。クリヤ・ヨガなど入門限定の技法は再構成しない。

【土台にできる先行研究】
マインドフルネスの練習への参加を高めたLLMエージェント（CSCW 2025）、経典に根拠を置く仏教チャットボット、AIファシリテーター付きのジャーナ・リトリート、瞑想の好ましくない体験の研究（瞑想経験者の約10%が日常生活に何らかの支障を報告。困難を経験した人では72%がリトリートの最中か直後に始まった）。

【答えてほしいこと】
1. 人間の師と比べて、AIコーチにできることとできないこと
2. 具体的な設計：座る前後の対話、実践者の履歴の記憶、出典付きで経典に根拠を置く方法
3. 面談の設計：サマタでは継続時間・呼吸の変化・心地よさを感じた場所・光の相の性質・決めた時刻に出られたか・再現性を、ヴィパッサナーでは24時間の実践時間と「何が起きたか→どうラベルづけしたか→どうなったか」の三段階の報告を聞く
4. 本人の体験を伝統の地図と正直に照らし合わせる方法（悟りの誤った認定や、お世辞を避ける）
5. 安全：体験の中身ではなく、苦痛・生活への支障・続いている期間で判断し、緊急／臨床家／師の三段階の紹介基準を提案する。「生滅智」と躁、「暗夜」とうつや解離の重なりへの対処を含める
6. 最期：本人の伝統の言葉だけを届け、布教しない。来世の結果を約束しない。鎮静の判断は本人と医療チームに委ねる
7. 汎用のAIで今すぐ作れる最初の試作品と、その評価方法
8. 将来、脳波やBMIのデータとどう組み合わせるか（一人称の報告を主に、計測は補助に）
9. 倫理的リスク（依存、偽りの権威、商業化、伝統のゆがみ、スピリチュアル・バイパス）と対策。指導者・サンガ・研究者・開発者が一緒に取り組むための最初の一歩
```

## 貢献のしかた

- AIが出した成果をIssueで共有してください（プロンプトAとBのどちらを使ったかも書いてください）
- フォークして試作品を作ったら、リンクやPull Requestで教えてください
- 抜けている先行事例があれば、出典リンク付きで追加してください
- 瞑想指導者の方からの、地図や紹介ルールへの訂正は特に歓迎します
- 倫理的な懸念や反論も大歓迎です

---

## Note / 注意

This is not a medical device or treatment. If you are struggling, please talk to a professional.
これは医療機器や治療法の提案ではありません。心の不調があるときは専門家に相談してください。

## License / ライセンス

CC0 1.0 (Public Domain). Copy, modify, and use freely. / 自由にコピー・改変・利用してください。

Idea by matan-z.
