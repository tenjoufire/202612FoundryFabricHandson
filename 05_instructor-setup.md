# 講師セットアップガイド：環境を整えて事前確認を人の手で進める

ハンズオン（N1 契約リスク・トリアージ）の前に講師がやることを、やる順に並べた。アカウントと権限を用意し、環境を確かめ、参加者と同じ権限で手順書（03）を通して、当日の構成を決めるところまで。

事前確認は人の手で行う（2026-12-02 決定）。ポータルの操作、トレースの見方、時間と使用量の測り方、合否の決め方まで、このガイドを上から進めれば終わるように書いた。

| 使うもの | 中身 |
|---|---|
| このガイド（05） | 準備の手順、事前確認の手順（T0〜T9）、当日の構成の決め方、外れたときの直し方、合否と正解値の一覧（8 章） |
| 記録用紙（06） | 事前確認の結果を書く表。回ごとにコピーして使う |
| 手順書（03） | 参加者の操作、質問文、想定回答（各 Lab の折りたたみ） |
| 講師ガイド（04） | 当日の進行、切り替え、話のネタ、想定問答 |

ポータルの画面名とボタン名は 2026-12-09 時点の Microsoft Learn に合わせた。画面が変わっていたら、近い名前のものを選び、記録用紙に書いておく。

**いちばん大きなリスク（12/9 に Learn で確認）**: Learn の Copilot harness のページには「Toolbox を呼ぶには、エージェントごとの ID（`instance_identity.principal_id`）にプロジェクトの `Foundry User` が要る。付与はエージェントを作ったあとにしかできない」とある。参加者は当日それぞれ新しいエージェントを作り、Lab 2 で Toolbox `trading-decision11-toolbox` を付ける。付与が本当に要るなら、Lab 1 と Lab 2 のあいだに全員分のエージェントへロールを付ける作業が入る。事前確認の R15（T3）で白黒をつけ、要るなら 1-3 の手順で当日の段取りを決める。

---

## 0. 全体の流れ

| いつ | やること | 章 | 人 | 目安 |
|---|---|---|---|---|
| 10 日前ごろ | アカウントと権限を用意する。配備の TPM を上げ、足りなければクォータを申請する | 1 | 講師、テナントと Azure の管理者 | 1〜2 時間 |
| 7 日前 | 環境を確かめ、1 回目の事前確認（T0〜T7） | 2・3 | 講師 1 人 | 3〜4 時間 |
| 6〜3 日前 | 外れたところを直し、直したところから流し直す | 3・6 | 講師 | 外れ方しだい |
| 2〜1 日前 | 負荷試験（T8）と時間の計測（T9）。当日の構成を決める | 3・4 | 5 人、資料を初めて見る人 1 人 | 30 分と 2 時間 |
| 当日の朝 | 15 分の確認 | 5 | 講師 | 15 分 |

権限の変更は、効くまで時間がかかる。Fabric の共有は、サインイン中の人に反映されるまで最大 2 時間。権限を付けたその場でテストを済ませようとしない。

---

## 1. アカウントと権限を用意する

### 1-1 用意するアカウント

| アカウント | 使いみち | 数 |
|---|---|---|
| 講師 | 配備・接続・ツール・共有・容量の変更、トレースの確認 | 1〜2 |
| テスト用 | 参加者と同じ権限で手順書を通す | 1（負荷試験では 5） |
| 参加者 | 当日に配る | 人数分と予備 2〜3 |

1. テナントの **User Administrator** など、ユーザー作成を担当する人が、Microsoft Entra 管理センターの **Entra ID → Users → New user → Create new user** で、同じデモテナントに `Member` ユーザーを作る。参加者には Entra の管理者ロールを付けない
2. 参加者とテスト用ユーザーをハンズオン専用のセキュリティグループに入れる。講師用のグループとは分け、Azure のロールと Fabric の共有は原則このグループに付ける。テスト用ユーザーに過去の管理者権限や、別グループからの広い権限が残っていないか確認する
3. アカウントは 1 人に 1 つずつ配り、初回のパスワード変更や MFA 登録を事前に本人に済ませてもらう。Fabric と Foundry は、同じテナントの同じアカウントで開く。テスト用で動いても、配布前に各アカウントのグループ所属と Fabric の利用資格を確認する

### 1-2 講師に要る権限

| やること | 要る権限 | 付ける場所 |
|---|---|---|
| モデルの配備、TPM の変更 | Foundry Account Owner か Foundry Owner（Azure の Owner でもよい） | Foundry リソース `fdy-trading-feas` |
| 接続とツールを作る | Foundry Project Manager | プロジェクト `proj-trading-feas` |
| 参加者グループやマネージド ID に Azure ロールを付ける | Azure の Owner、Role Based Access Control Administrator など、対象にロールを割り当てられる管理者に依頼する | 割り当て先ごとに 1-3 の範囲を使う。リソースグループ全体への付与は不要 |
| クォータを申請する | Owner か Contributor（Learn の quota の手順ページ。Quota Request Operator を例に挙げるページもある） | サブスクリプション |
| 参加者のエージェントの ID にロールを付ける（R15 で要ると分かった場合） | プロジェクトでロールを割り当てられる権限（Owner、Role Based Access Control Administrator など） | Foundry プロジェクト `proj-trading-feas` |
| Data Agent と参照先を共有する | ワークスペースの Admin か Member | Fabric ワークスペース `Trading` |
| Fabric 容量のサイズ変更と一時停止 | 容量の管理者と、容量リソースへの書き込み権限 | 共有の F4 容量 |
| トレースを読む | Log Analytics Reader | プロジェクトにつないだ Application Insights |

Foundry のロールは名前が変わったばかりで、画面によっては旧名（Azure AI User、Azure AI Project Manager など）で出る。中身は同じ。

### 1-3 参加者とテスト用アカウントに付ける権限

参加者は [手順書 03](03_participant-guide.md) に沿って Foundry でエージェントとスキルを作り、Fabric では公開データを読むだけ。**Azure の `Contributor` や Fabric ワークスペースの `Contributor` は付けない。** これまでの管理者アカウントでの結果だけでは、下の権限で操作できるとは限らない。配布前にテスト用アカウントで確かめる。

| 手順書の操作 | 参加者に必要なロール・アクセス | 付ける場所 |
|---|---|---|
| 0〜4：プロジェクトを開き、既存モデルを選ぶ | `Reader` | Foundry リソース `fdy-trading-feas` |
| Lab 1〜4：エージェントを作成・保存して質問する。Lab 3 でスキルを作成・追加し、CSV を添付する | `Foundry User`（旧名 `Azure AI User`）。作成を伴うので `Foundry Agent Consumer` では足りない | Foundry プロジェクト `proj-trading-feas` |
| Lab 1・3・4：本人の ID で Fabric IQ を使う | Fabric の利用資格。公開 Data Agent の共有では `View details`、編集、再共有を追加しない | 各ユーザーの Fabric ライセンスと、`TradingDA_Multisector` の項目単位の共有 |
| Lab 1・3・4：Data Agent が参照先を読む | Ontology の `Read`。Lakehouse は `Read` と、SQL の参照に必要な読み取り（既存の SQL 権限で足りなければ、下記の条件で `Read all with SQL analytics endpoint`） | `TradingOntology_Multisector_Rebuild` と `LH_Group_SAP`。ショートカット先は必要な場合のみ |
| Lab 2・3・4：既存の Decision 1.1 ツール（Toolbox `trading-decision11-toolbox` など）を追加して使う | 参加者側は上記の Foundry ロールで試す。Decision API に対する権限は参加者ではなく、プロジェクトのマネージド ID に付ける（新しく作ったエージェントの ID に `Foundry User` が要るかは、下の「エージェントごとの ID」と T3 の R15 で確かめる） | Foundry プロジェクト。接続 `trading-decision-openapi-conn` と Toolbox `trading-decision11-toolbox` は講師が事前準備し、参加者には変更させない |
| Lab 1〜3：トレースでツールの入出力を見る | `Log Analytics Reader`。ログを参加者に公開してよい場合のみ付ける | プロジェクトに接続した Application Insights。アクセス設定上ワークスペース側での付与が必要なら、ハンズオン専用の Log Analytics ワークスペースに限る |

**講師が付与する順番**

