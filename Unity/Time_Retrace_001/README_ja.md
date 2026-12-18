# Retrace Lite - 時間の巻き戻し

ゲームの時間を巻き戻せます。戻したい物に `RetraceObject` を付けて `RetraceManager.Instance.StartRewind()` を呼ぶだけです。位置・回転、Rigidbody と Rigidbody2D の速度、Animator、音、パーティクルを、物理のステップの直後に毎回記録し、なめらかに戻します。巻き戻しを止めると、すべての物がその瞬間の状態（位置・回転・速度）を正確に取り戻し、そこから物理が自然に続きます（飛び出したり、勢いが消えたりしません）。無料で、ビルドにも制限はありません。

---

## 特徴

- **部品を1つ付けるだけ** - 戻したい物に `RetraceObject`。場面に `RetraceManager` が無ければ初期設定で作られます。Update のコードも登録も要りません
- **場面全体も、1つの物だけも戻せる** - 押している間に好きな速さで戻す、数秒だけ一気に戻す、時刻を見て選んでから戻す（プレビュー）、名前を付けた時刻（しおり）へ戻す、1つの物だけを戻してほかは動かし続ける
- **戻した後も物理が正しく続く** - Rigidbody・Rigidbody2D の位置・回転・速度・角速度・Kinematic・眠りを戻すので、戻した状態からそのまま物理が続きます。巻き戻しでトリガー・衝突の通知が二重に来ません
- **Transform 以外も記録** - Animator（ステート・遷移・レイヤーの重み・パラメータ）、AudioSource（巻き戻し中は音が逆再生）、ParticleSystem、SetActive
- **使える量の制限** - ゲームの決まりとして、巻き戻しを秒数（時間で回復）や回数で制限できます（任意）
- **軽い** - 記録は間引くので、動かない物の記録はほとんど増えません。メモリは記録が溜まるのに合わせて取り、記録・巻き戻しで毎フレームのゴミ（GC）を出しません。Play の前に RetraceManager の Inspector にメモリの見積もりが出ます
- **イベント** - 巻き戻しの開始・終了、一番古い記録に着いた、使える量が尽きた、を C# のイベントと UnityEvent で

リプレイ、キルカム、ゴースト、ファイルへの保存、自分の値の記録などは **Retrace Pro** にあります（最後の「Retrace Pro」）。

---

## 動作環境

| 項目 | 内容 |
|------|------|
| Unity のバージョン | Unity 2022.3 LTS / Unity 6.3 LTS |
| レンダーパイプライン | Built-in Render Pipeline・URP・HDRP（確認済み: Unity 2022.3 と 6.3 のそれぞれで Built-in／URP／HDRP）。記録と巻き戻しはパイプラインに依存しません。同梱のデモの場面は URP 用です（Built-in・HDRP ではマテリアルがピンクになりますが、デモは動きます） |
| パッケージ | 製品（Runtime・Editor フォルダ）に追加のパッケージは要りません。デモの場面は Input System と uGUI が要り、2D のデモは Physics 2D のモジュールも要ります。Input System の無いプロジェクトではデモのスクリプトはコンパイルされません（製品は動きます） |
| 物理 | 3D（Rigidbody）と 2D（Rigidbody2D） |
| 入力 | 製品は入力を読みません。入力を使うのはデモだけで、Input System です |
| スクリプトバックエンド | Mono・IL2CPP（Windows、Managed Stripping High。link.xml などの設定は要りません） |

---

## 使い方

### セットアップ（部品を1つ付けるだけ）

1. 戻したい物を選び、**Tools > LogicDevSupport > Retrace > Add Retrace Object (Selection and Children)** を選びます（Hierarchy の右クリックの LogicDevSupport > Retrace にもあります）。選んだ物と子のすべてに **RetraceObject** が付き、Rigidbody・Animator・AudioSource・ParticleSystem のチェックは、その物が持っているかどうかに合わせて設定されます。ほかの物をまとめるだけの物（Transform だけ）は飛ばします。Add Component > LogicDevSupport > Retrace > Retrace Object からも付けられます
2. 設定を変えたいときは、場面に **RetraceManager** を付けます（Add Component > LogicDevSupport > Retrace > Retrace Manager）。無ければ最初の RetraceObject が初期設定（10秒・毎秒30回）で作ります
3. ゲームから API を呼びます（下）。記録は自動で始まります

