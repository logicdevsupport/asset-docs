# Retrace Pro - 巻き戻し・リプレイ・キルカム・ゴースト

時間を巻き戻し、リプレイし、キルカムを見せ、ゴーストと競走できます。戻したい物に `RetraceObject` を付けて `RetraceManager.Instance.StartRewind()` を呼ぶだけです。位置・回転、Rigidbody と Rigidbody2D の速度、Animator、音、パーティクル、自分のスクリプトの値を、物理のステップの直後に毎回記録し、なめらかに戻します。巻き戻しを止めると、すべての物がその瞬間の状態（位置・回転・速度）を正確に取り戻し、そこから物理が自然に続きます（飛び出したり、勢いが消えたりしません）。記録の一部をクリップとして切り出し、リプレイ（スロー・逆再生・一時停止・シーク・キルカム）、半透明のゴースト、ファイルへの保存に使えます。

---

## 特徴

- **部品を1つ付けるだけ** - 戻したい物に `RetraceObject`。場面に `RetraceManager` が無ければ初期設定で作られます。Update のコードも登録も要りません。Instantiate で作った物も記録されます
- **場面全体も、1つの物だけも戻せる** - 押している間に好きな速さで戻す、数秒だけ一気に戻す、時刻を見て選んでから戻す（プレビュー）、名前を付けた時刻（しおり）へ戻す、1つの物だけを戻してほかは動かし続ける
- **戻した後も物理が正しく続く** - Rigidbody・Rigidbody2D の位置・回転・速度・角速度・Kinematic・眠りを戻すので、戻した状態からそのまま物理が続きます。巻き戻しでトリガー・衝突の通知が二重に来ません
- **Transform 以外も記録** - Animator（ステート・遷移・レイヤーの重み・パラメータ）、AudioSource（巻き戻し中は音が逆再生）、ParticleSystem、SetActive、Renderer の表示、生成と破棄、NavMeshAgent、自分の値
- **自分の値** - 変数に `[Retraceable]` を付けるだけ（HP・弾数・タイマー）。細かく決めたいときは `IRetraceState`、変えられない他のアセットのスクリプトには `AddState`
- **リプレイとキルカム** - `RetraceReplay` で記録のどこでも再生: 速さ・逆再生・一時停止・シーク・1記録ずつ・しおり・ループ。`PlayLast(3)` で直前3秒のキルカム。終わればゲームは元どおり続きます
- **ゴースト** - `RetraceGhost` で記録した走りを半透明の写しとして並走（Built-in・URP・HDRP）。巻き戻し・リプレイとも時刻が合います
- **クリップの保存** - `Save`／`Load` でファイルへ、`ToBytes`／`FromBytes` で自分のセーブの仕組み・PlayerPrefs・サーバー・WebGL へ。版 1 のファイルは後の版でも読めます
- **使える量の制限** - ゲームの決まりとして、巻き戻しを秒数（時間で回復）や回数で制限できます（任意）
- **軽い** - 記録は間引くので、動かない物の記録はほとんど増えません。メモリは記録が溜まるのに合わせて取り、記録・巻き戻し・リプレイで毎フレームのゴミ（GC）を出しません。Play の前に RetraceManager の Inspector にメモリの見積もりが出ます
- **デバッグ表示と開発用パネル（開発時のみ）** - 記録した通り道をゲーム画面に描く表示と、モニター（メモリ・記録の時間）・リプレイのシークバー・設定を試すタブのあるパネル。本番のビルドには入りません
- **イベント** - 巻き戻しの開始・終了、一番古い記録に着いた、使える量が尽きた、リプレイの開始・終了・ループ、ゴーストの終了を C# のイベントと UnityEvent で

---

## 動作環境

| 項目 | 内容 |
|------|------|
| Unity のバージョン | Unity 2022.3 LTS / Unity 6.3 LTS |
| レンダーパイプライン | Built-in Render Pipeline・URP・HDRP（確認済み: Unity 2022.3 と 6.3 のそれぞれで Built-in／URP／HDRP）。記録と巻き戻しはパイプラインに依存しません。ゴーストの半透明のマテリアルは3つとも使えます。同梱のデモの場面は URP 用です（Built-in・HDRP ではマテリアルがピンクになりますが、デモは動きます） |
| パッケージ | 製品（Runtime・Editor フォルダ）に追加のパッケージは要りません。Debug の道具はキーで開くときだけ Input System が要ります（無くても Inspector とコードから使えます）。デモの場面は Input System と uGUI が要り、2D のデモは Physics 2D、Stealth のデモは AI のモジュールも要ります。Input System の無いプロジェクトではデモのスクリプトはコンパイルされません（製品は動きます） |
| 物理 | 3D（Rigidbody）と 2D（Rigidbody2D）。NavMeshAgent の記録は組み込みの AI モジュールを使います（AI Navigation パッケージは要りません） |
| 入力 | 製品は入力を読みません。入力を使うのはデモと Debug の道具のキーだけで、どちらも Input System です |
| スクリプトバックエンド | Mono・IL2CPP（Windows、Managed Stripping High。link.xml などの設定は要りません） |

