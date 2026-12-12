# ハンズオン資料一式：Fabric のオントロジー × Microsoft Foundry

c-nova/FabricOntology_Trading のオントロジーと公開 Data Agent を材料にして、Microsoft Foundry で「判断まで手伝う」エージェントを作る 2 時間のハンズオンの資料。Copilot harness のプロンプトエージェントを基本にし、Hosted agent は発展課題に回している。

題材は **N1 契約リスク・トリアージ** とする。朝に届いた 10 件の連絡を、Fabric の事実・架空の社内規程・Microsoft-Decision-1.1 の判定で仕分け、今すぐ人が見るべきものだけを依頼メモの下書きと一緒に先に知らせるエージェントを作る。

## ファイル

| ファイル | 中身 | 主に読む人 |
|---|---|---|
| [01_fabric-questions-and-answers.md](01_fabric-questions-and-answers.md) | 質問集。オントロジーと Data Agent の価値を感じる 22 問と、答え・見どころ・よくあるズレ（折りたたみ） | 参加者（配る） |
| [02_foundry-scenario-ideas.md](02_foundry-scenario-ideas.md) | アイデア集。今日の部品を業務に広げるヒントと、題材 12 本（N1 が今日のハンズオン） | 参加者（配る） |
| [03_participant-guide.md](03_participant-guide.md) | 参加者向けの手順書。Lab 1〜4 の操作、エージェントへの質問文と想定回答（折りたたみ）、貼り付け用の文 | 参加者（配る） |
| [04_instructor-guide.md](04_instructor-guide.md) | 講師ガイド。いまの検証状況、当日の進行表と話すこと、切り替え、答え合わせの話し方、質問集とアイデア集の講師メモ（検証状況、デモ、案 A〜C）、想定問答、片付け | 講師 |
| [05_instructor-setup.md](05_instructor-setup.md) | 講師セットアップガイド。アカウントと権限、TPM と容量、環境の確認、事前確認の手順（T0〜T9）と合否、当日の構成の決め方、外れたときの直し方、合否と正解値の一覧（8 章。もと 03 の付録 G） | 講師 |
| [06_rehearsal-record.md](06_rehearsal-record.md) | 事前確認の記録用紙。回ごとにコピーして使う | 講師 |
| [assets/signals_inbox.csv](assets/signals_inbox.csv) | Lab 3 で添付する架空のシグナル 10 件 | 参加者 |
| [assets/skills/contract-signal-triage/SKILL.md](assets/skills/contract-signal-triage/SKILL.md) | トリアージの手順、規程の当てはめ方、判定の問い、仕分けのルール、架空規程の要点をまとめたスキル | 参加者 |
| [assets/triage_questions.json](assets/triage_questions.json) | Decision 1.1 に渡す判定の問い（5 問）。スキルと手順書の Lab 2（2-2〜2-4）に同じものが入っている | 講師 |
| [assets/decision11_openapi.yaml](assets/decision11_openapi.yaml) | Decision 1.1 を呼ぶ OpenAPI 定義。リソース名と配備名の 2 か所を書き換えて使う | 講師 |
| [assets/instructions_lab1.txt](assets/instructions_lab1.txt) / [assets/instructions_lab3.txt](assets/instructions_lab3.txt) | エージェントの指示文（Lab 1 用と Lab 3 用） | 参加者 |

## ハンズオンの流れ（120 分）

| 時間 | パート | 中身 |
|---|---|---|
| 0:00〜0:10 | 導入 | 12/1 の朝に 10 件の連絡が届いた、という場面。「データはそろった。次は判断」 |
| 0:10〜0:35 | Lab 1 トリアージの材料を Fabric で確かめる | harness のエージェントに Fabric IQ を付け、シグナルの契約につながる 5 問を聞く |
| 0:35〜1:00 | Lab 2 判断を部品にする | 講師が準備した Decision 1.1 ツール（Toolbox `trading-decision11-toolbox` など）を付け、S01 を 1 件だけ判定。事実を足す・引くと確率が動く |
| 1:00〜1:05 | 休憩 | |
| 1:05〜1:40 | Lab 3 トリアージ エージェントを組む | スキルを作り、10 件を「最優先・人が確認・今週中・様子見」に仕分ける |
| 1:40〜1:52 | Lab 4 エージェントに問い返す | 理由と期限を聞く、しきい値を変える、送信と判定値の書き換えを断るのを確かめる |
| 1:52〜2:00 | まとめ | 次の一歩（Hosted agent、Routines、Evaluation、Guardrails） |


## 前提にしている環境

このリポジトリの検証環境（同じデモテナント）をそのまま使う想定。

- Fabric: ワークスペース `Trading`、公開 Data Agent `TradingDA_Multisector`（Ontology `TradingOntology_Multisector_Rebuild` と `LH_Group_SAP` を参照）
- Foundry: harness 対応リージョンのプロジェクト、会話用モデル `gpt-6.1-sol`（実測版 `2026-09-29`。別配備名なら同モデルの配備）、判定用モデル Microsoft-Decision-1.1 の配備（`trading-decision-11`）
- 接続とツール: Fabric IQ（ユーザー委任。ツール上の表示名は検証時 `TradingDAMultisector2` など登録名による）、講師が事前準備した Decision 用 Toolbox `trading-decision11-toolbox`（許可するのは `decide`［接続上 `decision_one___decide` と表示され得る］のみ。裏側の OpenAPI 接続 `trading-decision-openapi-conn` はプロジェクトのマネージド ID）
- 権限、TPM、容量の準備は、講師セットアップガイド（05）の 1 章と 2 章