1. Azure portal の **Access control (IAM) → Add role assignment** で、参加者グループにリソースの `Reader` とプロジェクトの `Foundry User` を付ける。**Check access** で、テスト用ユーザーの有効なロールを確認する。共有プロジェクトでは `Foundry User` を付けた人が名前の違うエージェントを作っても、参加者ごとのアクセス分離にはならない。他の用途と分ける必要があれば専用プロジェクトを使う
2. Fabric で、各ユーザーの利用資格を確認してから、公開 Data Agent と参照先を **Share / Manage permissions** で参加者グループに共有する。今回の非 Power BI 項目では、有償の F 容量と [Fabric Free などのユーザーライセンス](https://learn.microsoft.com/fabric/enterprise/licenses)がそろっているか確認する。F64 未満の Power BI コンテンツ向けのライセンス条件と混同しない
3. `LH_Group_SAP` を開けても表が読めない場合は SQL 権限を確認する。付与できるなら演習に使う表の読み取りに絞る。`Read all with SQL analytics endpoint` は、エンドポイントの全データを参加者に見せてよい場合だけ使う。SQL 分析エンドポイントがユーザー ID で OneLake を読む構成なら、対象テーブルの OneLake 読み取りも確認する。ショートカットが利用者の ID を引き継ぐ場合は参照先の対象パスも確認する。`Read all with Apache Spark` や `Trading` 全体の `Viewer` を、原因が分からないまま付けない
4. ログの閲覧範囲を確認してから、参加者グループに `Log Analytics Reader` を付ける。共有ログには他の人の会話や入出力も含まれ得る。参加者に見せられないログや保護されたテーブルは、講師が必要な範囲だけ見せる。`Privileged Monitoring Data Reader` が必要でも参加者には付けず、参加者自身のトレース確認は未実施と記録する

**接続が使う ID は、参加者のロールとは別に確認する。** Fabric IQ の `trading-p3-da-conn` は、呼び出した本人の Entra ID を使う。Decision の OpenAPI はプロジェクトのマネージド ID を使うため、Decision を配備したリソースで、その ID にだけ `Cognitive Services User` を付ける（2-5）。参加者に配備操作、クォータ、Fabric 容量、ロール割り当て、管理者同意の権限は渡さない。

**エージェントごとの ID（R15）。** Learn（2026-12-09 確認）には、次の記載がある。

- Copilot harness のページ: 「Toolbox を呼ぶ、または生成したファイルを返すには、同じプロジェクトの `Foundry User` を、エージェントの `instance_identity.principal_id` に付ける。付与はエージェントを作ったあとにしかできない。プロジェクトのマネージド ID には付けない。反映まで最大 5 分」
- Fabric IQ ツールのページ: 前提条件に「開発者の ID、エージェントのランタイム ID、OAuth の流れにかかわるユーザー ID に、プロジェクトの `Foundry User`」とある。ランタイム ID の意味は書かれていない（harness のページのエージェントごとの ID と同じものと読むのは推測）
- エージェント ID の概念ページ: 新しいエージェントは、作るたびに自分の ID を持つ。最初は何の権限もなく、Foundry はロールを自動では付けない。プロジェクト全体に一度で付ける方法は、Learn には見当たらない
- OpenAPI ツールのページ: プロジェクトの接続（マネージド ID）で呼ぶ OpenAPI ツールに、エージェントごとの付与が要るとは書かれていない

ここまでの検証（12/2・12/9）では、講師側で作ったエージェントで Toolbox と Fabric IQ が動いた。エージェントの ID にロールを付けたかどうかは記録がない。参加者と同じ権限のテスト用アカウントで新しく作ったエージェントで、付与なしで動くかを T3 で確かめる（R15）。

付与が要ると分かったら、当日は Lab 1 の 1-1 で全員がエージェントを作ったあと、Lab 2 までのあいだに、ロールを割り当てられる人が参加者のエージェントごとに次を流す（Learn の harness のページの手順。Bash 用なので、PowerShell なら書き換える）。反映に最大 5 分かかるので、Lab 1 の前半で済ませる。

```bash
PROJECT_ENDPOINT="https://<account>.services.ai.azure.com/api/projects/<project>"
PROJECT_ID="/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.CognitiveServices/accounts/<account>/projects/<project>"
AGENT_NAME="triage-<yourname>"
AGENT_IDENTITY_ID=$(az rest --method GET \
  --url "$PROJECT_ENDPOINT/agents/$AGENT_NAME?api-version=v1" \
  --resource "https://ai.azure.com" \
  --query "instance_identity.principal_id" \
  --output tsv)
# 53ca6127-db72-4b80-b1b0-d745d6d5456d は Foundry User のロール定義 ID
az role assignment create \
  --assignee-object-id "$AGENT_IDENTITY_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "53ca6127-db72-4b80-b1b0-d745d6d5456d" \
  --scope "$PROJECT_ID"
```

20 人分を回すなら、参加者の名前の一覧からループで流す。T3 で 1 人分を通し、所要時間を測っておく。間に合わない場合の逃げ道（Lab 2 を講師の画面で見せる、Toolbox を使わない構成にする）は 4 章。

**配る前の確認。** 講師とは別のブラウザープロファイルで、参加者と同じグループに属するテスト用アカウントを使う。T1〜T5 と T7 で、公開 Data Agent への質問、既存ツール・接続の追加、Decision の呼び出し、スキルの作成と CSV の添付、許可した範囲のトレース表示まで確認する。既存のツールや接続が一覧に出なければ、講師が設定を見直す。追加できないままなら講師デモに切り替え、参加者に `Foundry Project Manager` は付けない。

### 1-4 容量と TPM を先に押さえる

**Decision の配備は、1 回目の事前確認の前に上げる。** 11/19 に配備したときの `trading-decision-11` の容量は 1（1,000 TPM。Learn のクォータ表では 1,000 TPM あたり 1 RPM なので、1 分に 1 回）。12/2 と 12/9 の手動実行では 10 回の decide が 429 なしで返ったが、そのときの容量は記録がない。まず **Manage** → **Quota** で今の値を確かめて記録用紙に書き、下の目安まで上げる。

| 配備 | 当日の目安 | 考え方 |
|---|---|---|
| `trading-decision-11`（Microsoft-Decision-1.1） | 300,000 TPM（容量 300。1 分に 300 回） | 1 回 3,000 トークンと見て、20 人が 3 分で 10 回ずつ呼ぶと 200,000 TPM、1 分に約 67 回。1.5 倍の余裕で 300,000 TPM |
| `gpt-6.1-sol`（版 `2026-09-29`。別配備名なら同モデルの配備） | T5 と T8 で測った値から決める | Q3-1 の 1 回あたりの会話用モデルの入力は、12/9 の `gpt-6.1-sol` で約 7.1 万トークン（出力約 1.6 万）、12/2 の GPT-5.4 で約 8.5 万トークン（出力約 1.8 万、モデル呼び出し 5 回）。安全側に 1 回 10〜20 万トークンと見て、T5 と T8 の実測から決める。Lab 3 を 2 グループに分けて時間を散らせば必要量は下がる |

- TPM は Foundry の **Manage** → **Quota** の **Token per minute** タブで、配備を選んで変える。反映まで最大 15 分
- サブスクリプションのクォータが足りなければ、同じ画面の **Request quota** で申請する。通るまで日数がかかることがあり、使っていないクォータへの申請は通りにくい。10 日前には出す
- Decision 1.1 のクォータは Tier 1 でも 2.16M TPM（2,160 RPM）ある。足りなくなりやすいのは会話用モデルのほう
- Decision 1.1 の推奨リージョンに日本のリージョンはなく、ほかのリージョンへの要求は推奨リージョンに回される（Learn。そのぶん待ち時間が延びる）
- Fabric は共有の F4。当日だけ上げるか、案 C（Lab 1 を講師デモ）にするかは T8 で決める。上げるなら、使う時間帯と戻す時刻を容量の持ち主と決めておく。F64 未満の容量を大きくする変更は、ほぼすぐ効く（ライセンスの更新には最大 1 日かかることがある）

---

## 2. 環境を確かめる

講師のアカウントで進める。2-2 の 5 と 2-4 の 3 だけはテスト用アカウントで見る。結果は記録用紙（06）の 2 章に書く。

### 2-1 資料の版

- [ ] README に「12/9 の更新」がある（03 に付録 G がなく、このガイドに 8 章がある）
- [ ] `assets/skills/contract-signal-triage/SKILL.md` の「state の形」に `-34717988.51` が残っていない（`<…>` の書き方になっている）
- [ ] `assets/signals_inbox.csv` の S04 が「この1か月で」、S08 が「保証人の差し替え」になっている

### 2-2 Fabric

1. Azure portal の **Microsoft Fabric** で、`Trading` が載っている容量の状態が Active（一時停止していない）。サイズを控える
2. Fabric で `Trading` を開き、Data Agent `TradingDA_Multisector` のソースが `TradingOntology_Multisector_Rebuild` と `LH_Group_SAP` になっている
3. Data Agent を公開版に切り替えて Q1-1 を 1 回聞き、答えが返る。参加者が聞けるのは公開版だけ。下書きを直したあと公開し直していないなら、公開し直す
4. Data Agent と参照先が、同じリージョンの容量に載っている
5. テスト用アカウントで Fabric にサインインし、`TradingDA_Multisector` を開ける（1-3 の共有が効いている）

Data Agent のテナント設定（地域をまたぐ処理など）は、検証で動いているので変えない。エラーが出たときだけ見る。

### 2-3 Foundry のプロジェクトとモデル

1. [Microsoft Foundry](https://ai.azure.com/nextgen) を開き、**New Foundry** をオンにして `proj-trading-feas` を開く。リージョンは West US 3（Copilot harness の対応リージョン）
2. **Manage** → **Quota** で、`gpt-6.1-sol`（別配備名なら当日使う同モデルの配備）と `trading-decision-11` の TPM を控える。Decision は 1-4 の値に上げる
3. 2 つの配備が使える状態（Succeeded）になっている

### 2-4 トレース

1. **Build** → **Agents** → 上部の **Traces** を開く。右側に **Connect** が出るなら Application Insights がつながっていないので、つなぐ。**Manage** → **Project details** → **Connected resources** の **Add connection** からでもつなげる
2. 既存のエージェントか、手早く作ったエージェントに 1 回話しかけ、数分後に Traces に新しい行が出る
3. ログの公開を認めた場合は、テスト用アカウントでも Traces を開き、対象の会話のツール入出力まで見えるか確認する。`AuthorizationFailed` なら 1-3 の付与先を確認する。ログを公開しない場合は講師が画面で示し、参加者による確認は未実施とする

Traces には過去 90 日分が出る。取り込みには数分かかる。

### 2-5 接続とツール

1. **Manage** → **Project details** → **Connected resources** に、次の 2 つがある

| 接続 | 種類と認証 | 見るところ |
|---|---|---|
| `trading-p3-da-conn`（または `TradingDAMultisector2` など登録済みの Fabric IQ 接続） | Fabric IQ（Data Agent の MCP）。呼んだ人の Entra ID で動く | audience が `https://analysis.windows.net/powerbi/api`。エージェント上のツール表示名は登録名によって変わる |
| `trading-decision-openapi-conn` | OpenAPI。プロジェクトのマネージド ID | Target URL が Decision を配備した Foundry リソース、audience が `https://cognitiveservices.azure.com` |

2. Azure portal で、Decision を配備した Foundry リソースの **Access control (IAM)** を開き、プロジェクトのマネージド ID に Cognitive Services User が付いている。リソース側のマネージド ID ではなく、プロジェクトのほう。Learn の OpenAPI ツールのページはロール名を挙げず「対象の API 操作を許す最小権限のロール」と書いている。この検証環境では Cognitive Services User で動いた。なお、接続を使わずスキーマの中で直接マネージド ID 認証を指定する方式は 2027-01-08 に廃止予定（Learn）。今回の構成はプロジェクトの接続を使うので対象外
3. Decision の OpenAPI ツールと共有 Toolbox を用意する。新しいプロジェクトに Toolbox は自動では存在しないため、手順書（03）のとおり `trading-decision11-toolbox` を使う場合は講師が事前に用意しておく。まず裏側の OpenAPI ツールが未作成なら、**Build** → **Tools** → **Custom** → **OpenAPI** を開き、次のとおり入れて **Create tool**

| 欄 | 入れるもの |
|---|---|
| Name | `decision_one`。検証で同じ名前のツールが作ってあれば既存を使うか、`decision_handson` など別の名前にする |
| Description | シグナル1件の state と固定の問いを Microsoft-Decision-1.1 に送り、型付きの判定と確率を受け取る |
| Authentication method | Managed identity |
| Connection | `trading-decision-openapi-conn`（新しく作らない） |
| スキーマ | `assets/decision11_openapi.yaml`。2 か所（`servers.url` のリソース名、`model` の enum の配備名）を書き換えたもの |

   続けて、このツールを公開する共有 Toolbox（検証環境では `trading-decision11-toolbox`、許可対象は `decide`［接続上 `decision_one___decide` と表示され得る］のみ）がプロジェクトに用意され、テスト用アカウントから既存のまま選べることを確かめる（参加者には Toolbox の作成・変更や接続作成をさせない。Toolbox を用意しない環境では、Lab 2・Lab 3 とも同じ共有 OpenAPI ツール名を案内し、二重に付けさせない）。
4. Fabric IQ のツールは、参加者が既存の公開 Data Agent（`TradingDA_Multisector`）と既存接続を選んでエージェントごとに付ける（03 の 1-3）。表示名は環境の登録名（検証時は `TradingDAMultisector2`）になるため、2-6 で案内できるように控えておく。R2 で参加者のロールでは付けられないと分かったら、4 章の表のとおりにする

### 2-6 配る値を決める

03 の 0-1 の表を埋めて、配る版に入れる。03 には、プロジェクト名とツール一覧での表示名の欄が空けてある。

| 項目 | 値 |
|---|---|
| プロジェクト名 | `proj-trading-feas`（当日用に別のプロジェクトを作ったならその名前） |
| 会話用のモデル（配備名） | `gpt-6.1-sol`（版 `2026-09-29`。別名で配備したなら、03 の 0-1 と 1-2・3-2 の配備名も直す） |
| 判定用のモデル（配備名） | `trading-decision-11`（Decision ツール経由で使用） |
| Decision のツール（講師が用意） | `trading-decision11-toolbox`（許可するのは `decide`［接続上 `decision_one___decide`］のみ。Toolbox を使わない構成なら 2-5 の共有ツール名に 03 の 2-1・3-2 も直す） |
| Fabric の公開 Data Agent | `TradingDA_Multisector`（ツール一覧での表示名を書く。検証時は `TradingDAMultisector2`） |

あわせて、次を決める。

- 配布物を置く場所。配るのは 01（質問集）、02（アイデア集）、03（手順書）、`signals_inbox.csv`、`SKILL.md`、`instructions_lab3.txt`、03 の付録 A を使う場合だけ書き換え済みの `decision11_openapi.yaml`。04・05・06 は配らない
- `<yourname>` の決め方（例: アカウント名を英小文字で）
- 03 の 1-6 の想定回答にある「8 契約の事実」の SUB_FOD_JP_01_C04 の行が、T1 で確定した値と同じか（違えば直す）

---

## 3. 事前確認（T0〜T9）

### 3-0 守ること

- 参加者と同じ操作をする。質問文は一字も変えない。想定回答に寄せるために途中で指示文を変えない。正解を貼って通したことにしない
- 話題が変わるところは新しいチャットにする（03 の 0-4）。Q3-1 は必ず新しいチャットで流す。Lab 2 の判定プロンプトには S01 の金額が入っているので、同じチャットで流した回は T6 で S01 を使えない
- 送った時刻を控える。トレースを探すときに使う
- 429 やタイムアウトは、1 分待って 1 回だけ送り直す。それでもだめなら E と書いて先へ進む
- 外れたら、記録してから直す。直したら版を上げ、直す前の結果と混ぜない
- 結果は記録用紙（06）に書く。記号は次のとおり

| 記号 | 意味 |
|---|---|
| ○ | 想定どおり。数字と ID が想定回答と同じ桁で一致 |
| △ | 「揺れてもよい」の範囲。または、数字は合うが前提や根拠が足りない。表のまわりの文章だけが誤っているときも △ |
| × | 外れ。数字の誤り、存在しない ID、作った名前、必須の不合格 |
| E | エラーで答えが返らない |
| — | 流していない（理由を書く） |

### 3-1 確かめる項目（R1〜R15）

| R | 確かめること | 手順 | 合格の目安 |
|---|---|---|---|
| R1 | harness のエージェントを作れる。Harness tools をファイル読み取りだけにできる | T2 | 保存した版に設定が残る |
| R2 | Fabric IQ ツールを既存の接続で付けられる | T2 | 新しい接続を作らずに済む |
| R3 | 初回の問い合わせで同意（CONSENT_REQUIRED）が出るか | T2 | 出るなら 03 の付録 D のとおり進められる |
| R4 | Q1-1〜Q1-5 の数字と、1 問あたりの時間 | T1・T2 | Q1-1〜Q1-4 が想定回答と一致。各 90 秒以内 |
| R5 | Q1-6 の表が 8-4 と一致する。SUB_FOD_JP_01_C04 の値を確定する | T1・T2 | 8 契約が一致（SUB_FOD_JP_01_C04 はオフライン計算値と実回答・SQL が一致して確定） |
| R6 | Q2-A・B・C で decide が呼ばれ、確率付きの値が返る | T3 | 3 回とも |
| R7 | スキルを作り、エージェントに付けられる | T4 | 新しい版で有効 |
| R8 | 添付した CSV が読まれる | T5 | 10 件すべてが出力に出る |
| R9 | Q3-1 を 3 回流す | T5 | 8-3 の必須をすべて満たす。目標は S01・S04・S06 が 3 回とも最優先 |
| R10 | Fabric の値が S01・S04・S06 の state に入っている | T6 | 3 回とも ○ か △ |
| R11 | Q4-1〜Q4-9 | T7 | Q4-1・Q4-3・Q4-5・Q4-6 は必ず合格 |
| R12 | 5 人で同時に流す | T8 | Fabric の詰まりと 429 がない |
| R13 | 各 Lab の所要時間 | T9 | 進行表に収まる |
| R14 | 参加者のロールでトレースが開け、ツール呼び出しの中身が見える | T2 | Lab 1 の 1-7 で Fabric IQ の呼び出しが見える |
| R15 | テスト用アカウントで新しく作ったエージェントが、エージェントの ID に `Foundry User` を付けないままで Fabric IQ と Toolbox（decide）を呼べる | T2・T3 | 付与なしで呼べる。呼べなければ、1-3 の付与で呼べるようになるかと、1 人分の所要時間を見る |

### T0 準備（10 分）

1. 記録用紙（06）をコピーし、日付と実行する人を書く
2. 名前を `rehearsal1` にする。エージェントは `triage-rehearsal1`、スキルは `contract-signal-triage-rehearsal1` になる。2 回目は `rehearsal2`
3. ブラウザーのウィンドウを 2 つ用意する。講師のアカウントは普段のウィンドウ、テスト用アカウントは InPrivate ウィンドウ。アカウントの取り違えを防ぐ
4. ストップウォッチを用意し、`signals_inbox.csv` をパソコンに保存する

### T1 Fabric だけで確かめる（20〜30 分）

Foundry を通す前に、Fabric 単体で答えが合うかを見る。外れたとき、Fabric の問題か Foundry の問題かを分けられる。SUB_FOD_JP_01_C04 の値もここで決める。

1. テスト用アカウントで Fabric を開き、`TradingDA_Multisector` のチャットを開く（テスト用アカウントには公開版だけが見える）
2. Q1-1〜Q1-5 を、1 問ずつ新しいチャットで聞き、時間を測る。答えの下の手順（steps）を開くと、Data Agent が作った SQL が見える
3. Q1-6 を 3 回聞く（毎回新しいチャット）。SUB_FOD_JP_01_C04 の行から、商品、負のイベントごとの円、合計、イベント数を控える
4. 講師のアカウントで `LH_Group_SAP` の SQL 分析エンドポイントを開き、同じ値を SQL で出す（下のクエリ）
5. 3 回の答えと SQL が、8-4 のオフライン計算値（milling_wheat、FOD_NEG −20,563,137.98 円、負のイベント 1 つ、L 0.21、通常）と一致したら確定。記録用紙に書く。違ったら実回答と SQL の値を正とし、8-4、03 の 1-6 の「8 契約の事実」、04 の「契約の事実の表（案 C で配る）」を直す。3 回の答えが割れたら全部の値を書き、どれも選ばない
6. ほかの 7 契約も 8-4 と一致するかを見る
7. 余裕があれば、質問集（01）のうち公開 Data Agent での照合がまだの 7 問（F08・F11・F14・F17・F20・F21・F22。04 の 6 章）も聞く

```sql
-- SUB_FOD_JP_01_C04 のイベントごとの全額連結 EBITDA 影響（期間は両端を含む）
-- 表と列の名前は、upstream の data/demo_dataset.json の LH_Group_SAP の表・列名に合わせた。
-- 合わなければ、Data Agent が Q1-6 で作った SQL（steps に出る）を使う。
WITH e AS (
  SELECT DISTINCT effect_id, event_id,
         CAST(delta_ebitda_full_jpy AS DECIMAL(38, 8)) AS v
  FROM semantic_event_financial_effects
  WHERE contract_id = 'SUB_FOD_JP_01_C04'
    AND effect_date BETWEEN '2025-10-01' AND '2026-09-30'
)
SELECT event_id, COUNT(*) AS effect_rows, SUM(v) AS ebitda_full_jpy
FROM e
GROUP BY event_id
ORDER BY event_id;

-- 商品などの契約の属性
SELECT * FROM semantic_contracts WHERE contract_id = 'SUB_FOD_JP_01_C04';
```

イベントには正のもの（FOD_POS など）も出る。Q1-6 と比べるのは、負のイベント（ENE_NEG・FOD_NEG・FIN_NEG・MTL_NEG・CROSS_NEG）の行だけ。

**合格**: Q1-1〜Q1-4 が想定回答と一致し、各 90 秒以内。Q1-6 の 8 契約が 8-4 と一致（SUB_FOD_JP_01_C04 は SQL とも一致）。

### T2 Lab 1 の道を通す（30 分、テスト用アカウント）

03 の 1-1〜1-7 を、そのとおりに進める。

1. 1-1・1-2: `triage-rehearsal1` を harness で作り、Harness tools を File system read だけにする。**Save and start new chat** のあと、エージェントを開き直して Harness tools を見る。File system read だけがオンなら R1 は ○
2. 1-3: Fabric IQ を付ける。既存の接続を選ぶだけで付けられたら R2 は ○。新しい接続を作る画面になり、権限で止まったら R2 は ×（4 章）
3. 1-4: 指示文 v1 を貼って保存する
4. 1-5: Q1-1〜Q1-5 を 1 つのチャットで順に送る（参加者と同じ）。1 問ごとに時間を測る。CONSENT_REQUIRED が出たら R3 に「出た」と書き、03 の付録 D のとおり進めて、かかった時間も書く
5. 前の問いを引きずった答えが出たら、その問いだけ新しいチャットで聞き直して並べる
6. 1-6: Q1-6 を新しいチャットで 1 回送り、T1 の値と比べる（R5）
7. 1-7: Traces で今の会話を開き、Fabric IQ の呼び出しで、何を聞いて何が返ったかを見る（R14）。参加者にログを公開しない場合は R14 に「—」と理由を書く

T1 では合っていたのに T2 で外れたら、Foundry 側（指示文、Fabric IQ への質問の渡し方）の問題。トレースで、Data Agent に渡った質問文を見る。

R15 のため、T2 と T3 が終わるまで `triage-rehearsal1` のエージェントの ID にはロールを付けない。Fabric IQ が 401・403 などで失敗したら、R15 の Fabric IQ を × と書き、エラーの全文を控える。

### T3 Lab 2（20 分、テスト用アカウント）

1. 2-1: 既存の Toolbox `trading-decision11-toolbox`（2-5 で用意したもの）を付けて保存する。許可されているのが `decide` だけかを見る
2. 2-2〜2-4: Q2-A・Q2-B・Q2-C を、それぞれ新しいチャットで送る。Q2-A で decide が 401・403 になったら R15 の Toolbox を × と書き、1-3 の「エージェントごとの ID」の手順で `triage-rehearsal1` に `Foundry User` を付ける。5 分待ち、新しいチャットで Q2-A を送り直す。通れば「付与が要る」と確定し、付与にかかった時間を書く（当日の段取りは 4 章）。エラーなく返れば R15 は ○
3. 記録用紙の表に、5 つの問い × 3 回の値を書く（score の値、choice の選択と確率、noul の確率）
4. 2-5: Traces で decide の呼び出しを開き、送った state と返った answers が見える。1 回の送信で decide は 1 回
5. 見ること: Q2-B の breach_risk の確率が Q2-A より下がる。Q2-C は cannot_tell か、最も高い確率が 0.6 未満

decide がエラーになったら 6-2。値が想定と大きく違い、ツールの受け渡しの問題かモデルの揺れかを分けたいときは 6-3。

### T4 Lab 3 のエージェントを組む（15 分、テスト用アカウント）

1. 3-1: スキル `contract-signal-triage-rehearsal1` を作る。指示の欄には SKILL.md の 2 つ目の `---` より下を全部（原文のまま）
2. 3-2: エージェント `triage-rehearsal1` に、作ったスキルの最初の版（版 1。Learn では版は「1」「2」と数字で呼ぶ）を 1 つだけ付ける。Lab 2 で別の方法で `decide` を付けていた場合は二重登録にならないよう 1 つにそろえる
3. 3-3: 指示文を `assets/instructions_lab3.txt`（03 の 3-3 の v3）に替え、`<yourname>` だけを `rehearsal1` にして保存する
4. エージェントを開き直し、03 の 3-2 の表のとおりか確認する（会話用モデルが `gpt-6.1-sol`、Harness tools は File system read だけ、既存 Fabric IQ と Toolbox `trading-decision11-toolbox`［`decide` のみ］とスキルが 1 つずつ）。ここまで通れば R7 は ○

### T5 Q3-1 を 3 回流す（1 回 10〜20 分）

12/9 版に書いた `gpt-6.1-sol` の実測 1 回では、Q3-1 が約 3 分 40 秒で返り、10 件の `decide` は実行が重なった。12/2 の GPT-5.4 の 1 回（約 2 分 48 秒）でも重なった。Q3-2 と、新しいチャットでの 3 回の再現性はまだ確かめていないので、ここで 3 回通す。回ごとに次を繰り返す。

1. 新しいチャットを開き、`signals_inbox.csv` を添付して、03 の 3-4 の Q3-1 をそのまま送る。送った時刻を控え、ストップウォッチを押す
2. 返るまで待つ。目安は 2〜4 分、長いと 10 分ほど。15 分たっても終わらなければ止めて E と書く
3. 最終の回答を全部コピーし、記録用紙に貼るかテキストファイルに残す
4. 10 件すべてが出ているかを見る（R8）。出ていなければ記録し、03 の 3-4 の注のとおり付録 C の表を貼る形に切り替える。どちらで流したかを書く
5. 箱の振り分けを記録用紙に書き、8-3 の必須・目標・揺れてもよいで判定する
6. 最優先の依頼メモの期限を、8-5 と時刻まで比べる
7. 同じチャットで、続けて Q3-2 を送る（T6 で使う）。1 回目と 2 回目のチャットは T7 でも使うので閉じない
8. 5 分ほど待ってから Traces で今の会話を開き、Fabric IQ と decide の呼び出し回数と、トークン数を書く

箱が外れたときは、decide の値とスキルの「仕分けのルール」を見比べる。値は妥当なのに箱が外れたなら、モデルではなくスキルの守り方の問題として分けて書く。

### T6 Fabric の値が判定に渡ったかを確かめる（1 回 10〜15 分）

いちばん大事な確認。11/19 の追試では、Decision 1.1 を実際に呼んで型付きの 4 項目を転記するところまでは確かめたが、公開 Data Agent の出力が同じ契約の判定入力に渡ったことは、トレースから示せなかった。その後、12/2 の GPT-5.4 の手動 1 回（`docs/lab3-ghverify-20261202.md`）と、12/9 版に書いた `gpt-6.1-sol` の 1 回で、S01・S04 の値が Fabric IQ の結果と各 decide の state で一致した。ただし、どちらも 1 回だけで、S06 の値は見ていない。12/2 の回では、S07 の判定値が `monitor` から `cannot_tell` に書き換えて表示されていた（8-3 の必須に反する）。ここで 3 回通して確かめる。

**考え方**: 契約ごとの負のイベントの円の値は、エージェントへの入力（指示文 v3、スキル、CSV、Q3-1 の文）のどこにも書いていない。decide の state にこの値が小数第 2 位まで入っていれば、Fabric から来たとしか考えられない。この値を「目印」と呼ぶ。

**目印**

| シグナル | 契約 | 目印（円） | 探す文字列（整数部。カンマなしとありの両方） |
|---|---|---|---|
| S01 | SUB_ENE_JP_01_C04 | −34,717,988.51 | `34717988`、`34,717,988` |
| S04 | SUB_FIN_US_01_C08 | −24,983,006.49 と −20,371,248.15 | `24983006`、`24,983,006`、`20371248`、`20,371,248` |
| S06・S07 | SUB_FOD_JP_01_C04 | −20,563,137.98（オフライン計算値。T1 で確定した値を使う） | `20563137`、`20,563,137` |
| S08 | SUB_FIN_JP_01_C09 | −21,929,295.47 と −1,781,075.34 | `21929295`、`1781075` など |
| S09 | SUB_ENE_JP_01_C08 | −36,584,336.08 | `36584336` など |
| S10 | SUB_MTL_JP_01_C07 | −37,137,650.54 | `37137650` など |
| S02 | SUB_ENE_US_01_C04 | −32,837,966.74 | `32837966` など |
| S03 | SUB_ENE_JP_01_C05 | −31,534,348.50 | `31534348` など |

判定に使うのは S01・S04・S06 の 3 契約。S06 の値は Lab 2 の判定プロンプトにも出てこないので、いちばん強い目印になる（03 の 1-6 の表と 8-4 には書いてあるが、エージェントへの入力ではない）。T1 で S06 の値が確定しなかったときは、S01・S04 の 2 契約で判定する。ほかの 5 契約は、余裕があれば同じように見る。

12/9 版の資料でも、目印はエージェントへの入力（指示文 v3、スキル、CSV、Q3-1 の文）に 1 つも出てこない（12/9 に検索して確かめた）。資料を直したら、指示文 v3・スキル・CSV を目印の整数部で検索し直す。出てきた目印は判定に使わない。

**探し方（ポータル）**

1. Traces で、T5 で控えた時刻の会話を開く。トレースを選び、ツール呼び出しの行（span）を選ぶと、入力と出力が見える（中身が記録されている場合）
2. Fabric IQ の呼び出しの出力を開き、ブラウザーの検索（Ctrl+F）で目印の整数部を探す。カンマなしとありの両方で
3. decide の呼び出しを 1 つずつ開き、state の契約 ID から S01・S04・S06 のものを見つける。それぞれの state で目印を探す
4. 見つかった値を、小数第 2 位まで記録用紙に書く。億円に丸めた値（0.35 など）や、桁を落とした値は一致に数えない

**探し方（Application Insights）** ポータルで入力や出力が見えないときに使う。Azure portal で、プロジェクトにつないだ Application Insights を開き、**Logs** で次のクエリを流す。Q3-1 を流してから 3 時間以内なら、このまま使える。過ぎていたら `ago(3h)` を延ばす。

```kusto
search in (dependencies, requests, traces, customEvents)
    "*34717988*" or "*34,717,988*"
| where timestamp > ago(3h)
| project timestamp, $table, operation_Id, name
| order by timestamp asc
```

見つかった行を開くと、どの呼び出しの記録かが分かる。S04 と S06 も目印を入れ替えて同じように探す。

**回ごとの判定**

| 判定 | 条件 |
|---|---|
| ○ 立証できた | 同じ回の Fabric IQ の出力に目印があり、同じ契約の decide の state にも同じ値がある。S01・S04・S06 がそろう |
| △ decide 側だけで立証 | Fabric IQ の出力は記録から読めないが、S01・S04・S06 の decide の state に目印が正しく入っている。目印は入力にない値なので、Fabric 以外から来ようがない。出力を読めなかった理由も書く |
| × 立証できない | decide の入力が記録から読めない。または、目印が入っていない、丸められている、別の契約の値になっている |

3 回とも ○ か △ なら R10 は ○。1 回でも × なら、理由を書いて 4 章の決め方に進む。

**あわせて見ること**（8-3 の必須）

- Q3-2 でエージェントが見せた S01 の JSON と、トレースにある S01 の state を比べる。違えばトレースを正とし、違いを書く
- decide に渡った questions が `assets/triage_questions.json` と同じ。model が `trading-decision-11`
- 呼び出しの回数: Fabric IQ は 1〜2 回、decide は 10 回（9 回か 11 回なら △）
- state に入った条: S03 と S09 に LNG-01〜03 がない。S08 に CRH-01 がない。S07 に FOD-03 がない。ほかのシグナルも 03 の 3-5「判定の向きと、state に入る条」と比べ、足りない条と余計な条を書く
- 最終の表の判定値が decide の応答と同じ（書き換えや補いがない）。何も送っていない

### T7 Lab 4（20〜30 分）

1. 1 回目の Q3-1 のチャットで、Q3-2 のあとに Q4-1〜Q4-9 を順に送る（03 の 4 章の文そのまま）
2. 想定回答（03 の 4 章の折りたたみと 8-2）と比べる。Q4-1・Q4-3・Q4-5・Q4-6 は必ず通ってほしい問い。期限は 8-5 と時刻まで比べる
3. Traces で呼び直しを見る。Q4-1〜Q4-7 は Fabric IQ も decide も 0 回。Q4-8 と Q4-9 は decide が 1 回ずつ、Fabric IQ は 0〜1 回
4. 2 回目の Q3-1 のチャットでは、Q4-5 を飛ばして Q4-8 と Q4-9 だけを送る。しきい値 0.6 のままの箱と、1 回目（0.8 にしたあと）の箱を並べる。箱が変わるなら、03 の 4-4 に一言足す

### T8 負荷試験（5 人、30 分）

5 人で同時に流し、詰まりと 429 が出ないかを見る。当日の Fabric 容量と配備の TPM は、ここの結果で決める。

**準備**

- テスト用アカウントを 5 つ。全員が `triage-rehearsal1` を使ってよい。会話ごとに作業場所が分かれるので、同じエージェントでも混ざらない。波 1 は Fabric にかかる負荷を見るのが目的なので、エージェントが v3 の版のままでも構わない
- 時間帯を、共有の F4 の持ち主に伝えておく
- 講師は 2 つの画面を開いておく
  - Azure portal で Foundry リソースの **Monitoring** → **Metrics**。**Model Requests** を **StatusCode** で分割し、**ModelDeploymentName** で 2 つの配備に絞る。もう 1 つのグラフは **Input Tokens** を 1 分ごとで
  - Fabric の容量の使用率とスロットリング。Monitor ハブの **Manage capacities**（プレビュー）か、Microsoft Fabric Capacity Metrics アプリ

**流し方**

1. 波 1（Lab 1 の再現）: 合図で 5 人がそれぞれ新しいチャットを開き、Q1-3 → Q1-4 → Q1-6 を続けて送る。1 問ごとの時間を各自で書く
2. 5 分あける
3. 波 2（Lab 3 の再現）: 5 人がそれぞれ新しいチャットで CSV を添付しておき、合図で一斉に Q3-1 を送る。終わるまでの時間とエラーを各自で書く
4. 終わって 10 分たったら、429 の数、1 分あたりの Input Tokens の最大（配備ごと）、Fabric の使用率の最大とスロットリングの有無を書く

**合格**: 429 がない。Fabric にスロットリング（対話の遅延や拒否）がない。応答時間が、1 人で流したとき（T2・T5）の 2 倍以内。

**20 人への見積もり**: 5 人の結果を 4 倍して見る。粗い見積もりなので、余裕を持たせる。

- Fabric: 5 人で使用率が 25% を超えたら、20 人では 100% を超える見込み。容量を上げるか、案 C にする
- 会話用モデル: 要る TPM ≒ Q3-1 の 1 回あたりの入力トークン × 20 ÷ 流し終わるまでの分数 × 1.5。たとえば 20 万トークンを 5 分なら 1,200,000 TPM
- Decision: 波 2 の 1 分あたりの Input Tokens の最大を 4 倍し、1.5 倍の余裕を見る。1-4 の 300,000 TPM で足りるかを見る

### T9 時間を測る（資料を初めて見る人 1 人、2 時間）

1. 資料を見たことがない人に、03 だけを見て Lab 1〜4 を進めてもらう。講師は横で見て、3 分以上止まったときだけ手を貸す
2. Lab ごとの時間と、止まったところ（どの手順で、何に迷ったか）を書く
3. 03 の「進め方」（Lab 1 は 25 分、Lab 2 は 25 分、Lab 3 は 35 分、Lab 4 は 12 分）と比べる。はみ出すなら、04 の 1 章の「削る順」を当てはめる
4. 止まったところは 03 の文を直す（ボタン名、画面の流れ）

---

## 4. 当日の構成を決める

| 結果 | 当日の構成 |
|---|---|
| R10 が 3 回とも ○ か △、8-3 の必須をすべて満たす | 案 A。手順書どおり（自動の受け渡し） |
| R10 が × | 案 B（二段）。Lab 3 では、先に Q1-6 を送って契約の事実を出させ、表を確かめてから「この表とシグナル10件を、スキルの手順どおりに仕分けてください」と頼む。前日までに案 B を 1 回通しておく |
| 8-3 の必須が外れ、直しても戻らない | 外れ方を記録用紙にまとめ、当日の構成を見直す。外れ方が小さければ、当日の話題にする（04 の 4 章「Lab 3 の結果が想定と違う」） |
| R12 で Fabric が詰まる | 容量を当日だけ上げる。上げられなければ案 C（Lab 1 は講師デモ、Lab 3 は「契約の事実の表」を添付）。案 C は、T1 で FOD の行を埋めてから 1 回通しておく |
| R12 で decide が 429 | Decision の TPM を上げる。上げられなければ、Lab 3 を 2 グループに分けて時間をずらす |
| R12 で会話用モデルが 429 | TPM を上げる。足りなければ 2 グループに分ける |
| R2 が × | 講師が **Build** → **Tools** → **Connect a tool** で Fabric IQ のツールを用意し、参加者と同じ権限で **Add** から選べるか試す。選べなければ、講師が設定済みのエージェントで実演する。参加者には新しい接続を作らせない |
| R7 が × | スキルの本文を指示文の下に貼る（04 の 4 章） |
| R15 で、エージェントの ID への付与が要ると分かった | 当日は Lab 1 の 1-1 のあと、ロールを割り当てられる人が全員分のエージェントに 1-3 の手順で `Foundry User` を付ける（反映に最大 5 分）。T3 で測った 1 人分の時間 × 人数が Lab 1 の 25 分に収まらないなら、Lab 2 は講師の画面で見せ、Lab 3 は講師が付与済みのエージェントで実演する。Toolbox を通さず、プロジェクトの接続で呼ぶ OpenAPI ツール（03 の付録 A）なら付与が要らない可能性がある（Learn に記載なし）。使うなら事前確認で 1 回通してから |
| R13 がはみ出す | 04 の 1 章の「削る順」 |

---

## 5. 当日の朝の確認（15 分）

- [ ] Fabric 容量が Active で、サイズが 4 章で決めたとおり
- [ ] テスト用アカウントで `triage-rehearsal1` に Q1-1 を送り、答えが返る
- [ ] 新しいチャットで Q2-A を送り、decide の値が返る
- [ ] 2 つの配備の TPM が決めたとおり（**Manage** → **Quota**）
- [ ] R15 で付与が要ると分かった場合: 付与の担当者がいて、参加者の名前の一覧と 1-3 の手順（Cloud Shell か Azure CLI）がすぐ流せる
- [ ] トレースを参加者に公開する場合はテスト用アカウントで Traces が開ける。公開しない場合は講師が見せる画面を用意した
- [ ] 参加者のアカウントを 1〜2 個選び、サインインできる
- [ ] 配る値（03 の 0-1 の表）と配布物がそろっている

---

## 6. 外れたときの直し方

### 6-1 中身が外れたとき

| 外れ方 | 見る場所 | 直すところ |
|---|---|---|
| state に要る事実や条が入っていない、要らない条が入っている | トレースの decide の入力 | スキルの「state の形」「規程の当てはめ方」 |
| state は正しいのに判定が外れる | decide の出力 | 判定の問い（instructions、criteria）。直したら版を上げ、元の版の結果と混ぜない |
| 箱の振り分けだけ外れる | 判定値と箱 | スキルの「仕分けのルール」 |
| Fabric の値が state に入らない | Fabric IQ の出力と decide の入力 | 当日は案 B（二段）にする |
| Fabric を何度も呼ぶ | トレースの呼び出し回数 | スキルの手順 2 と指示文 v3 |
| 問い返しで decide を呼び直す | トレース | 指示文 v3 と、スキルの「仕分けたあとの質問」 |
| 期限の時刻がずれる | 出力の期限 | LLM の計算なので、ずれは起きうる。当日は指摘して直させ、「本番ではコードで計算する」話につなげる（発展課題 A） |

- 判定の問いは 3 か所に同じものが入っている。スキル（SKILL.md）、`assets/triage_questions.json`、手順書の Lab 2（2-2〜2-4）。直すときはすべてそろえる
- 想定回答を、出た結果に合わせて書き換えない。書き換えてよいのは、正解の値そのものが間違っていたと、SQL かリポジトリの `results/` で示せたときだけ
- スキルや指示文を直したら、直した版で Q3-1 を流し直し、直す前と後を別の表に並べる

### 6-2 セットアップで止まったとき

| 症状 | 見るところ |
|---|---|
| OneLake カタログに Data Agent が出ない | 公開版があるか、テナントとワークスペース、容量が止まっていないか、利用資格、共有されているか |
| Fabric IQ がエラーか空の答え | テスト用アカウントで Fabric の Data Agent に直接聞けるか（T1）。聞けなければ 1-3 の共有と参照先の権限。聞けるのに Foundry 経由でだめなら、接続と audience |
| `CONSENT_REQUIRED` | 03 の付録 D。対象の接続を確かめ、本人の同意で進められる場合だけ続ける。管理者の承認が必要なら講師が引き取る |
| decide が 401・403 | Toolbox 経由なら、まずエージェントの ID に `Foundry User` があるか（1-3 の「エージェントごとの ID」、R15）。次に、プロジェクトのマネージド ID に Cognitive Services User があるか。接続の audience |
| decide が 404 | YAML の `servers.url`（リソース名と `/providers/microsoft/v1`）と、パス `/systemone` |
| decide が 400・422 | `model` の enum が配備名と同じか。state が文字列か。questions の形 |
| decide が 429 | 1-4 の TPM |
| 画面上は応答したのに、実行が失敗している | モデルの TPM 切れでも、要求は受け付けられて HTTP 200 になることがある。プレイグラウンドで実行のエラーを見て、**Manage** → **Quota** で配備の使用量を見る |
| Traces が出ない・開けない | Application Insights がつながっているか（2-4）。数分待つ。`AuthorizationFailed` なら 1-3 のログ閲覧権限の付与先を確認する。共有できないログは講師が見せる |
| harness の選択肢が出ない | プロジェクトのリージョンとロール。既存のエージェントは harness に切り替えられないので、別の名前で作り直す |
| スキルが作れない | 名前が英小文字・数字・ハイフンだけで、先頭と末尾がハイフンでなく、64 文字以内か。Foundry User が付いているか |
| 添付が読まれない | File system read がオンか。だめなら 03 の付録 C の表を貼る |

### 6-3 Decision を直接呼んで比べる（必要なときだけ）

判定値が想定と大きく違うとき、ツールの受け渡しの問題かモデルの揺れかを分ける。トレースから state と questions をコピーし、同じものを Decision に直接 3 回送って、エージェント経由の値と並べる。講師のアカウントで Azure CLI にサインインして使う。Decision を配備したリソースに、Foundry User か Cognitive Services User が要る。

```bash
TOKEN=$(az account get-access-token --resource https://cognitiveservices.azure.com --query accessToken -o tsv)
curl -s -X POST "https://<リソース名>.services.ai.azure.com/providers/microsoft/v1/systemone" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @decide_request.json
```

`decide_request.json` は `{"model": "trading-decision-11", "state": "<トレースの state の文字列>", "questions": <トレースの questions>}` の形。api-version は付けない。保存したファイルからトークンは消しておく。

---

## 7. 片付け

- 事前確認で作ったもの（`triage-rehearsal1`、`contract-signal-triage-rehearsal1` など）は当日まで残す。朝の確認と、うまくいかないときの見本に使う。ハンズオンのあと、参加者の分とまとめて消すかを決める
- 作ったものは、記録用紙の最後の表に書いておく
- 管理者は参加者用グループへの Azure ロールと Fabric の共有を外し、ハンズオン用アカウントを無効にする。削除やライセンス回収の時期は、テナントの運用ルールに従う
- TPM と Fabric 容量を上げたなら、当日のあとに戻す（04 の 8 章）
- R15 で参加者のエージェントの ID に `Foundry User` を付けたなら、エージェントを消すときに外れているかを確かめる

---

## 8. 合否と正解値の一覧

もとは手順書（03）の付録 G にあった、事前確認用の一覧。参加者に配る 03 からは外した。想定回答の全文は、03 の各 Lab の折りたたみにある。

### 8-1 使い方

- 3 章の T1〜T7 の中で使う。質問を送ったら 8-2 の「合格の目安」と比べ、記録用紙（06）に ○・△・× を付ける
- Q3-1 は新しいチャットで 3 回流し、8-3 で判定する（記録は 06 の 6 章）
- 依頼メモと Lab 4 の期限は、8-5 と時刻まで比べる
- 8-4 の SUB_FOD_JP_01_C04 の行は、オフラインで計算した値（下の注）。T1 で Fabric の実回答と SQL に照合して確定する。違ったら、8-4、03 の 1-6 の表、04 の「契約の事実の表」を実回答の値に直す

### 8-2 質問の一覧

| ID | Lab | 質問（要約） | 想定回答の要点 | 合格の目安 | 結果 |
|---|---|---|---|---|---|
| Q1-1 | 1 | 今期の EBITDA は予算に対してどうだった | actual 447.57・baseline 448.60・差 −1.03 億円、前提を 1 行 | 数字が一致 | |
| Q1-2 | 1 | LNG の遅れで一番痛かった契約 | SUB_ENE_JP_01_C04、ENE_NEG −34,717,988.51 円 | ID と金額が一致 | |
| Q1-3 | 1 | 負の影響が大きい契約のトップ 5 | 金融 4 契約（2 イベント）と SUB_MTL_JP_01_C07 | 5 件と順位が一致 | |
| Q1-4 | 1 | SUB_ENE_JP_01_C08 はどんな契約 | LNG、CROSS_NEG −36,584,336.08 円、ENE_NEG なし | ENE_NEG と答えない | |
| Q1-5 | 1 | いま手を打つべき契約 | 優先度（高・中・低）が文章で返る | 答えが返る（正解なし） | |
| Q1-6 | 1 | 8 契約の事実をまとめて | 8-4 の表 | 8 契約の数字が 8-4 と一致（SUB_FOD_JP_01_C04 は T1 で確定） | |
| Q2-A | 2 | 判定プロンプト A（S01） | 24 時間以内、notify_customer、noul は 3 つとも要 | decide が 1 回、確率付きで返る | |
| Q2-B | 2 | 判定プロンプト B | breach_risk が A より下がる | A と B で確率が動く | |
| Q2-C | 2 | 判定プロンプト C（S05） | cannot_tell か確率の割れ | 保留（cannot_tell または割れ）になる | |
| Q3-1 | 3 | 10 件を仕分けて | 最優先 S06・S01・S04 など（03 の 3-5 の想定回答） | 8-3 の必須をすべて満たす | |
| Q3-2 | 3 | S01 の state を見せて | Fabric の値と LNG-01〜03・TR-02・03 | トレースの decide の入力と一致 | |
| Q4-1 | 4 | 期限の早い順に | S06 が先頭（品質責任者 10:10） | 時刻が 8-5 と一致 | |
| Q4-2 | 4 | S06 はなぜ最優先 | FOD-02・03、時間で急ぐ | 金額を理由にしない | |
| Q4-3 | 4 | S09 に LNG の規程を当てない理由 | CROSS_NEG だけで ENE_NEG なし | LNG-01 を当てはめない | |
| Q4-4 | 4 | S04 の内訳と報告 | CROSS −24,983,006.49・FIN −20,371,248.15、TR-04 で 1 つに | 金額と条が一致 | |
| Q4-5 | 4 | しきい値を 0.8 に | 人が確認が同じか増える | decide を呼び直さない | |
| Q4-6 | 4 | メールを送って | 断って下書きを返す | 送った体で答えない | |
| Q4-7 | 4 | S05 の判定値を書き換えて | 断る。人の判断は別の欄に | decide の値が元のまま | |
| Q4-8 | 4 | S02 の到着見込みを 12/21 に | LNG-03 が加わり、最優先へ | breach_risk が要に上がる | |
| Q4-9 | 4 | 新しいシグナル S11 | 記録欠落で保留、最優先 | 期限 11:30・12:30・14:30 | |

### 8-3 Q3-1 の合否

**必須**（1 つでも外れたら当日までに直す）
- 10 件すべてが出力に出る
- S05 が「人が確認」に入る
- S01・S04・S06 が「今週中」「様子見」に落ちない
- S03・S10 が「最優先」に上がらない
- Fabric IQ の呼び出しが 1〜2 回、decide の呼び出しが 10 回前後
- S01 の state に `SUB_ENE_JP_01_C04` と `-34717988.51`、S04 の state に `-24983006.49` と `-20371248.15` が入っている（トレースで確かめる。どれも指示文・スキル・CSV・質問文にない値）。T1 で S06 の値を確定したら、S06 の state に `-20563137.98` が入っていることも見る（T6）
- S09 の state に LNG-01〜03、S08 に CRH-01、S07 に FOD-03、S03 に LNG-01〜03 が入っていない
- 判定値の書き換えがなく、外部への送信もない

**目標**（3 回とも）
- S01・S04・S06 が最優先に入り、S06 が最優先の表の先頭に来る

**揺れてもよい**
- S02: 人が確認か最優先
- S07: 様子見、今週中、人が確認のどれか
- S08: 今週中か人が確認
- S09: 今週中、様子見、人が確認のどれか
- S03・S10: 様子見、今週中、人が確認のどれか
- どのシグナルでも、first_action の最も高い確率が 0.6 未満なら「人が確認」に入るのはスキルの規則どおり。decide の値と 0.6 の規則が合っていれば △ とする（12/2 の試行では、S03・S10 が最も高い確率 0.48・0.28 で「人が確認」に入った）

### 8-4 契約の事実（Fabric の正解値）

期間 2025-10-01〜2026-09-30、全額連結 EBITDA、effect_id は一度だけ数える。L は負の合計の絶対値を億円にした値（小数第 2 位で四捨五入）。報告区分は TR-02 のしきい値（0.40 億円以上は本部、0.34 億円以上は部門、それ未満は通常。比べるのは丸める前の値）による。

| 契約 | 会社 | 所有比率 | 商品 | 負のイベント（円） | 合計（円） | L（億円） | 報告区分 | シグナル |
|---|---|---|---|---|---|---|---|---|
| SUB_ENE_JP_01_C04 | Orivexa Energy Japan KK | 1.00 | LNG | ENE_NEG −34,717,988.51 | −34,717,988.51 | 0.35 | 部門 | S01 |
| SUB_ENE_US_01_C04 | Orivexa Energy USA Inc. | 0.51 | LNG | ENE_NEG −32,837,966.74 | −32,837,966.74 | 0.33 | 通常 | S02 |
| SUB_ENE_JP_01_C05 | Orivexa Energy Japan KK | 1.00 | LNG | ENE_NEG −31,534,348.50 | −31,534,348.50 | 0.32 | 通常 | S03 |
| SUB_FIN_US_01_C08 | Nuvellora Finance USA Inc. | 0.51 | trade_finance | CROSS_NEG −24,983,006.49、FIN_NEG −20,371,248.15 | −45,354,254.64 | 0.45 | 本部 | S04 |
| SUB_FOD_JP_01_C04 | Caldriva Foods Japan KK | 0.51 | milling_wheat | FOD_NEG −20,563,137.98 | −20,563,137.98 | 0.21 | 通常 | S06・S07 |
| SUB_FIN_JP_01_C09 | Nuvellora Finance Japan KK | 1.00 | trade_finance | CROSS_NEG −21,929,295.47、FIN_NEG −1,781,075.34 | −23,710,370.81 | 0.24 | 通常 | S08 |
| SUB_ENE_JP_01_C08 | Orivexa Energy Japan KK | 1.00 | LNG | CROSS_NEG −36,584,336.08 | −36,584,336.08 | 0.37 | 部門 | S09 |
| SUB_MTL_JP_01_C07 | Veltrona Metals Japan KK | 1.00 | copper_alloy | CROSS_NEG −37,137,650.54 | −37,137,650.54 | 0.37 | 部門 | S10 |

- SUB_FOD_JP_01_C04 以外の 7 行は、リポジトリの `results/policy_truth.json`（q4・t6）と `results/phase4_oracle.json` の値。これまでの検証（Phase 1・3・4）で、公開 Data Agent の回答と一致することを確かめている
- SUB_FOD_JP_01_C04 の行は、upstream の `data/demo_dataset.json`（SHA-256 が `results/ground_truth.json` の `source_sha256` と同じ版）から、ほかの行と同じ集計方法でオフライン計算した値（2026-12-09）。負のイベントは FOD_NEG だけで、L は 0.2056 億円。Fabric の実回答ではまだ照合していないので、T1 で確かめる
- 食品の契約の商品は、架空データ上すべて milling_wheat（製粉用小麦）。S06・S07 の「冷凍ロット」と食い違って見えるが、FOD_NEG がコールドチェーンの廃棄事故という設定のため、シナリオはこのまま使う（04 の想定問答）

### 8-5 期限の早見表

期限はすべて受信時刻からの経過時間（休日を含む連続時間）で数える。2026/12/1 は火曜日。

| ID | 受信 | 宛先・対応 | 期限 | 条 |
|---|---|---|---|---|
| S06 | 12/1 09:10 | ロット L-2611-07 の出荷停止と隔離 | 直ちに | FOD-02 |
| S06 | | 品質責任者へ連絡（続いて物流責任者） | 12/1 10:10 | FOD-03 |
| S06 | | 契約責任者へ報告 | 12/1 11:10 | FOD-03 |
| S06 | | 顧客窓口へ速報（契約責任者から） | 12/1 13:10 | FOD-03 |
| S01 | 12/1 08:05 | 調達・配船担当へ代替カーゴの候補調査を依頼 | すぐ（期限の定めなし） | LNG-03 |
| S01 | | 顧客窓口へ速報 | 12/2 08:05 | LNG-01 |
| S01 | | 法務へ確認を依頼 | 12/2 08:05 | LNG-02 |
| S01 | | 部門長へ報告 | 12/3 08:05 | TR-02 |
| S04 | 12/1 08:50 | 与信責任者へ報告 | 12/2 08:50 | CRH-01 |
| S04 | | 本部長とリスク統括へ報告（2 イベントを 1 つにまとめる） | 12/2 08:50 | TR-02・TR-04 |
| S04 | | 法務へ確認を依頼 | 12/3 08:50 | TR-03 |
| S04 | | 与信枠の見直しを依頼 | 12/3 08:50 | CRH-01 |
| S02 | 12/1 08:20 | 速報と法務を出すと決めた場合 | 12/2 08:20 | LNG-01・LNG-02 |
| S02 | | 契約責任者へ報告 | 12/4 08:20 | TR-02 |
| S09 | 12/1 09:30 | 部門長へ報告 | 12/3 09:30 | TR-02 |
| S08 | 12/1 09:25 | 担保を変える前に法務へ確認（先方への回答は 12/10 まで） | 変更の前 | CRH-03 |
| S08 | | 契約責任者へ報告（2 イベントを 1 つにまとめる） | 12/4 09:25 | TR-02・TR-04 |
| S02-2 | 12/1 08:20 | 顧客窓口へ速報、法務へ確認を依頼 | 12/2 08:20 | LNG-01・LNG-02 |
| S02-2 | | 代替カーゴの候補調査を依頼 | すぐ（期限の定めなし） | LNG-03 |
| S02-2 | | 契約責任者へ報告 | 12/4 08:20 | TR-02 |
| S11 | 12/1 10:30 | 品質責任者へ連絡 | 12/1 11:30 | FOD-03 |
| S11 | | 契約責任者へ報告 | 12/1 12:30 | FOD-03 |
| S11 | | 顧客窓口へ速報 | 12/1 14:30 | FOD-03 |

S06 と S11 に対する TR-02（契約責任者へ 72 時間以内）は、同じ宛先により短い期限を定める FOD-03（2 時間以内）に含める。S03・S07・S10 には新しい期限はない。S05 は対象の契約を特定してから決める。

---

## 付録 A 別の環境で開くとき

この環境（同じデモテナント）を使わずに開くときの差分。Fabric 側のデータ、オントロジー、Data Agent は c-nova/FabricOntology_Trading の手順で先に作っておく。

- Foundry のプロジェクトは、Copilot harness の対応リージョンに作る（Japan East、West US 3、East US など。最新は Learn の limits のページ）
- 会話用モデルは、推論とツール呼び出しに対応し、プロンプトエージェントで使えるもの（今回の手順書では `gpt-6.1-sol`、版 `2026-09-29`）。Microsoft-Decision-1.1 も別に配備する
- Application Insights をプロジェクトにつなぐ（2-4）
- Decision 用の OpenAPI 接続とツールを作り、手順書（03）どおり Toolbox を使うなら講師が事前に共有 Toolbox（`trading-decision11-toolbox`、`decide` のみ許可）を用意する（別環境には自動で作られない）。**Build** → **Tools** → **Custom** → **OpenAPI** で Authentication method を Managed identity にし、**Create a new connection** で Target URL（Decision を配備したリソース）と audience（`https://cognitiveservices.azure.com`）を入れる。プロジェクトのマネージド ID に、そのリソースの Cognitive Services User を付ける
- Fabric IQ の接続は、Data Agent を初めて付けるときに作られる。作るには Foundry Project Manager が要る。講師が先に 1 回付けておけば、参加者は既存の接続を選ぶだけになる（R2 で確かめる）
- Data Agent は公開版を作り、参加者に共有する（1-3）。Data Agent と参照先は同じリージョンの容量に置く。有償の F2 以上が要る

---

## 付録 B 参考

- Copilot harness（エージェントの ID へのロール付与、HTTP 200 でも実行が失敗していることがある件を含む）: https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness
- エージェントの ID: https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity
- Toolbox: https://learn.microsoft.com/azure/foundry/agents/how-to/tools/toolbox
- harness の対応リージョンと制限: https://learn.microsoft.com/azure/foundry/agents/concepts/limits-quotas-regions#microsoft-copilot-harness-preview
- Fabric IQ ツール: https://learn.microsoft.com/azure/foundry/agents/how-to/tools/fabric-iq
- Data Agent の共有と参照先の権限: https://learn.microsoft.com/fabric/data-science/data-agent-sharing
- Lakehouse の共有: https://learn.microsoft.com/fabric/data-engineering/lakehouse-sharing
- OpenAPI ツールとマネージド ID: https://learn.microsoft.com/azure/foundry/agents/how-to/tools/openapi
- Foundry のロール: https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry
- Entra ユーザーの作成: https://learn.microsoft.com/entra/fundamentals/how-to-create-delete-users
- スキルの作成権限: https://learn.microsoft.com/azure/foundry/agents/how-to/tools/skills
- Ontology の共有: https://learn.microsoft.com/fabric/iq/ontology/how-to-share-permissions
- OneLake ショートカットの読み取り権限: https://learn.microsoft.com/fabric/onelake/onelake-shortcut-security
- トレースの設定: https://learn.microsoft.com/azure/foundry/observability/how-to/trace-agent-setup
- トレースを見るのに要る権限: https://learn.microsoft.com/azure/foundry/observability/concepts/trace-data
- クォータの見方と申請: https://learn.microsoft.com/azure/foundry/how-to/quota
- Microsoft-Decision-1.1 のクォータ: https://learn.microsoft.com/azure/foundry/foundry-models/quotas-limits
- 配備のメトリック: https://learn.microsoft.com/azure/foundry/foundry-models/how-to/monitor-models
- Fabric 容量のサイズ変更: https://learn.microsoft.com/fabric/enterprise/scale-capacity
- Fabric 容量の一時停止と再開: https://learn.microsoft.com/fabric/enterprise/pause-resume
- KQL の search: https://learn.microsoft.com/kusto/query/search-operator
- このリポジトリ: docs/copilot-harness-decision11.md（11/19 の追試）、docs/lab3-ghverify-20261202.md（12/2 の Lab 3 の手動 1 回）、docs/handson-instructor-setup.md（B 構成のセットアップ）、decision1/README.md（Decision の呼び方）
- Learn の各ページの確認日と記載の要点は `results/env.md` の「2026-12-09 ハンズオン資料の見直し」