---

## 使い方

### セットアップ（部品を1つ付けるだけ）

1. 戻したい物を選び、**Tools > LogicDevSupport > Retrace > Add Retrace Object (Selection and Children)** を選びます（Hierarchy の右クリックの LogicDevSupport > Retrace にもあります）。選んだ物と子のすべてに **RetraceObject** が付き、Rigidbody・Animator・AudioSource・ParticleSystem・Renderer のチェックは、その物が持っているかどうかに合わせて設定されます。ほかの物をまとめるだけの物（Transform だけ）は飛ばします。Add Component > LogicDevSupport > Retrace > Retrace Object からも付けられます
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

RetraceManager には **OnRewindStarted**・**OnRewindStopped**・**OnHistoryExhausted**・**OnRewindBudgetDepleted**（Inspector の UnityEvent）と、C# のイベント `RewindStarted`・`RewindStopped`・`HistoryExhausted`・`RewindBudgetDepleted` があります。どの巻き戻し（StartRewind・RewindBy・RewindToBookmark・プレビュー）でも、開始と終了は1回ずつです。ゲームの画面の演出に使ってください。Stealth のデモは、青い「巻き戻し中」の画面を Inspector で OnRewindStarted／OnRewindStopped につないで出し入れしています。

### 記録する物

RetraceObject ごとにチェックで選びます。

- **Position／Rotation／Scale** - 親に対する値
- **Rigidbody** - Rigidbody または Rigidbody2D: 姿勢・速度・角速度・isKinematic（2D は bodyType）・眠り。巻き戻す間は Kinematic にせず動きの制約で押さえます。場面全体を戻す間は物理の通知を止め、止めるときに通知なしで接触を作り直すので、トリガーに余計な Enter／Exit が来ません
- **Active** - SetActive の有効／無効
- **Animator** - 各レイヤーのステートと時刻、遷移の途中、レイヤーの重み、float・int・bool のパラメータ（トリガーは対象外）。ループするアニメーションは何度戻しても飛びません。巻き戻し・リプレイの間は、アニメーションイベント（足音など）は出ません
- **Audio** - AudioSource の再生中かどうかと再生位置。巻き戻し中は戻す速さで音が逆に流れます（**ReverseAudioWhileRewinding**）。逆に流せるのは Load Type が **Decompress On Load** のクリップだけです（ほかは無音になり、警告が1回出ます）
- **Particles** - ParticleSystem（子を含む）の時刻と再生の状態。戻した効果は前と同じに見えます（乱数の種は記録を始めるときに決め、Play ごとに違います）。地面に当たるパーティクルも震えずに戻ります
- **Renderers** - Renderer.enabled
- **Spawn／Destroy** - いつもどおり Instantiate と Destroy を使うだけで、現れる前に戻すと隠れ、壊される前に戻すと戻ってきます。壊した物は戻せる間は隠して取っておき、記録から外れたら本当に破棄します
- **NavMeshAgent** - 速度・行き先・道・止まっているか・速さ。巻き戻しを止めると、そこから同じ行き先へ歩き続けます
- **自分の値** - 次の節

Animator・AudioSource・ParticleSystem は RetraceObject と同じ GameObject の物だけを記録します。子には子の RetraceObject を付けてください。マテリアル・色は記録しません。

### 自分の値

自分のスクリプト（RetraceObject と同じ GameObject）の変数に `[Retraceable]` を付けます。使える型は float・int・bool・enum・Vector2・Vector3・Quaternion・Color です。float・ベクトル・回転・色は記録の間をなめらかにつなぎ、int・bool・enum は段で変わります。

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class Crate : MonoBehaviour
{
    [Retraceable] public float Health = 100f;   // 箱と一緒に戻る
    [Retraceable] public int Hits;
}
```

細かく決めたいときは `IRetraceState` を実装します（その瞬間の値を書き、同じ順に読み戻す）。`RetraceStateReader.IsFinal` は巻き戻しを止めたとき・リプレイが終わったときに true です。続きに必要なもの（タイマーの再開など）をすべて戻してください。

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class Door : MonoBehaviour, IRetraceState
{
    float m_open; int m_state;
    public void CaptureRetraceState(RetraceStateWriter w)
    {
        w.Write(m_open); w.Write(m_state);
    }
    public void RestoreRetraceState(RetraceStateReader r)
    {
        m_open = r.ReadFloat(); m_state = r.ReadInt();
    }
}
```

変えられない部品（ほかのアセットのスクリプト、Unity の部品）は、物が記録を始める前（Awake か OnEnable）に `AddState` を呼びます。

```csharp
GetComponent<RetraceObject>().AddState(GetComponent<Light>(),
    (light, w) => { w.Write(light.intensity); w.Write(light.enabled); },
    (light, r) => { light.intensity = r.ReadFloat(); light.enabled = r.ReadBool(); });
```

