# Idea Prompt: Mind-Tuning AI × BMI / 心を整えるAI×BMI

> This is not a finished product. It is an idea seed. Please copy the prompt, give it to your AI, and share what comes out.
> これは完成品ではなく「アイデアの種」です。プロンプトをコピーしてAIに渡し、出てきたものを共有してください。

[English](#english) | [日本語](#日本語)

---

# English

## Why this repository exists

I cannot build this myself. But an AI's answer depends on the context of the person using it. If a BMI researcher or neuroscientist gives this prompt to their AI, the result may be far closer to reality than anything I can get. **Please try it, and please share this repository.**

## The idea

A brain-machine interface (BMI) connected to AI notices when your mind falls into a negative loop such as rumination, and gently gives you awareness at that moment. Phone notifications compete to steal our attention for ads and algorithms. This would be the opposite: the most direct notification, used only for the user's own peace of mind.

The first goal is simple and measurable: **less rumination, a steadier mind.** But the real aim is older than any technology. Contemplative traditions have long said that suffering comes from the mind grasping at its own thoughts, and that freedom comes from seeing this clearly. Buddhism calls the goal liberation (vimutti, moksha). This idea asks whether a machine that has read every scripture ever written could serve as a quiet witness to the mind, helping a person see their thoughts before being carried away by them.

## Two stages

1. **Stage 1 — Lay life (everyday mode).** For anyone. The user does not need to think about spiritual goals. The AI notices rumination, negative thinking, and habits such as ADHD-related distraction or forgetting a sudden idea, and offers awareness and small corrections ("You seem to be going in circles right now"). In Buddhist terms this is sati, mindfulness: simply knowing what the mind is doing right now.
2. **Stage 2 — Renunciant (deep practice mode).** For those who choose a path of liberation, as in Theravada Buddhism and Yoga. The AI watches over the brain during meditation, supports deep meditation (samadhi) and the clear seeing of impermanence (vipassana), and helps keep the mind calm and lucid at the natural end of life.

**Stage 2 never aims to cause or hasten death.** It only supports a clear, peaceful mind when death comes naturally.

## Where the technology is today

- **Implanted BMIs read movement intent, not thoughts.** Current devices decode attempted hand movement or attempted speech. They cannot read the content of a thought, so "detecting rumination" directly from neurons is not possible yet.
- **Closed-loop brain stimulation for depression is being researched.** In a single-patient study, a device detected a personal neural marker of depressive symptoms and delivered stimulation only when it appeared; the patient went into remission ([Scangos et al., *Nature Medicine*, 2021](https://www.nature.com/articles/s41591-021-01480-w)). This is the closest existing example of "sense a mental state, then respond."
- **Non-invasive tools can already approximate Stage 1.** fMRI and EEG can track brain networks linked to mind-wandering and rumination (the default mode network), and feed that back to the user in real time. See the prior work below.

## Prior work (what already exists)

Research checked in December 2026. Most of it is small and early, which is why more people are needed.

| Work | What it does | What it shows |
| --- | --- | --- |
| [Real-time fMRI neurofeedback for repetitive negative thinking (Laureate Institute)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10238612) | Double-blind, sham-controlled trial in major depression; patients learn to regulate brain regions linked to repetitive negative thinking | Proof of concept that rumination-related brain activity can be trained with feedback |
| [Network neurofeedback at 7 Tesla to reduce rumination (NCT05933148)](https://clinicaltrials.gov/study/NCT05933148) | Ongoing trial training the influence of medial prefrontal cortex on the precuneus | Rumination is now a direct target of neurofeedback trials |
| [Mindfulness-based real-time fMRI neurofeedback for adolescents](https://pmc.ncbi.nlm.nih.gov/articles/PMC10580563/) | Teens practise mindfulness in the scanner while lowering default mode network activity | Mindfulness and neurofeedback are being combined for rumination |
| [Closed-loop frontal midline theta neurofeedback (Brandmeyer & Delorme, 2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7344173) | EEG neurofeedback during breath-focus meditation; 24 novices, 8 sessions, sham control | Novices learned to raise a meditation-related EEG rhythm; sham group did not |
| [Focused ultrasound to the posterior cingulate cortex (Lord et al., 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11184145) | Non-invasive ultrasound stimulation of a default-mode hub; 30 healthy adults, sham control | Reduced default-mode connectivity and higher state mindfulness in the active group; the active-vs-sham difference was not significant |
| [Jhourney](https://www.jhourney.io/) | Startup offering 7-day "jhana" meditation retreats with an AI facilitator; [earlier reported](https://pluralism.org/news/silicon-valley-start-aims-unlock-buddhist-jhana-states-tech) to explore EEG | Shows demand for technology-assisted deep meditation; no published research on its site |
| [MuseEEGClassifier](https://github.com/zhijiee/MuseEEGClassifier) | Open-source Android app that classifies "mindfulness" vs "active" state from a Muse EEG headband | A starting point; we found no mature, maintained open-source meditation-state classifier, which is an open gap |

## Open question: sound entrainment (such as Hemi-Sync) + BMI

Can sound techniques such as Hemi-Sync (binaural beats from the Monroe Institute) be linked with brain sensing to guide a person into deeper meditation? What we found:

- **No peer-reviewed study connects Hemi-Sync itself to a BMI or closed-loop system.** EEG reports on Hemi-Sync come mostly from sources linked to the Monroe Institute, with little independent replication.
- **The closest work is closed-loop binaural beats.** One trial adjusted binaural beats in real time from a single-channel EEG headset; 25 healthy adults reached slower brain rhythms far more often than with sham audio ([Kahathuduwa et al., *Physiologia*, 2025](https://www.mdpi.com/2673-9488/5/4/44)). The authors work for the company developing it and call the results preliminary.
- **An older EEG study** found that binaural beats changed brain activity in experienced meditators but not in novices ([2011, PubMed](https://pubmed.ncbi.nlm.nih.gov/21480784/)).
- Evidence for binaural beats in general remains mixed. **A closed loop (sense the brain → adjust the sound → sense again) during real meditation is an open research direction.** Contributions are very welcome.

## Two traditions that point the way

**Mahasamadhi (Yoga).** In the yogic tradition, a realized master leaves the body consciously, in meditation. Paramahansa Yogananda's passing in 1952 is the best-known modern account. The point is not the dying but the mastery: a mind so settled that even death does not disturb it.

**Phowa and Tukdam (Tibetan Buddhism).** Phowa is a practice for transferring consciousness at the moment of death. In tukdam, some advanced meditators are said to remain in meditation for days after clinical death, without the usual signs of decay. A team including Richard Davidson (University of Wisconsin–Madison) recorded EEG in tukdam cases in India and found **no detectable brain activity in any of the 7 cases analysed**, under very difficult field conditions ([Lott et al., *Frontiers in Psychology*, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7876463/)). Science has only begun to look, and better tools are needed.

**Liberation (Theravada Buddhism).** Many traditions, including Theravada and Tibetan Buddhism, hold that the state of mind at the moment of death shapes what follows. Whatever one believes about that, a clear and peaceful mind at the end of life is a goal almost everyone can share.

These mark the far end of the road. Most of us will never reach it. But the road is the same one that begins with noticing a single negative thought.

## Prompt to give your AI

```text
You are an expert in neuroscience, brain-machine interfaces, AI, ethics, and contemplative traditions (Theravada Buddhism, Yoga, Tibetan Buddhism).
Please examine the following idea using everything you know, including my own research context, papers, and data if you have access to them.

[Idea]
A BMI connected to AI detects when a person falls into rumination or negative thinking, and gently gives awareness to guide the mind toward calm and, ultimately, toward liberation as the contemplative traditions describe it.
Stage 1 (everyday / lay life): mindfulness support. Awareness and small corrections for rumination, negative thinking, and attention habits such as ADHD.
Stage 2 (deep practice / renunciant): support for deep meditation (samadhi, vipassana) and a calm, lucid mind at the natural end of life. Reference points: Mahasamadhi in Yoga, Phowa and Tukdam in Tibetan Buddhism, and the University of Wisconsin tukdam EEG study. It must never cause or hasten death.

[Prior work to build on]
Real-time fMRI neurofeedback for rumination, EEG frontal midline theta neurofeedback for meditation, focused ultrasound to the default mode network, closed-loop deep brain stimulation for depression, and EEG-guided binaural beats.

[Please answer]
1. What is possible with current technology, and what is not (including what the tukdam EEG study has and has not shown)
2. A non-invasive version that can be built now (EEG, wearables, smartphone) for Stage 1
3. A concrete design and the first prototype to build
4. What neural or physiological markers of rumination, samadhi, vipassana, or the dying process are known, and how a system could use them without interfering
5. Whether a closed loop of brain sensing and sound (e.g. binaural beats) could support deeper meditation, and how to test it honestly
6. Ethical risks (intervening in thought, dependence, misuse, privacy, spiritual bypassing) and safeguards
7. The first step for researchers, developers, and meditation teachers who want to work on this together
```

## How to contribute

- Share what your AI produced in an Issue
- Fork and build a prototype, then send a link or Pull Request
- Add prior work we missed (with a source link)
- Ethical concerns and criticism are very welcome

---

# 日本語

## このリポジトリについて

私には実装する技術はありません。でもAIの答えは、使う人のコンテキストによって変わります。BMIの最先端の研究者がこのプロンプトを自分のAIに渡せば、私が得られるものよりずっと実現に近い成果物が出るかもしれません。**ぜひ試して、このページを拡散してください。**

## アイデア

BMI（脳と機械をつなぐ装置）とAIが連携し、心が反芻などのネガティブな思考のループに入った瞬間に気づいて、そっと気づきを届けます。スマホの通知は、広告やアルゴリズムが注意を奪い合う仕組みです。これはその逆で、本人の心の平和のためだけに使われる、いちばん直接的な通知です。

最初の目標はシンプルで、測ることもできます。**反芻を減らし、心を安定させること。** ただ、本当の目的はどんな技術よりも古いものです。瞑想の伝統はずっと同じことを言ってきました。苦しみは心が自分の思考をつかんで離さないことから生まれ、自由はそれをはっきり見ることから生まれる。仏教ではその到達点を解脱と呼びます。このアイデアは、あらゆる経典を読み込んだ機械が心の静かな証人となり、思考に流される前に自分の思考を見る手助けができるか、という問いです。

## 2つのステージ

1. **ステージ1：在家モード（日常）。** 誰でも使えます。悟りや解脱を意識する必要はありません。AIが反芻やネガティブ思考、ADHDの癖（話が逸れる、思いつきを忘れるなど）に気づき、「今ぐるぐるしてますね」といった気づきと小さな修正を届けます。仏教でいう「サティ（気づき）」、いま心が何をしているかをただ知ることです。
2. **ステージ2：出家モード（修行）。** 上座部仏教やヨガでいう解脱を目指す人のためのモードです。瞑想中の脳の状態を見守り、深い瞑想（サマーディ）と無常をはっきり見ること（ヴィパッサナー）を支え、自然に訪れる最期のときも心を静かで澄んだ状態に保つ手助けをします。

**ステージ2は、死を引き起こしたり早めたりすることを目的にしません。** 自然に訪れる最期に、心が澄んで穏やかでいられるよう支えるだけです。

## 現在の技術との関係

- **埋め込み型のBMIが読むのは「運動の意図」で、思考の内容ではありません。** 今の装置は、手を動かそうとする意図や話そうとする意図を読み取ります。思考の中身は読めないため、神経から反芻を直接見つけることはまだできません。
- **うつ病では、閉ループ型の脳刺激が研究されています。** 患者1人を対象にした研究では、症状に結びつく本人固有の脳の信号を装置が検知したときだけ刺激し、患者は寛解しました（[Scangosら, *Nature Medicine*, 2021](https://www.nature.com/articles/s41591-021-01480-w)）。「心の状態を検知して応答する」に最も近い既存の例です。
- **体に埋め込まない方法なら、ステージ1に近いことはすでにできます。** fMRIや脳波で、雑念や反芻に関わる脳のネットワーク（デフォルト・モード・ネットワーク）を捉え、リアルタイムで本人に返す研究があります。下の先行事例を参照してください。

## 先行事例（すでにあるもの）

2026年12月時点で確認しました。多くは小規模で初期段階です。だからこそ、より多くの人の力が必要です。

| 事例 | 内容 | 分かったこと |
| --- | --- | --- |
| [反芻のリアルタイムfMRIニューロフィードバック（Laureate研究所）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10238612) | うつ病患者を対象にした二重盲検・偽フィードバック対照の試験。反芻に関わる脳の部位を自分で調整する練習をする | 反芻に関わる脳活動を、フィードバックで訓練できる可能性を示した |
| [7テスラMRIによる反芻のネットワーク・ニューロフィードバック（NCT05933148）](https://clinicaltrials.gov/study/NCT05933148) | 内側前頭前野から楔前部への影響を訓練する、進行中の試験 | 反芻そのものが、ニューロフィードバック試験の直接の標的になっている |
| [10代向け・マインドフルネスとリアルタイムfMRIの組み合わせ](https://pmc.ncbi.nlm.nih.gov/articles/PMC10580563/) | スキャナーの中でマインドフルネスを実践しながら、デフォルト・モード・ネットワークの活動を下げる | 反芻に対して、マインドフルネスとニューロフィードバックの併用が試されている |
| [前頭正中シータ波の閉ループ・ニューロフィードバック（Brandmeyer & Delorme, 2020）](https://pmc.ncbi.nlm.nih.gov/articles/PMC7344173) | 呼吸に集中する瞑想中に脳波でフィードバック。初心者24人、8回、偽フィードバック対照 | 初心者が瞑想に関わる脳波を高められた。偽フィードバック群では変化なし |
| [後部帯状皮質への集束超音波（Lordら, 2024）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11184145) | 体に埋め込まない超音波刺激。健康な成人30人、偽刺激対照 | 刺激群でデフォルト・モード・ネットワークのつながりが下がり、マインドフルな状態が増えた。ただし偽刺激群との差は有意ではない |
| [Jhourney](https://www.jhourney.io/) | AIファシリテーター付きの7日間「ジャーナ（禅定）」瞑想リトリートを提供するスタートアップ。[以前は脳波の活用も報じられた](https://pluralism.org/news/silicon-valley-start-aims-unlock-buddhist-jhana-states-tech) | 技術で深い瞑想を助けることへの需要を示している。サイトに研究成果の公表はない |
| [MuseEEGClassifier](https://github.com/zhijiee/MuseEEGClassifier) | Museの脳波ヘッドバンドから「マインドフル」と「活動中」を見分ける、オープンソースのAndroidアプリ | 出発点になる。ただ、成熟して保守されている瞑想状態の判定器は見つからず、ここは空白になっている |

## 未解決の問い：ヘミシンクのような音響技法×BMI

ヘミシンク（モンロー研究所のバイノーラルビート技法）のような音の技法を脳の計測とつなげて、より深い瞑想に導けるか。調べた結果は次のとおりです。

- **ヘミシンクそのものをBMIや閉ループの仕組みとつなげた査読付き研究は見つかりませんでした。** ヘミシンクの脳波に関する報告は、モンロー研究所に関係する資料が中心で、独立した検証はわずかです。
- **最も近いのは、閉ループ型のバイノーラルビートです。** 1チャンネルの脳波ヘッドセットの信号に合わせてバイノーラルビートをリアルタイムに調整した試験では、健康な成人25人が、偽の音より高い割合でゆっくりした脳波の状態に達しました（[Kahathuduwaら, *Physiologia*, 2025](https://www.mdpi.com/2673-9488/5/4/44)）。著者は開発企業の関係者で、結果は予備的としています。
- **以前の脳波研究**では、バイノーラルビートが熟練の瞑想者の脳活動を変えた一方、初心者では変化が見られませんでした（[2011年, PubMed](https://pubmed.ncbi.nlm.nih.gov/21480784/)）。
- バイノーラルビート全般の効果は、研究によって結果が分かれています。**実際の瞑想中に「脳を測る→音を調整する→また測る」という閉ループを回す研究は、まだ空白です。** ぜひ一緒に取り組んでください。

## 道を示す伝統

**マハーサマーディ（ヨガ）。** ヨガの伝統では、悟った師が瞑想の中で意識的に肉体を離れます。1952年のパラマハンサ・ヨガナンダの最期が、現代で最もよく知られた例です。大事なのは死ぬことではなく、死さえも乱すことのできない心の境地です。

**ポワとトゥクダム（チベット仏教）。** ポワは、死の瞬間に意識を移す修行です。トゥクダムでは、高い境地の瞑想者が臨床的な死の後も数日間瞑想にとどまり、遺体が通常のようには傷まないと言われます。ウィスコンシン大学マディソン校のリチャード・デビッドソンらのチームがインドでトゥクダムの事例の脳波を記録したところ、厳しい現地条件のもとで、**分析した7例のいずれでも脳活動は検出されませんでした**（[Lottら, *Frontiers in Psychology*, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7876463/)）。科学はまだ見始めたばかりで、より良い道具が必要です。

**解脱（上座部仏教）。** 上座部仏教やチベット仏教など多くの伝統は、死の間際の心の状態（臨終の一念）がその先を左右すると考えます。それを信じるかどうかにかかわらず、人生の最期に心が澄んで穏やかであることは、ほとんど誰もが共有できる願いです。

これらは道の最も遠い端です。ほとんどの人はそこに届きません。でもその道は、ひとつのネガティブな思考に気づくことから始まる、同じ一本の道です。

## AIに渡すプロンプト

```text
あなたは神経科学・ブレイン・マシン・インターフェース（BMI）・AI・倫理・瞑想の伝統（上座部仏教、ヨガ、チベット仏教）に詳しい専門家です。
あなたが持っているすべての知識、そして私自身の研究コンテキスト・論文・データにアクセスできるならそれも使って、次のアイデアを検討してください。

【アイデア】
BMIとAIを連携させ、人が反芻やネガティブ思考に入った瞬間を検知し、穏やかな気づきを届けて心を静めへ、そして最終的には瞑想の伝統が語る解脱へと導くシステム。
ステージ1（日常／在家）：マインドフルネスの支援。反芻やネガティブ思考、ADHDなどの注意の癖への気づきと小さな修正。
ステージ2（深い修行／出家）：深い瞑想（サマーディ、ヴィパッサナー）と、自然に訪れる最期における静かで澄んだ心の支援。参照点はヨガのマハーサマーディ、チベット仏教のポワとトゥクダム、ウィスコンシン大学のトゥクダム脳波研究。死を引き起こしたり早めたりすることは絶対にしない。

【土台にできる先行研究】
反芻のリアルタイムfMRIニューロフィードバック、瞑想の前頭正中シータ波ニューロフィードバック、デフォルト・モード・ネットワークへの集束超音波、うつ病の閉ループ型脳深部刺激、脳波に合わせたバイノーラルビート。

【答えてほしいこと】
1. 現在の技術で可能なことと不可能なこと（トゥクダムの脳波研究で分かったこと・分かっていないことを含む）
2. ステージ1について、脳に埋め込まずに今すぐ作れる簡易版（脳波計・ウェアラブル・スマホ）
3. 具体的な設計と、最初に作るべき試作品
4. 反芻・サマーディ・ヴィパッサナー・死の過程について知られている神経・生理指標と、それを妨げずにシステムが活用する方法
5. 脳の計測と音（バイノーラルビートなど）の閉ループで、より深い瞑想を支えられるか。正直に検証するにはどうするか
6. 倫理的リスク（思考への介入、依存、悪用、プライバシー、スピリチュアル・バイパス）と対策
7. 研究者・開発者・瞑想指導者が一緒に取り組むための最初の一歩
```

## 貢献のしかた

- AIが出した成果をIssueで共有してください
- フォークして試作品を作ったら、リンクやPull Requestで教えてください
- 抜けている先行事例があれば、出典リンク付きで追加してください
- 倫理的な懸念や反論も大歓迎です

---

## Note / 注意

This is not a medical device or treatment. If you are struggling, please talk to a professional.
これは医療機器や治療法の提案ではありません。心の不調があるときは専門家に相談してください。

## License / ライセンス

CC0 1.0 (Public Domain). Copy, modify, and use freely. / 自由にコピー・改変・利用してください。

Idea by anata.