どの設定も初期値のままで動きます。RetraceObject のチェックは物が動き始めるときに読みます（後から変えても効きません）。

### 場面全体を戻す

```csharp
using LogicDev.Retrace;
using UnityEngine;
using UnityEngine.InputSystem;

public class RewindOnKey : MonoBehaviour
{
    void Update()
    {
        var keyboard = Keyboard.current;
        if (keyboard == null) return;
        var retrace = RetraceManager.Instance;
        // 1 = 1秒に記録の1秒ぶん戻る
        if (keyboard.rKey.wasPressedThisFrame) retrace.StartRewind();
        // 戻った時刻から物理が続く
        if (keyboard.rKey.wasReleasedThisFrame) retrace.StopRewind();
    }
}
```

- `StartRewind(speed)` は `StopRewind()` まで戻し続けます。戻している途中にもう一度呼ぶと速さだけが変わります。一番古い記録に着くとそこで待ちます（`HistoryExhausted` が1回）
- `RewindBy(seconds)` はその場で指定の秒数だけ戻ります
- `BeginPreview()` で場面を止め、`PreviewTime`（`PreviewOldestTime` から `CurrentTime` まで）を動かすとその時刻の姿が見えます。`ConfirmPreview()` でその時刻へ戻り、`CancelPreview()` で今に戻ります
- `SetBookmark(name)` で今の時刻に名前を付け、`RewindToBookmark(name)` でその状態へ正確に戻ります。記録から外れたしおりは消えます
- `RecordedDuration` は今戻せる秒数です。ほかに `IsRewinding`・`ShownTime`
- 巻き戻しを止めると、その時刻より後の記録は捨て、そこから記録を続けます

**「物理が続く」の意味**: 戻した瞬間の状態（位置・回転・速度・角速度）を正確に戻し、そこから物理が自然に続きます（飛び出さず、勢いも消えません）。何にも当たっていない物は前とまったく同じに動きます。積み重なって崩れる物は、1回目と違う崩れ方をすることがあります。Unity の物理は、巻き戻さなくても毎回同じ結果にはならないためです。

### 1つの物だけを戻す

`RetraceObject` にも `StartRewind`・`StopRewind`・`RewindBy` があります。その物だけが戻り（例: 自分で直る橋）、ほかの物は動き続けます。イベントは RetraceObject 側にあります（場面全体のイベントは RetraceManager 側）。1つの物の巻き戻しは使える量を減らしません。場面全体を戻している間は始められません。

### 使える量の制限（ゲームの決まり）

**RewindBudgetMode** で、記録の量とは別に巻き戻しを制限できます。`Seconds`（戻した秒数を使い、**RewindBudgetRecovery** の速さで毎秒回復）と `Count`（戻すたびに1つ使う）。空になると、記録があっても戻せません（`RewindBudgetDepleted` が1回）。ゲームから `AddRewindBudget(amount)` で足せます。使える量は場面全体の巻き戻しだけに効きます。

### イベント

RetraceManager には **OnRewindStarted**・**OnRewindStopped**・**OnHistoryExhausted**・**OnRewindBudgetDepleted**（Inspector の UnityEvent）と、C# のイベント `RewindStarted`・`RewindStopped`・`HistoryExhausted`・`RewindBudgetDepleted` があります。どの巻き戻し（StartRewind・RewindBy・RewindToBookmark・プレビュー）でも、開始と終了は1回ずつです。ゲームの画面の演出（巻き戻し中だけ色を重ねるなど）に使ってください。

### 記録する物

RetraceObject ごとにチェックで選びます。