毎回、同じ値を同じ順に書いてください。最初の記録で値の数が決まります。記録・巻き戻し・リプレイの間は何も確保しません。

**CharacterController**: 自分のスクリプトが独自の速さ（Starter Assets の ThirdPersonController のジャンプの縦の速さなど）を持っている場合は、その値を `[Retraceable]` か `AddState` で記録してください。しないと、空中で巻き戻しを止めたときにジャンプが続きません（記録すると、テストではジャンプが前と同じく頂点 1.332 m まで続きました）。

**IK**: 自分のスクリプトでかける IK（OnAnimatorIK）は記録されません。元の物のリプレイでは、そのスクリプトを **KeepEnabled** に入れて動かし続けてください（テストでは頭の向きのずれが 34.5° から 1.6° になりました）。写し・ゴーストは IK なしの Animator の姿勢で見えます。

### リプレイとキルカム

**RetraceReplay** を好きな GameObject に付けます（Add Component > LogicDevSupport > Retrace > Retrace Replay）。

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class KillCam : MonoBehaviour
{
    public RetraceReplay Replay;

    public void OnPlayerHit()
    {
        Replay.Speed = 0.5f;                      // スロー
        Replay.EndMode = RetraceReplayEnd.End;    // 終わったら物は元の状態に戻る
        Replay.PlayLast(3f);                      // 記録しているすべての物の直前3秒
    }
}
```

- `Play(clip)` は `RetraceManager.CreateClip(seconds, objects)` や `CreateClipBetween(start, end, objects)` で切り出したクリップを再生します（切り出しは記録をコピーするだけで、元の記録は変わりません）
- **元の物（初期設定）**: 物そのものを動かします。再生中は Rigidbody が Kinematic になり、コライダーとほかのスクリプトが止まり（**DisableColliders**・**DisableOtherScripts**。**KeepEnabled** は除く）、場面全体の記録と時計も止まります（巻き戻しと同じ）。終わると再生の直前の状態に戻ってゲームが続きます。クリップに入っていない物は物理で動き続け、再生中の物をすり抜けます
- **写し**: **PlayOnCopies**（または自分で用意した物を渡す `Play(clip, standIns)`）では、見た目（メッシュ・スプライト）だけの写しで再生します。元の物と物理には触らず、記録も続きます。**リプレイ中もほかの物を記録し続けたいときは、写しを使ってください**。一部の物だけを元の物で再生すると、その間のほかの物の記録は飛びます
- **EndMode**: `End`（終わって元に戻る）、`Stop`（`Stop()` まで最後の姿で止まる）、`Loop`
- **EndVelocity**: 再生の後、Rigidbody を止める（`Zero`、初期値）か、再生の前の速度に戻す（`RestoreBefore`、何も無かったように続く）。`Play`・`PlayLast`・`Stop` の引数でその回だけ変えることもできます
- `Stop()` は **RestoreOnStop** がオンなら再生の前の状態に戻します。`Stop(false)` は再生した姿のまま残します
- **UseUnscaledTime**: Time.timeScale が 0 でも再生します（ゲームを止めてのキルカム）
- リプレイは記録した値をそのまま見せます（物理を計算し直しません）。同じクリップは何度でも同じに再生されます

### 自分のリプレイ画面を作る

開発用パネルの Replay タブは公開している API だけで作ってあるので、同じ画面を作れます。

| メンバー | 使い方 |
|--------|-----|
| `Pause()`・`Resume()`・`IsPaused` | 一時停止・再生 |
| `Seek(time)`・`PlaybackTime`・`Length`・`NormalizedTime` | シークバー |
| `StepRecord(1)`／`StepRecord(-1)` | 1記録進む／戻る（一時停止します） |
| `Speed`・`Direction` | 再生中に変えられます |
| `SeekToBookmark(name)`・`Clip.BookmarkCount`・`Clip.GetBookmarkName(i)`・`Clip.GetBookmarkTime(i)` | クリップのしおり（切り出すときにその範囲のしおりがコピーされます。`Clip.AddBookmark` で足せます） |
| `RetraceReplay.FindPlaying()` | 今再生中のリプレイ（確保なし。毎フレーム呼べます） |

### ゴースト

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class LapGhost : MonoBehaviour
{
    // Add Component > LogicDevSupport > Retrace > Retrace Ghost
    public RetraceGhost Ghost;
    public RetraceObject Car;
    RetraceClip m_best;

    public void OnLapFinished(float lapSeconds)
    {
        m_best = RetraceManager.Instance.CreateClip(lapSeconds, new[] { Car });
    }

    public void OnLapStarted()
    {
        // ゴーストがスタートラインから一緒に走る
        if (m_best != null) Ghost.Play(m_best);
    }
}
```

ゴーストは記録したときの世界の位置に出る半透明の写し（コライダー・スクリプトなし）で、元の物と物理には触りません。**GhostColor** で色と透け具合を決めます。自分の **GhostMaterial** を使うときは、使っているパイプラインのシェーダーのマテリアルにしてください（見た目はそのマテリアル次第です）。`Play(clip, standIns)` で、写しの代わりに自分の物を動かせます。

**FollowSceneTime**（初期値オン）では、ゴーストは場面の時刻に合います。場面を巻き戻す・プレビューする間や、元の物のリプレイ（キルカム、シークバー付きのリプレイ画面）の間は、その時刻にいた位置を見せ（始まる前の時刻では出ません）、その後はゲームが続く時刻から続きます。オフにすると自分の時計で再生します。

**写し・ゴーストと親**: 写し・ゴーストは記録した世界の位置に置かれます。記録する物の親が動くときは、親にも RetraceObject を付けてください（付けないと、テストでは写しが最大 2.6 m ずれました）。

### クリップの保存

```csharp
string path = System.IO.Path.Combine(Application.persistentDataPath, "best.rtclip");
clip.Save(path);                                  // 書けなければ false と警告1回
RetraceClip loaded = RetraceClip.Load(path);      // 無い・壊れていれば null と警告1回
```

データを自分で持つとき（自分のセーブの仕組み、PlayerPrefs、サーバー、ファイルが残らない WebGL）:

```csharp
byte[] data = clip.ToBytes();
PlayerPrefs.SetString("bestLap", System.Convert.ToBase64String(data));
// 後で
string saved = PlayerPrefs.GetString("bestLap");
var best = RetraceClip.FromBytes(System.Convert.FromBase64String(saved));
```

`ToBytes` は `Save` と同じバイトです。ファイルには記録・しおり・記録の間隔・パーティクルの乱数の種が入ります。前の版の Retrace で書いたファイルは後の版でも読めます（形式の版 1）。読み込んだクリップは **ReplayId**（空ならその物の場面の中の道筋）で物を探します。記録した中身が違う物（部品が違う、値の名前・型が違う）は再生せず、警告を1回出します。読み込んだクリップはゴーストにも使えます。

### 物理と同じ刻みで動かす（フレームの遅れ）

Retrace はすべての物を同じ時刻、物理のステップの直後に記録します。そのため **Update** で動く物（毎フレーム動かす Transform、初期設定の NavMeshAgent、Update Mode が Normal の Animator）は、最大1フレーム古く記録されます（3 m/s で最大約 0.05 m）。Rigidbody はずれません。たいていのゲームでは見て分かりません。弾が前と同じに当たる・外れることが大事なときなどは、次のどれかで物理と同じ刻みで動かしてください。

1. **FixedUpdate** で動かす（Transform、または Kinematic の Rigidbody を `MovePosition`）
2. **NavMeshAgent**: エージェントには道を探させるだけにして（`updatePosition`・`updateRotation` をオフ）、FixedUpdate で動かす（下の例）
3. **Animator**: Update Mode を **Animate Physics**（Unity 6 では **Fixed**）にする
4. **Rigidbody** で動かす（速度や力）

テスト（60・20・10 fps、Unity 2022.3 と 6.3）では、4つとも、巻き戻した後に当たる弾が変わったのは 84 回中 0、位置の差 0、リプレイの差 0 でした。Update で動かすと、当たりが変わったのは 60 fps で 84 回中 2、20 fps で 8、10 fps で 20 でした。

```csharp
using LogicDev.Retrace;
using UnityEngine;
using UnityEngine.AI;

// NavMeshAgent は道を探すだけ。物は FixedUpdate で、物理と同じ刻みで動かす。
[RequireComponent(typeof(NavMeshAgent))]
public class FixedStepWalker : MonoBehaviour
{
    public Transform Goal;
    public float Speed = 3f;

    NavMeshAgent m_agent;
    RetraceObject m_retrace;
    NavMeshPath m_path;

    void Awake()
    {
        m_agent = GetComponent<NavMeshAgent>();
        m_retrace = GetComponent<RetraceObject>();
        m_path = new NavMeshPath();
        m_agent.updatePosition = false;   // エージェントは Transform を動かさない
        m_agent.updateRotation = false;
    }

    void FixedUpdate()
    {
        if (Goal == null || !m_agent.isOnNavMesh) return;
        if (m_retrace != null && m_retrace.IsRewinding) return;
        Vector3 p = transform.position;
        if (!m_agent.hasPath)
        {
            if (!m_agent.CalculatePath(Goal.position, m_path)) return;
            m_agent.SetPath(m_path);       // このステップのうちに道を持たせる
            m_agent.isStopped = true;      // エージェントは道を探すだけ
        }
        Vector3 to = m_agent.steeringTarget - p;
        to.y = 0f;
        float step = Speed * Time.fixedDeltaTime;
        Vector3 next = to.magnitude <= step ? p + to : p + to.normalized * step;
        transform.position = next;
        m_agent.nextPosition = next;       // 今いる位置をエージェントに伝える
    }
}
```