- **Position／Rotation／Scale** - 親に対する値
- **Rigidbody** - Rigidbody または Rigidbody2D: 姿勢・速度・角速度・isKinematic（2D は bodyType）・眠り。巻き戻す間は Kinematic にせず動きの制約で押さえます。場面全体を戻す間は物理の通知を止め、止めるときに通知なしで接触を作り直すので、トリガーに余計な Enter／Exit が来ません
- **Active** - SetActive の有効／無効
- **Animator** - 各レイヤーのステートと時刻、遷移の途中、レイヤーの重み、float・int・bool のパラメータ（トリガーは対象外）。ループするアニメーションは何度戻しても飛びません。巻き戻しの間は、アニメーションイベント（足音など）は出ません
- **Audio** - AudioSource の再生中かどうかと再生位置。巻き戻し中は戻す速さで音が逆に流れます（**ReverseAudioWhileRewinding**）。逆に流せるのは Load Type が **Decompress On Load** のクリップだけです（ほかは無音になり、警告が1回出ます）
- **Particles** - ParticleSystem（子を含む）の時刻と再生の状態。戻した効果は前と同じに見えます（乱数の種は記録を始めるときに決め、Play ごとに違います）。地面に当たるパーティクルも震えずに戻ります

Animator・AudioSource・ParticleSystem は RetraceObject と同じ GameObject の物だけを記録します。子には子の RetraceObject を付けてください。マテリアル・色は記録しません。

### 物理と同じ刻みで動かす（フレームの遅れ）

Retrace はすべての物を同じ時刻、物理のステップの直後に記録します。そのため **Update** で動く物（毎フレーム動かす Transform、初期設定の NavMeshAgent、Update Mode が Normal の Animator）は、最大1フレーム古く記録されます（3 m/s で最大約 0.05 m）。Rigidbody はずれません。たいていのゲームでは見て分かりません。弾が前と同じに当たる・外れることが大事なときなどは、次のどれかで物理と同じ刻みで動かしてください。

1. **FixedUpdate** で動かす（Transform、または Kinematic の Rigidbody を `MovePosition`）
2. **Animator**: Update Mode を **Animate Physics**（Unity 6 では **Fixed**）にする
3. **Rigidbody** で動かす（速度や力）

テスト（60・20・10 fps、Unity 2022.3 と 6.3）では、これらの方法で、巻き戻した後に当たる弾が変わったのは 84 回中 0、位置の差 0 でした。Update で動かすと、当たりが変わったのは 60 fps で 84 回中 2、20 fps で 8、10 fps で 20 でした。

```csharp
using LogicDev.Retrace;
using UnityEngine;

// 物理と同じ刻み（FixedUpdate）で動かすので、フレームの遅れなしで記録される。
public class FixedStepMover : MonoBehaviour
{
    public Vector3 Velocity = new Vector3(3f, 0f, 0f);
    RetraceObject m_retrace;

    void Awake() { m_retrace = GetComponent<RetraceObject>(); }

    void FixedUpdate()
    {
        // 巻き戻しの間は Retrace が動かす
        if (m_retrace != null && m_retrace.IsRewinding) return;
        transform.position += Velocity * Time.fixedDeltaTime;
    }
}
```

### 場面と場面の切り替え

- 読み込んでいるすべての場面の物を、1つのマネージャーで記録します。後から読み込んだ場面のマネージャーは警告を出して切られ、最初のマネージャーが消えると引き継ぎます。Additive で足した場面の物も戻せます
- 場面を外すと、その場面の物の記録は消えます。外す前に戻しても戻りません
- **普通の作り**（マネージャーが場面にあり、切り替えで消える）: 場面ごとに記録が新しく始まり、読み込みより前には戻せません
- **マネージャーを DontDestroyOnLoad にする**: 記録は切り替えをまたいで続きます。切り替えより前に戻すと、残っている物だけが戻ります（前の場面の物は戻らず、新しい場面の物は読み込んだときの状態）。このときはほかの場面にマネージャーを置かないでください。場面ごとにやり直したいときは、切り替えで消えるマネージャーを各場面に置きます
- **記録する物だけを DontDestroyOnLoad にする**（プレイヤーなど）: 次の場面のマネージャー（無ければ自動で作る）で、読み込んだ時点から記録を続けます
- 巻き戻しの途中で場面を切り替えても、エラーは出ません