### 場面と場面の切り替え

- 読み込んでいるすべての場面の物を、1つのマネージャーで記録します。後から読み込んだ場面のマネージャーは警告を出して切られ、最初のマネージャーが消えると引き継ぎます。Additive で足した場面の物も、巻き戻し・リプレイ・ゴーストに使えます
- 場面を外すと、その場面の物の記録（壊した物の控えも）は消えます。外す前に戻しても戻りません。外す前に切り出したクリップは、元の物で再生すると残っている物だけが動き（警告1回）、ゴーストならすべて見えます
- **普通の作り**（マネージャーが場面にあり、切り替えで消える）: 場面ごとに記録が新しく始まり、読み込みより前には戻せません
- **マネージャーを DontDestroyOnLoad にする**: 記録は切り替えをまたいで続きます。切り替えより前に戻すと、残っている物だけが戻ります（前の場面の物は戻らず、新しい場面の物は読み込んだときの状態）。このときはほかの場面にマネージャーを置かないでください。場面ごとにやり直したいときは、切り替えで消えるマネージャーを各場面に置きます
- **記録する物だけを DontDestroyOnLoad にする**（プレイヤーなど）: 次の場面のマネージャー（無ければ自動で作る）で、読み込んだ時点から記録を続けます
- 巻き戻しの途中で場面を切り替えても、エラーは出ません

### デバッグ表示と開発用パネル（開発時のみ）

`Debug` フォルダの2つの道具です（Add Component > LogicDevSupport > Retrace）。Retrace はこれらに依存しません。**本番のビルド（Editor でも Development Build でもない）では、何も持たず何も描きません**（`IsAvailable` が false。設定とメンバーは残るので、使っているコードはどのビルドでもコンパイルできます）。キーには Input System が要ります。

- **Retrace Debug View**: 記録している物の通り道を記録の長さぶん（古いほど薄く）と、しおり（点と名前）を描きます。**H** で表示／非表示。**ShowRecordPoints** で残っている記録ごとに点を描くので、記録の回数と間引きで何が変わるかが見えます。物が持っている記録から描くので、隠している間はメモリも時間も使いません。**MaxObjects**・**MaxSegments**（2000）・**MaxRecordPoints**（1000）で描く量を1フレーム数ミリ秒に抑えます。上限で省いたときは右端のヒントに出ます（例: 「dots on N of M paths」）。長い記録をすべて見たいときは上げてください
- **Retrace Dev Panel**: 小さなパネルで、**Tab** で表示／非表示。**Monitor** タブ: 記録している物と記録の数、記録のメモリ（使用中・今取っている量・最大）、1回の記録の時間、フレームの時間、戻れる秒数。**Replay** タブ: 場面で再生中のリプレイ、または直前の数秒のリプレイのシークバー（一時停止・1記録ずつ・速さ・逆再生・しおり・停止）。**Tuning** タブ（**ShowTuningTab** をオン）: 記録の長さ・毎秒の記録の回数・間引きを Play 中に試せます（長さと回数は Apply で反映し、記録は消えます）。**RecommendedMemoryMB**（50）を超えると数字が黄色になります

### メモリと記録の設定

RetraceObject はそれぞれ、**MaxDuration** 秒ぶんの記録を（古い物から上書き）、**RecordInterval** の間隔で持ちます（1/30 秒＝毎秒30回。物理のステップより細かくはなりません）。記録の間はなめらかにつなぎます。前後の記録から **PositionTolerance**／**RotationTolerance** 以内で作り直せる記録は捨てる（間引く）ので、止まっている物やまっすぐ動く物はほとんど場所を取りません。メモリは記録が溜まるのに合わせて小さなかたまりで取り（最初にまとめて取りません）、捨てた記録のかたまりは使い回すので、最初の MaxDuration 秒の間に増え、その後は増えません。RetraceManager の Inspector に、その設定で場面が取りうる最大が出ます（IRetraceState・AddState で保存する値は数えません）。Play 中に MaxDuration や RecordInterval を変えると記録は消えます。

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
| BookmarkCount・GetBookmarkName(i)・GetBookmarkTime(i) | しおりを読む |
| AddRewindBudget(amount)・RewindBudget | 使える量 |
| CurrentTime・OldestTime・ShownTime・RecordedDuration・IsRewinding・IsPreviewing・RewindSpeed・Objects | 状態 |
| CreateClip(seconds, objects)・CreateClipBetween(start, end, objects) | クリップを切り出す（objects = null ですべての物） |
| RecordMemoryInUseBytes・RecordMemoryAllocatedBytes・RecordMemoryMaxBytes・RecordCountTotal・RecordStepMilliseconds・LastRecordStepMilliseconds | 記録のメモリと時間 |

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
| RecordRenderers | オン | この物（と、自分の RetraceObject を持たない子）の Renderer.enabled |
| RecordCustomValues | オン | この GameObject の [Retraceable] の変数・IRetraceState のスクリプト・AddState の値 |
| RecordSpawnDestroy | オン | この物が現れた時刻と壊された時刻 |
| ReplayId | （空） | ファイルから読んだクリップを再生するときに、この物を探す名前（空 = 場面の中の道筋） |
| PlayAudioInReplays | オン | リプレイ中に音を流す（前向き・逆向き。高さは速さに合わせる） |
| RecordNavMeshAgent | オン | この物の NavMeshAgent |
| OnRewindStarted／OnRewindStopped／OnHistoryExhausted | - | この物だけの巻き戻しのイベント |

| メンバー | 説明 |
|--------|-------------|
| StartRewind(speed)・StopRewind()・RewindBy(seconds) | この物だけを戻す |
| AddState(component, capture, restore) | 変えられない部品の値を記録する（記録を始める前に呼ぶ） |
| IsRewinding・IsReplaying・IsKeptAfterDestroy・ShownTime・RecordedDuration・RecordCount・Manager・Id | 状態 |
| RecordMemoryInUseBytes・GetRecordPosition(index, out time, out position) | この物の記録（自分のデバッグ表示用） |

### RetraceReplay

| パラメータ | 初期値 | 説明 |
|-----------|---------|-------------|
| Speed | 1 | 再生の速さ（0〜8）。再生中に変えられる |
| Direction | Forward | Forward・Backward。再生中に変えられる |
| EndMode | End | End・Stop・Loop |
| Interpolation | Interpolate | Interpolate（記録の間をなめらかに）・Snap（その時刻以前の記録） |
| UseUnscaledTime | オフ | Time.timeScale が 0 でも再生する |
| PlayOnCopies | オフ | 元の物ではなく写しで再生する |
| RestoreOnStop | オン | Stop() で再生の前の状態に戻す |
| EndVelocity | Zero | 再生の後の Rigidbody の速度: Zero・RestoreBefore |
| DisableColliders | オン | 再生中は再生する物のコライダーを切る |
| DisableOtherScripts | オン | 再生中は再生する物のほかのスクリプトを止める |
| KeepEnabled | （空） | 止めないスクリプト |
| OnReplayStarted／OnReplayFinished／OnReplayLooped | - | UnityEvent（C#: ReplayStarted・ReplayFinished(reason)・ReplayLooped）。Finished は開始1回につき1回: Completed または Stopped |

メソッド: `Play(clip)`・`Play(clip, endVelocity)`・`Play(clip, standIns)`・`PlayLast(seconds, objects)`・`PlayLast(seconds, endVelocity, objects)`・`Stop()`・`Stop(restore)`・`Stop(endVelocity)`・`Stop(restore, endVelocity)`・`Pause()`・`Resume()`・`Seek(time)`・`StepRecord(frames)`・`SeekToBookmark(name)`・static `FindPlaying()`。状態: `IsPlaying`・`IsPaused`・`PlaybackTime`・`NormalizedTime`・`Length`・`Clip`・`SkippedObjectCount`。

### RetraceGhost

| パラメータ | 初期値 | 説明 |
|-----------|---------|-------------|
| GhostColor | 水色・アルファ 0.35 | 色と透け具合 |
| GhostMaterial | （空） | ゴーストのマテリアル（空 = Retrace の半透明のマテリアル） |
| UseUnscaledTime | オフ | unscaled の時間で再生する |
| EndMode | End | End（消える）・Stop（最後の姿で止まる）・Loop |
| FollowSceneTime | オン | 場面の巻き戻し・プレビュー・リプレイに合わせる |
| OnGhostFinished | - | UnityEvent（C#: GhostFinished） |

メソッド: `Play(clip, standIns)`・`Stop()`。状態: `IsPlaying`・`PlaybackTime`・`Clip`。

### RetraceClip

| メンバー | 説明 |
|--------|-------------|
| Length・StartTime・ObjectCount・RecordInterval | クリップ |
| GetObjectId(i)・GetObject(i)・GetRecordCount(i) | クリップの物 |
| BookmarkCount・GetBookmarkName(i)・GetBookmarkTime(i)・FindBookmark(name)・AddBookmark(name, time)・RemoveBookmark(name) | クリップのしおり |
| NextRecordTime(time)・PreviousRecordTime(time) | 1記録ずつ進めるため |
| Save(path)・static Load(path)・ToBytes()・static FromBytes(bytes)・FileFormatVersion | ファイルとバイト |

### Retrace Debug View／Retrace Dev Panel

| パラメータ | 初期値 | 説明 |
|-----------|---------|-------------|
| Manager | （空） | 対象のマネージャー（空 = RetraceManager.Instance） |
| ToggleKey | H／Tab | 表示／非表示のキー（None = キーなし） |
| StartHidden | オン | 隠して始める（小さなキーの案内が出る） |
| PathColor・BookmarkColor・RecordPointColor | - | 色（Debug View） |
| MinTravel | 0.05 | 動きがこれ（m）より小さい物は描かない（Debug View） |
| MaxObjects／MaxSegments／MaxRecordPoints | 100／2000／1000 | 描く量の上限（Debug View） |
| ShowRecordPoints | オフ | 残っている記録ごとに点（Debug View） |
| ShowTuningTab・StartTab | オフ・Monitor | Tuning タブ（Dev Panel） |
| RecommendedMemoryMB | 50 | これを超えると数字が黄色（Dev Panel） |
| Replay・ReplaySeconds | （空）・10 | Replay タブのリプレイ（Dev Panel） |