### メモリと記録の設定

RetraceObject はそれぞれ、**MaxDuration** 秒ぶんの記録を（古い物から上書き）、**RecordInterval** の間隔で持ちます（1/30 秒＝毎秒30回。物理のステップより細かくはなりません）。記録の間はなめらかにつなぎます。前後の記録から **PositionTolerance**／**RotationTolerance** 以内で作り直せる記録は捨てる（間引く）ので、止まっている物やまっすぐ動く物はほとんど場所を取りません。メモリは記録が溜まるのに合わせて小さなかたまりで取り（最初にまとめて取りません）、捨てた記録のかたまりは使い回すので、最初の MaxDuration 秒の間に増え、その後は増えません。RetraceManager の Inspector に、その設定で場面が取りうる最大が出ます。Play 中に MaxDuration や RecordInterval を変えると記録は消えます。

---

## パラメータ一覧

### RetraceManager

| パラメータ | 初期値 | 説明 |
|-----------|---------|-------------|
| RecordInterval | 1/30 | 記録の間隔（ゲームの時間の秒。物理の1ステップに1回まで） |
| MaxDuration | 10 | 何秒ぶん残すか（0.1〜600）。古い記録から上書き |
| PositionTolerance | 0.001 | 前後から作り直したときの差がこの距離（m。拡大縮小にも使う）以内なら記録を捨てる。0 = 変わった物はすべて残す |
| RotationTolerance | 0.1 | 回転の同じ値（度） |
| UseUnscaledTime | オフ | 巻き戻しを unscaled の時間で動かす（Time.timeScale が 0 でも戻せる） |
| RewindBudgetMode | Off | Off（制限なし）・Seconds・Count |
| RewindBudgetMax | 5 | 初めの量と、持てる最大 |
| RewindBudgetRecovery | 0 | 戻していない間に毎秒回復する量 |
| OnRewindStarted／OnRewindStopped／OnHistoryExhausted／OnRewindBudgetDepleted | - | UnityEvent（C# のイベント: RewindStarted・RewindStopped・HistoryExhausted・RewindBudgetDepleted） |

| メンバー | 説明 |
|--------|-------------|
| static Instance | 場面のマネージャー（最初に使ったときに無ければ初期設定で作る） |
| StartRewind(speed)・StopRewind()・RewindBy(seconds) | 場面全体を戻す |
| BeginPreview()・PreviewTime・PreviewOldestTime・ConfirmPreview()・CancelPreview() | 時刻を見て選んでから戻す |
| SetBookmark(name)・RewindToBookmark(name)・HasBookmark(name)・RemoveBookmark(name)・ClearBookmarks() | しおり |
| AddRewindBudget(amount)・RewindBudget | 使える量 |
| CurrentTime・OldestTime・ShownTime・RecordedDuration・IsRewinding・IsPreviewing・RewindSpeed・Objects | 状態 |

### RetraceObject

| パラメータ | 初期値 | 説明 |
|-----------|---------|-------------|
| RecordPosition／RecordRotation／RecordScale | オン | Transform（親に対する値） |
| RecordRigidbody | オン | Rigidbody または Rigidbody2D（Rigidbody があるときは姿勢をいつも物理から記録） |
| RecordActive | オン | SetActive |
| RecordAnimator | オン | この物の Animator |
| RecordAudio | オン | この物の AudioSource |
| ReverseAudioWhileRewinding | オン | 巻き戻し中に音を逆に流す（オフ = 無音） |
| RecordParticles | オン | この物の ParticleSystem（子を含む） |
| OnRewindStarted／OnRewindStopped／OnHistoryExhausted | - | この物だけの巻き戻しのイベント |