### そのほかの型

| 型 | 説明 |
|------|-------------|
| [Retraceable] | 記録する変数の印 |
| IRetraceState・RetraceStateWriter・RetraceStateReader | 自分の値の保存と復元（IsFinal・IsReplay） |
| RetraceBudgetMode | Off・Seconds・Count |
| RetraceReplayEnd | End・Stop・Loop |
| RetracePlaybackDirection | Forward・Backward |
| RetraceInterpolation | Interpolate・Snap |
| RetraceReplayVelocity | Zero・RestoreBefore |
| RetraceReplayEndReason | Completed・Stopped |

---

## 処理の重さ

Windows の IL2CPP ビルド（Unity 2022.3）で、物理のステップごとに力を加えた Rigidbody の箱（間引きが効かない動き）、60 fps・物理 50 Hz で測りました。

| 物の数・長さ・毎秒の記録 | メモリ（使用中／最大） | 1回の記録（全部の物） | 1つの物あたり | 巻き戻しの1フレーム | 元の物のリプレイの1フレーム |
|---|---|---|---|---|---|
| 100個・10秒・30回 | 2.53／3.65 MB | 0.129 ms | 1.29 μs | 0.141 ms | 0.127 ms |
| 300個・10秒・30回 | 7.60／10.94 MB | 0.353 ms | 1.18 μs | 0.336 ms | 0.251 ms |
| 300個・10秒・50回 | 12.64／15.99 MB | 0.392 ms | 1.31 μs | 0.353 ms | 0.346 ms |
| 100個・60秒・30回 | 15.12／16.28 MB | 0.154 ms | 1.54 μs | 0.167 ms | 0.135 ms |
| 300個・60秒・30回 | 45.37／48.84 MB | 0.325 ms | 1.08 μs | 0.343 ms | 0.323 ms |

記録は1つの物・1回あたり約 1〜1.5 μs、巻き戻し・リプレイも1フレームでほぼ同じです。メモリは毎秒30回で1つの物・1秒あたり約 2.6 KB（50回で 4.3 KB）です。RetraceManager の Inspector の見積もりは、このビルドの値と合っていました。これは間引きが効かない動きの最大の値です。止まっている物・まっすぐ動く物は、間引きでもっと小さくなります。Mono では記録・巻き戻しが約 1.5 倍の時間になります。記録は毎フレームのゴミ（GC）を出しません。

---

## 制限事項

- Unity の物理は毎回同じ結果になりません。巻き戻した後、ぶつかり合う物（崩れる山）は1回目と違う動きをすることがあります。何にも当たらない物は前とまったく同じに動きます
- Update で動かす物は最大1フレーム古く記録されます（「物理と同じ刻みで動かす」）
- Animator のトリガー、OnAnimatorIK でかける IK、マテリアル・色は記録しません。巻き戻し・リプレイの間はアニメーションイベントが出ません
- Animator・AudioSource・ParticleSystem は RetraceObject と同じ GameObject の物だけを記録します（子には子の RetraceObject を）。記録中に記録する物の親を付け替えることには対応していません
- 音を逆に流せるのは Load Type が Decompress On Load のときだけです
- 地面の上で眠っていた Rigidbody2D をそこへ戻すと、次の物理のステップで一度起きることがあります（動きはしません）
- Unity 6 では、Instantiate／Destroy をくり返すとマネージドのヒープが少しずつ増えます（UnityEvent を持つ部品で起きる Unity 側の動きです。RetraceObject は壊した物の控えを作るので増え方が大きくなります）。弾などをたくさん作って壊すときは、プール（SetActive で使い回す）をおすすめします。壊した物はすべて解放されます
- 巻き戻し中、または元の物のリプレイ中（一時停止中も）に呼んだ Raycast などの物理の問い合わせは、画面に見えている位置の当たり判定に当たります（Time.timeScale が 0 でも同じです）
- ネットワークには対応していません。Retrace は動いているマシンの上で記録し、戻します

---

## デモの場面

`Demo_Retrace_Menu`（`Assets/LogicDevSupport/Retrace/Demo/Scenes/`）を開いて Play を押します（インポートした直後に一度だけメニューの場面が自動で開きます。デモの場面を開いて Play を押すと、メニューから始まります）。デモをクリックするか、矢印キー＋Enter、または 1〜7 で選びます。デモの中では **Esc** でメニューへ、**Backspace** でやり直しです。