| メンバー | 説明 |
|--------|-------------|
| StartRewind(speed)・StopRewind()・RewindBy(seconds) | この物だけを戻す |
| IsRewinding・ShownTime・RecordedDuration・RecordCount・Manager | 状態 |

### そのほかの型

| 型 | 説明 |
|------|-------------|
| RetraceBudgetMode | Off・Seconds・Count |
| RetraceEvent | 上のイベントの UnityEvent |

---

## 処理の重さ

同じ記録の仕組みを使う Retrace Pro で、Windows の IL2CPP ビルド（Unity 2022.3）、物理のステップごとに力を加えた Rigidbody の箱（間引きが効かない動き）、60 fps・物理 50 Hz で測りました。記録は1つの物・1回あたり約 1〜1.5 μs（Rigidbody 300個・毎秒30回で約 0.35 ms）、巻き戻しも1フレームでほぼ同じです（300個で 0.34 ms）。メモリは毎秒30回で1つの物・1秒あたり最大で約 2.6 KB（50回で 4.3 KB）、300個 × 60秒で最大約 45〜49 MB です。止まっている物・まっすぐ動く物は、もっと小さくなります。Mono では記録・巻き戻しが約 1.5 倍の時間になります。記録は毎フレームのゴミ（GC）を出しません。

---

## 制限事項

- Unity の物理は毎回同じ結果になりません。巻き戻した後、ぶつかり合う物（崩れる山）は1回目と違う動きをすることがあります。何にも当たらない物は前とまったく同じに動きます
- Update で動かす物は最大1フレーム古く記録されます（「物理と同じ刻みで動かす」）
- 記録の途中で作った物を、現れる前の時刻へ戻すと、最初に記録した状態のまま残ります（隠れません）。壊した物は戻りません（生成と破棄の記録は Retrace Pro にあります）
- 場面の始めに非表示の物は、最初に表示されたときから記録されます。出る前の状態へ戻したいときは、始めは表示しておき、後で隠してください（Pro は始めに非表示の物も扱えます）
- Animator のトリガー、OnAnimatorIK でかける IK、マテリアル・色は記録しません。巻き戻しの間はアニメーションイベントが出ません
- Animator・AudioSource・ParticleSystem は RetraceObject と同じ GameObject の物だけを記録します（子には子の RetraceObject を）。記録中に記録する物の親を付け替えることには対応していません
- 音を逆に流せるのは Load Type が Decompress On Load のときだけです
- 地面の上で眠っていた Rigidbody2D をそこへ戻すと、次の物理のステップで一度起きることがあります（動きはしません）
- Unity 6 では、Instantiate／Destroy をくり返すとマネージドのヒープが少しずつ増えます（UnityEvent を持つ部品で起きる Unity 側の動きです）。弾などをたくさん作って壊すときは、プール（SetActive で使い回す）をおすすめします
- 巻き戻し中に呼んだ Raycast などの物理の問い合わせは、画面に見えている位置の当たり判定に当たります（Time.timeScale が 0 でも同じです）
- ネットワークには対応していません。Retrace は動いているマシンの上で記録し、戻します

---

## デモの場面

`Demo_Retrace_Menu`（`Assets/LogicDevSupport/Retrace/Demo/Scenes/`）を開いて Play を押します（インポートした直後に一度だけメニューの場面が自動で開きます。デモの場面を開いて Play を押すと、メニューから始まります）。デモをクリックするか、矢印キー＋Enter、または 1〜3 で選びます。デモの中では **Esc** でメニューへ、**Backspace** でやり直しです。メニューには Retrace Pro のデモもグレーで並んでいます（「PRO : in Retrace Pro」）。