1. **Puzzle**（LITE） - 崩れる箱の山を戻します。**Space** でボールを投げる、**R** を押している間戻す（**Shift** で3倍）、**B** で一気に2秒戻す、**P** でプレビュー（**左／右** で時刻を選ぶ、**Enter** でそこへ戻る、**P／Esc** で取り消し）、**L** で使える量の制限のオン／オフ（3秒）、**1** でしおりを付け、**2** でそこへ戻る。ゲージは記録の量です（20秒。満杯になると古い物から上書き）
2. **2D**（LITE） - Rigidbody2D の箱とボール。**Space** で投げ、**R** を押している間戻す
3. **Effects**（LITE） - Animator（風車）、パーティクル（たいまつ）、音（オルゴール。巻き戻し中は逆再生）、SetActive（始めは点いていて、ボールが当たると消えるランプ）、橋。**R** を押している間すべてを戻す、**T** を押している間は橋だけを直す（ほかは動き続ける）、**C** で橋をもう一度崩す、**L** でランプを点け直してボールをもう一度転がす
4. **Stealth**（PRO） - 2人の見張り（NavMeshAgent）に見つからずに緑のゴールへ。**WASD／矢印** で動く、**Space** でボールを投げる（箱が壊れる: [Retraceable] の HP・破片・Destroy）、見つかったら **R** を押している間戻してやり直し。見張りの巡回の状態は IRetraceState で戻し、青い巻き戻しの画面は RetraceManager の UnityEvent でつないでいます。ゴールの後は、開発用パネル（Tab）の Replay タブで見返せます
5. **Kill Cam**（PRO） - **A／D** で動く、**Space** で撃つ。当たると直前3秒のキルカム（スロー、自動で終わる）。**K** で直前8秒を今すぐ、**G** で直前4秒の自分のゴースト。リプレイ中: **上／下** で速さ、**V** で逆再生、**P** で一時停止、**左／右** でシーク、**X** で停止、**E** で K の終わり方（Stop／Loop／End）、**O** で再生の後の速度（Zero／Restore）
6. **Race**（PRO） - **W／S** または **上／下** で加速／ブレーキ、**A／D** または **左／右** で曲がる。一番いい周はファイル（Application.persistentDataPath）に保存され、そのゴーストが一緒に走ります（次に Play したときも）。**Delete** で保存した周を消す
7. **Recording**（PRO） - 止まっている箱・まっすぐ動く箱・跳ねる球が各100。Tuning タブと記録の線・点を出した状態で始まります。長さ（線が伸び、R でもっと戻れ、メモリが増える）や毎秒の回数（点が増える）を上げて Apply を押す、間引きを上げると止まっている箱とまっすぐ動く箱の点が減り、球の点は残ります。この場面では Debug View の点の上限を 80000 にしてあります（初期値 1000）。50回/秒で5秒まではすべての線に点が付き、それより長いと一部の線に付きます（何本かはヒントに出ます）

Pro のデモでは、**H** で記録の通り道、**Tab** で開発用パネルを出せます（Editor と Development Build だけ。本番のビルドではキーの案内も出ません）。

> 注: デモのスクリプト（`Demo/Scripts/`）は、ゲームから Retrace を使う例（入力・画面の表示・見張り・キルカムのカメラ）です。製品の一部ではありません。`Demo` フォルダを消しても Retrace は動きます。

> 注: デモの場面はプリミティブな形だけで作っています。Starter Assets のキャラクターを使ったイメージはストアのページで見られます（このパッケージには入っていません）。

---

## 動画

- 導入（セットアップ）: https://youtu.be/YuAUt4_nmUE
- 紹介動画: https://youtu.be/rEfxRi_GjH0
- ショート: https://youtu.be/gmqtFXqoPB8
- Retrace Lite（無料版）: 紹介動画 https://youtu.be/w3XLe4K6aeY ／ ショート https://youtu.be/JNukKeEXA5c

---

## インポートの前に（重要）

Retrace Lite（無料版）がプロジェクトにあるときは、その上に Retrace Pro をインポートできます。どちらも同じフォルダ（`Assets/LogicDevSupport/Retrace/`）・同じクラス名・同じファイルの識別子なので、Lite のファイルが置き換わり、Lite で作った場面と設定はそのまま使えます（Pro には Lite のクラス・設定・イベントがすべて同じ名前であります）。まっさらな状態から入れたいときは、インポートの前に Lite のフォルダを消してもかまいません。そのフォルダの中で変えたファイル（デモの場面など）があれば、先に控えを取ってください。

Retrace Pro の後に Retrace Lite をインポートしないでください。フォルダに古いファイルが戻ってしまいます。

---

## 無料版への案内

まず無料版で試したい方は、Retrace Lite をこちらから入手できます。

https://assetstore.unity.com/packages/slug/417124

---

もしこのアセットが役に立ちましたら、ぜひレビューを書いて応援していただけると開発の励みになります！

レビューはこちら（Reviews タブから投稿できます）:

https://assetstore.unity.com/packages/slug/424450