1. **Puzzle** - 崩れる箱の山を戻します。**Space** でボールを投げる、**R** を押している間戻す（**Shift** で3倍）、**B** で一気に2秒戻す、**P** でプレビュー（**左／右** で時刻を選ぶ、**Enter** でそこへ戻る、**P／Esc** で取り消し）、**L** で使える量の制限のオン／オフ（3秒）、**1** でしおりを付け、**2** でそこへ戻る。ゲージは記録の量です（20秒。満杯になると古い物から上書き）
2. **2D** - Rigidbody2D の箱とボール。**Space** で投げ、**R** を押している間戻す
3. **Effects** - Animator（風車）、パーティクル（たいまつ）、音（オルゴール。巻き戻し中は逆再生）、SetActive（始めは点いていて、ボールが当たると消えるランプ）、橋。**R** を押している間すべてを戻す、**T** を押している間は橋だけを直す（ほかは動き続ける）、**C** で橋をもう一度崩す、**L** でランプを点け直してボールをもう一度転がす

> 注: デモのスクリプト（`Demo/Scripts/`）は、ゲームから Retrace を使う例（入力・画面の表示）です。製品の一部ではありません。`Demo` フォルダを消しても Retrace は動きます。

> 注: デモの場面はプリミティブな形だけで作っています。Starter Assets のキャラクターを使ったイメージはストアのページで見られます（このパッケージには入っていません）。

---

## 動画

- 導入（セットアップ）: https://youtu.be/dYh5scbi_Y4
- 紹介動画: https://youtu.be/w3XLe4K6aeY
- ショート: https://youtu.be/JNukKeEXA5c
- Retrace Pro: 紹介動画 https://youtu.be/rEfxRi_GjH0 ／ ショート https://youtu.be/gmqtFXqoPB8

---

## Retrace Pro

Retrace Pro には Lite のすべて（同じクラス・設定・イベントが同じ名前で）があり、さらに次の物が加わります。

- **リプレイとキルカム** - 記録のどこでも再生: スロー・早送り・逆再生・一時停止・シーク・1記録ずつ・しおり・ループ。`PlayLast(3)` で直前3秒のキルカム。終わればゲームは元どおり続きます。元の物でも写しでも再生できます
- **ゴースト** - 記録した走りを半透明の写しとして並走（Built-in・URP・HDRP）。巻き戻し・リプレイとも時刻が合います
- **クリップの保存** - ファイルへ、またはバイトで自分のセーブの仕組み・PlayerPrefs・サーバー・WebGL へ
- **自分の値** - 変数に `[Retraceable]`（HP・弾数・タイマー）、`IRetraceState`、変えられないスクリプトには `AddState`
- **記録できる物の追加** - 生成と破棄（Instantiate／Destroy した物が巻き戻しで戻る）、Renderer の表示、NavMeshAgent
- **デバッグ表示と開発用パネル** - 記録した通り道をゲーム画面に、モニター（メモリ・記録の時間）、リプレイのシークバー、設定を試すタブ（開発時のみ）
- **コードからメモリを読める** - 使用中・最大のメモリ、記録の時間
- **デモが4つ増える** - Stealth（NavMeshAgent の見張り、自分の状態）、Kill Cam、Race（ファイルに保存するゴースト）、Recording（記録の設定）

https://assetstore.unity.com/packages/slug/424450

**Lite から Pro へ**: Retrace Pro は Lite の上にインポートできます。どちらも同じフォルダ（`Assets/LogicDevSupport/Retrace/`）・同じクラス名・同じファイルの識別子なので、Lite のファイルが置き換わり、Lite で作った場面と設定はそのまま使えます。まっさらな状態から入れたいときは、インポートの前に Lite のフォルダを消してもかまいません（そのフォルダの中で変えたファイルがあれば、先に控えを取ってください）。Pro の後に Lite をインポートしないでください。古いファイルが戻ってしまいます。

---

もしこのアセットが役に立ちましたら、ぜひレビューを書いて応援していただけると開発の励みになります！

レビューはこちら（Reviews タブから投稿できます）:

https://assetstore.unity.com/packages/slug/417124
