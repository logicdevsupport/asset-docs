# Retrace Pro - Rewind, Replay, Killcam & Ghost

Rewind time, replay it, show a kill cam and race a ghost. Add `RetraceObject` to anything that should go back in time and call `RetraceManager.Instance.StartRewind()`: positions, rotations, Rigidbody and Rigidbody2D velocities, Animators, sounds, particles and your own values are recorded right after every physics step and played back smoothly. When the rewind stops, every object gets the exact state of that moment (position, rotation, velocity) and physics simply goes on from there: nothing pops or loses its momentum. Cut any part of the records into a clip to replay it (slow motion, reverse, pause, seek, kill cam), show it as a see-through ghost, or save it to a file.

---

## Features

- **Add one component** - `RetraceObject` on what should rewind. The scene's `RetraceManager` is created with default settings if there is none. No Update code, no registration: objects created with Instantiate are recorded too
- **Rewind the whole scene or one object** - Hold to rewind at any speed, jump back some seconds, preview a moment and confirm it, go back to a named bookmark, or rewind only one object while the rest of the scene keeps moving
- **Physics goes on correctly** - Rigidbody and Rigidbody2D: position, rotation, velocity, angular velocity, kinematic state and sleeping are restored, so physics continues from exactly the rewound state. Trigger and collision events are not sent twice while rewinding
- **Records more than the Transform** - Animator (states, transitions, layer weights, parameters), AudioSource (sound plays backward while rewinding), ParticleSystem, SetActive, Renderer on / off, objects created and destroyed, NavMeshAgent, and your own values
- **Your own values** - Mark a field with `[Retraceable]` (HP, ammo, timers), implement `IRetraceState` for full control, or use `AddState` for scripts of other assets you cannot change
- **Replays and kill cam** - `RetraceReplay` plays any part of the records: speed, reverse, pause, seek, step one record, bookmarks, loop. `PlayLast(3)` is a kill cam of the last 3 seconds. Afterwards the game goes on as before
- **Ghosts** - `RetraceGhost` shows a recorded run as a see-through copy that races you (Built-in, URP and HDRP), in step with rewinds and replays
- **Save clips** - `Save` / `Load` a clip to a file, or `ToBytes` / `FromBytes` for your own save system, PlayerPrefs, a server or WebGL. Files of version 1 stay readable by later versions
- **Rewind budget** - Optional game rule: limit rewinding by seconds (recovering over time) or by count
- **Lightweight** - Records are thinned (objects that do not move add almost no records), memory is taken as the history fills, and recording, rewinding and replaying make no garbage every frame. The RetraceManager Inspector shows the memory estimate before you press Play
- **Debug view and dev panel (development only)** - Draw the recorded paths in the Game view, and a panel with a monitor (memory, record time), a replay seek bar and a tuning tab. Not included in release builds
- **Events** - C# events and UnityEvents for rewind started / stopped, history exhausted, budget depleted, replay started / finished / looped and ghost finished

---

## Requirements

| Item | Details |
|------|---------|
| Unity Version | Unity 2022.3 LTS / Unity 6.3 LTS |
| Render Pipeline | Built-in Render Pipeline, URP and HDRP (tested: Unity 2022.3 and 6.3, each with Built-in / URP / HDRP). Recording and rewinding do not depend on the render pipeline. The ghost's see-through material works in all three. The included demo scenes are made for URP: in Built-in and HDRP their materials are pink, but the demos work |
| Packages | The product (Runtime and Editor folders) needs no extra package. The Debug tools need the Input System package only for their keys (they also work from the Inspector and from code without it). The demo scenes need the Input System and uGUI; the 2D demo needs the Physics 2D module and the Stealth demo the AI module. In a project without the Input System the demo scripts are not compiled (the product still works) |
| Physics | 3D (Rigidbody) and 2D (Rigidbody2D). NavMeshAgent recording uses the built-in AI module (no AI Navigation package needed) |
| Input | The product does not read any input. Only the demos and the Debug tools' keys use the Input System |
| Scripting backend | Mono and IL2CPP (Windows, managed stripping High: no link.xml or other setting needed) |

---

## How to Use

### Setup (one component)

1. Select the objects that should rewind and choose **Tools > LogicDevSupport > Retrace > Add Retrace Object (Selection and Children)** (also in the Hierarchy's right-click menu under LogicDevSupport > Retrace). Each object and its children get a **RetraceObject**; the checkboxes for Rigidbody, Animator, AudioSource, ParticleSystem and Renderer are set to what the object has. Objects that only group others (nothing but a Transform) are skipped. You can also use Add Component > LogicDevSupport > Retrace > Retrace Object
2. Optionally add **RetraceManager** to the scene (Add Component > LogicDevSupport > Retrace > Retrace Manager) to change the settings. Without one, the first RetraceObject creates one with the default settings (10 seconds, 30 records per second)
3. Call the API from your game (below). Recording starts by itself

Every setting works with its default value. The RetraceObject checkboxes are read when the object starts (changing them later has no effect).

### Rewinding the Whole Scene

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
        // 1 = one recorded second per second
        if (keyboard.rKey.wasPressedThisFrame) retrace.StartRewind();
        // physics goes on from the rewound moment
        if (keyboard.rKey.wasReleasedThisFrame) retrace.StopRewind();
    }
}
```

- `StartRewind(speed)` rewinds until `StopRewind()`. Calling it again while rewinding only changes the speed. At the oldest record the scene waits there (`HistoryExhausted` once) until you stop
- `RewindBy(seconds)` jumps back at once
- `BeginPreview()` freezes the scene; set `PreviewTime` (between `PreviewOldestTime` and `CurrentTime`) to show a moment, then `ConfirmPreview()` goes back to it or `CancelPreview()` returns to now
- `SetBookmark(name)` names the current moment and `RewindToBookmark(name)` goes back to exactly that state. A bookmark that is no longer recorded is removed
- `RecordedDuration` is how many seconds can be rewound now; `IsRewinding`, `ShownTime`
- When the rewind stops, the records after that moment are dropped and recording goes on from there

**What "physics goes on" means**: the state of the rewound moment (position, rotation, velocity, angular velocity) is restored exactly, and physics continues from it naturally (nothing pops, the momentum is kept). An object that touches nothing moves exactly as before. A pile of objects falling on each other may fall differently than the first time: Unity's physics does not give the same result twice even without a rewind.

### Rewinding One Object

`RetraceObject` has its own `StartRewind`, `StopRewind` and `RewindBy`: only that object goes back (for example a bridge that repairs itself) while everything else keeps moving. Its events are on the RetraceObject (the whole-scene events are on the RetraceManager). A rewind of one object does not use the rewind budget. It cannot start while the whole scene is rewinding.

### Rewind Budget (a game rule)

**RewindBudgetMode** limits rewinding separately from how much is recorded: `Seconds` (rewound seconds are used up and recover by **RewindBudgetRecovery** per second), or `Count` (every rewind uses one). When the budget is empty nothing can be rewound even if it is recorded (`RewindBudgetDepleted` once). Add to it from your game with `AddRewindBudget(amount)`. The budget applies to rewinds of the whole scene only.

### Events

The RetraceManager has **OnRewindStarted**, **OnRewindStopped**, **OnHistoryExhausted** and **OnRewindBudgetDepleted** (UnityEvents in the Inspector) and the C# events `RewindStarted`, `RewindStopped`, `HistoryExhausted`, `RewindBudgetDepleted`. Every rewind (StartRewind, RewindBy, RewindToBookmark, a preview) calls started once and stopped once. Use them for the screen effects of your game: the Stealth demo turns its blue "rewinding" screen on and off by wiring OnRewindStarted / OnRewindStopped in the Inspector.

### What Is Recorded

Choose it with the checkboxes of each RetraceObject:

- **Position / Rotation / Scale** - relative to the parent
- **Rigidbody** - Rigidbody or Rigidbody2D: pose, velocity, angular velocity, isKinematic (bodyType in 2D) and sleeping. While rewinding, the bodies are held by constraints (not made kinematic); while the whole scene rewinds the physics events are off, and when the rewind stops the contacts are rebuilt without events, so triggers do not get an extra Enter / Exit
- **Active** - SetActive on / off
- **Animator** - the state and its time on every layer, transitions in progress, layer weights, and the float, int and bool parameters (not triggers). A looping animation does not jump, however often you rewind. Animation events (footsteps) are not sent while rewinding or replaying
- **Audio** - the AudioSources: playing or not and the play position. While rewinding the sound plays backward at the rewind speed (**ReverseAudioWhileRewinding**); only clips with Load Type **Decompress On Load** can play backward (others stay silent, with one warning)
- **Particles** - the ParticleSystem with its children: time and play state. A rewound effect looks the same as before (the random seed is fixed when recording starts, a different one every Play). Particles colliding with the world are rewound without shaking
- **Renderers** - Renderer.enabled
- **Spawn / Destroy** - Instantiate and Destroy as usual: rewinding to before an object appeared hides it, rewinding to before it was destroyed brings it back. A destroyed object is kept hidden while it can still be rewound to, then destroyed for real
- **NavMeshAgent** - velocity, destination, path, stopped, speed. When a rewind stops, the agent is placed there and walks on to the same destination
- **Custom values** - your own values (next section)

The Animator, AudioSources and ParticleSystem are taken from the RetraceObject's own GameObject: give children their own RetraceObject. Materials and colours are not recorded.

### Your Own Values

Mark fields of your script (on the same GameObject as the RetraceObject) with `[Retraceable]`: float, int, bool, enum, Vector2, Vector3, Quaternion and Color. Float, vector, quaternion and colour values are blended between records; int, bool and enum change in steps.

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class Crate : MonoBehaviour
{
    [Retraceable] public float Health = 100f;   // rewinds with the crate
    [Retraceable] public int Hits;
}
```

For full control, implement `IRetraceState` (write the values of a moment, read them back in the same order). `RetraceStateReader.IsFinal` is true when the rewind stops or a replay ends: restore everything your script needs to go on (for example restart a timer).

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

For a component you cannot change (another asset's script, a Unity component), call `AddState` before the object starts recording (in Awake or OnEnable):

```csharp
GetComponent<RetraceObject>().AddState(GetComponent<Light>(),
    (light, w) => { w.Write(light.intensity); w.Write(light.enabled); },
    (light, r) => { light.intensity = r.ReadFloat(); light.enabled = r.ReadBool(); });
```

Write the same values in the same order every time: the first record decides how many values there are. Nothing is allocated while recording, rewinding or replaying.

**CharacterController**: if your script keeps its own velocity (for example the vertical speed of a jump, as in the Starter Assets ThirdPersonController), record that value with `[Retraceable]` or `AddState`. Otherwise a character rewound in mid-air does not go on with the jump (with it recorded, the rewound jump went on to its top at 1.332 m as before).

**IK**: IK applied by your own script (OnAnimatorIK) is not recorded. In a replay of the original objects, add that script to **KeepEnabled** so it keeps running (in our test the head's error went from 34.5 degrees to 1.6). Copies and ghosts show the Animator's pose without your IK.

### Replays and Kill Cam

Add **RetraceReplay** to any GameObject (Add Component > LogicDevSupport > Retrace > Retrace Replay).

```csharp
using LogicDev.Retrace;
using UnityEngine;

public class KillCam : MonoBehaviour
{
    public RetraceReplay Replay;

    public void OnPlayerHit()
    {
        Replay.Speed = 0.5f;                      // slow motion
        // at the end the objects go back to how they were
        Replay.EndMode = RetraceReplayEnd.End;
        // the last 3 seconds of every recorded object
        Replay.PlayLast(3f);
    }
}
```

- `Play(clip)` plays a clip cut with `RetraceManager.CreateClip(seconds, objects)` or `CreateClipBetween(start, end, objects)` (cutting copies the records; the records themselves do not change)
- **Original objects (default)**: the objects themselves are moved. While they are played their Rigidbodies are kinematic, their colliders and their other scripts are off (**DisableColliders**, **DisableOtherScripts**, except **KeepEnabled**), and the recording and the clock of the whole scene pause (as during a rewind). When the replay ends they go back to the state from right before it and the game goes on. Objects that are not in the clip keep moving with physics and pass through the replayed ones
- **Copies**: with **PlayOnCopies** (or `Play(clip, standIns)` with your own objects) the replay is shown on copies that only show the look (meshes and sprites). The originals and physics are not touched and the recording goes on. **If the rest of the scene should keep being recorded during a replay, use copies**: when only some objects are replayed on the originals, the records of the other objects for the time of the replay are skipped
- **EndMode**: `End` (finish and go back), `Stop` (stay on the last frame until `Stop()`), `Loop`
- **EndVelocity**: after the replay the Rigidbodies are at rest (`Zero`, default) or get the velocity they had before it (`RestoreBefore`, the game goes on as if nothing happened). `Play`, `PlayLast` and `Stop` can also take one for a single replay
- `Stop()` goes back to the state from before the replay if **RestoreOnStop** is on; `Stop(false)` keeps the objects where the replay left them
- **UseUnscaledTime**: the replay runs while Time.timeScale is 0 (a kill cam with the game paused)
- A replay shows exactly the recorded values (nothing is simulated again): a clip plays the same every time

### Your Own Replay Screen

Everything the dev panel's Replay tab does uses the public API, so you can build the same screen:

| Member | Use |
|--------|-----|
| `Pause()`, `Resume()`, `IsPaused` | Pause / play |
| `Seek(time)`, `PlaybackTime`, `Length`, `NormalizedTime` | A seek bar |
| `StepRecord(1)` / `StepRecord(-1)` | One record forward / back (pauses) |
| `Speed`, `Direction` | Can be changed while playing |
| `SeekToBookmark(name)`, `Clip.BookmarkCount`, `Clip.GetBookmarkName(i)`, `Clip.GetBookmarkTime(i)` | Bookmarks of the clip (the manager's bookmarks inside the clip are copied when it is cut; add more with `Clip.AddBookmark`) |
| `RetraceReplay.FindPlaying()` | The replay playing now (no allocation, can be called every frame) |

### Ghosts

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
        // the ghost races from the start line with you
        if (m_best != null) Ghost.Play(m_best);
    }
}
```

The ghost is a see-through copy (no colliders, no scripts) at the world positions where the run was recorded; the original objects and physics are never touched. **GhostColor** sets its colour and transparency. To use your own **GhostMaterial**, use a material with a shader of your render pipeline (the look is up to that material). `Play(clip, standIns)` moves your own objects instead of copies.

With **FollowSceneTime** (on by default) the ghost follows the scene's time: while the scene is rewound or previewed, or a replay plays the original objects (a kill cam, a replay screen with a seek bar), the ghost shows where it was at that moment (and nothing before it started), and afterwards it goes on from the moment the game goes on from. Off = the ghost plays on its own clock.

**Copies, ghosts and parents**: copies and ghosts are placed at the recorded world positions. When the parent of a recorded object moves, give the parent a RetraceObject too (without it, the copy was up to 2.6 m off in our test).

### Saving Clips

```csharp
string path = System.IO.Path.Combine(Application.persistentDataPath, "best.rtclip");
// false and one warning if it cannot be written
clip.Save(path);
// null and one warning if missing or damaged
RetraceClip loaded = RetraceClip.Load(path);
```

To keep the data yourself (your own save system, PlayerPrefs, a server, WebGL where files are not kept):

```csharp
byte[] data = clip.ToBytes();
PlayerPrefs.SetString("bestLap", System.Convert.ToBase64String(data));
// later
string saved = PlayerPrefs.GetString("bestLap");
var best = RetraceClip.FromBytes(System.Convert.FromBase64String(saved));
```

`ToBytes` gives the same bytes as `Save`. A file keeps the records, the bookmarks, the record interval and the particle seeds. Files written by an earlier version of Retrace can be read by later versions (format version 1). A loaded clip finds its objects by **ReplayId** (empty = the object's path in the scene); an object whose recorded data differs (other components, or other names or types of values) is not played, with one warning. Loaded clips also play as ghosts.

### Moving Objects in Step with Physics (Frame Lag)

Retrace records every object at the same moment, right after the physics step. Objects moved in **Update** (a Transform moved every frame, a NavMeshAgent with its default settings, an Animator in Normal update mode) are therefore recorded up to one frame late (at 3 m/s, up to about 0.05 m). Rigidbodies are exact. In most games this is not visible. When it matters (for example bullets that must hit or miss exactly as before after a rewind), move the object in step with physics in one of these ways:

1. Move it in **FixedUpdate** (the Transform, or a kinematic Rigidbody with `MovePosition`)
2. **NavMeshAgent**: let the agent only find the road (`updatePosition` and `updateRotation` off) and move the object in FixedUpdate (example below)
3. **Animator**: Update Mode **Animate Physics** (called **Fixed** in Unity 6)
4. Move it with a **Rigidbody** (velocity or forces)

In our tests (60, 20 and 10 fps, Unity 2022.3 and 6.3) the four ways had no change in which bullets hit after a rewind (0 of 84), no position error and no replay error. Moved in Update, 2 of 84 hits changed at 60 fps, 8 at 20 fps and 20 at 10 fps.

```csharp
using LogicDev.Retrace;
using UnityEngine;
using UnityEngine.AI;

// The NavMeshAgent only finds the road; the object is moved in FixedUpdate, in step
// with physics.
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
        m_agent.updatePosition = false;   // the agent does not move the Transform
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
            m_agent.SetPath(m_path);       // the road at once, in this step
            m_agent.isStopped = true;      // the agent only plans
        }
        Vector3 to = m_agent.steeringTarget - p;
        to.y = 0f;
        float step = Speed * Time.fixedDeltaTime;
        Vector3 next = to.magnitude <= step ? p + to : p + to.normalized * step;
        transform.position = next;
        m_agent.nextPosition = next;       // tell the agent where it is
    }
}
```

### Scenes and Scene Changes

- The objects of every loaded scene record with one manager. A manager in a scene loaded later is turned off with a warning; when the first one goes away, it takes over. Objects of scenes added with Additive loading can be rewound, replayed and used for ghosts
- Unloading a scene removes the records of its objects (also the kept copies of destroyed objects): rewinding to before the unload does not bring them back. A clip cut before the unload plays only the objects that are left when replayed on the originals (one warning), and all of them as a ghost
- **Usual setup** (the manager is in the scene and goes away with it): every scene starts a new recording; you cannot rewind to before the scene was loaded
- **Manager with DontDestroyOnLoad**: the recording goes on across scene changes. Rewinding to before a change brings back only the objects that are left (the objects of the old scene do not come back; the objects of the new scene show the state they had when loaded). Do not put another manager in the other scenes then. To start again in every scene, put a manager that goes away with its scene in each scene
- **Only recorded objects with DontDestroyOnLoad** (for example the player): they go on recording with the next scene's manager (one is created if there is none) from the moment the scene is loaded
- Changing scenes while rewinding gives no error

### Debug View and Dev Panel (Development Only)

Two tools in the `Debug` folder (Add Component > LogicDevSupport > Retrace). Retrace does not depend on them. **In a release build (not the Editor, not a Development Build) they keep nothing and draw nothing** (`IsAvailable` is false; their settings and members stay, so code using them compiles in every build). Their keys need the Input System package.

- **Retrace Debug View**: draws the path of every recorded object over the recorded time (older parts fainter) and the bookmarks (a dot with the name). **H** shows / hides it. **ShowRecordPoints** draws a dot at every record that is kept, so you can see what the records per second and the thinning change. It draws from the objects' own records, so it takes no memory and no time while hidden. **MaxObjects**, **MaxSegments** (2000) and **MaxRecordPoints** (1000) keep the drawing to a few milliseconds a frame; when a limit leaves something out, the hint at the right edge says so (for example "dots on N of M paths"). Raise them to see everything of a long recording
- **Retrace Dev Panel**: a small panel, **Tab** shows / hides it. **Monitor** tab: recorded objects and records, memory of the records (in use, taken now, at most), the time of a record step, the frame time and how far back you can go. **Replay** tab: a seek bar for the replay that is playing in the scene, or a replay of the last seconds (pause, step, speed, reverse, bookmarks, stop). **Tuning** tab (turn on **ShowTuningTab**): try other recorded lengths, records per second and thinning while playing (the length and the records per second wait for Apply, which clears what is recorded). Values above **RecommendedMemoryMB** (50) turn yellow

### Memory and Recording Settings

Every RetraceObject keeps its records for **MaxDuration** seconds (older ones are overwritten), **RecordInterval** apart (1/30 s = 30 records per second, at most one per physics step). Between records the state is blended. Records that can be rebuilt from their neighbours within **PositionTolerance** / **RotationTolerance** are dropped (thinning), so objects that stand still or move in a straight line take very little. The memory is taken in small blocks as the records grow (not all at once at the start) and used again once records are dropped, so it grows during the first MaxDuration seconds and then stays. The RetraceManager Inspector shows the most the scene can take with its settings (values saved through IRetraceState / AddState are not counted). Changing MaxDuration or RecordInterval while playing clears what is recorded.

---

## Parameter Reference

### RetraceManager

| Parameter | Default | Description |
|-----------|---------|-------------|
| RecordInterval | 1/30 | Seconds of game time between two records (at most one record per physics step) |
| MaxDuration | 10 | How many seconds are kept (0.1 to 600). Older records are overwritten |
| PositionTolerance | 0.001 | A record is dropped if it can be rebuilt from its neighbours within this distance (metres; also used for scale). 0 = keep every change |
| RotationTolerance | 0.1 | The same for rotations (degrees) |
| UseUnscaledTime | Off | Rewinds move with unscaled time, so the scene can be rewound while Time.timeScale is 0 |
| RewindBudgetMode | Off | Off (no limit), Seconds or Count |
| RewindBudgetMax | 5 | Budget at start and the most it can hold |
| RewindBudgetRecovery | 0 | Budget that comes back per second while not rewinding |
| OnRewindStarted / OnRewindStopped / OnHistoryExhausted / OnRewindBudgetDepleted | - | UnityEvents (C# events: RewindStarted, RewindStopped, HistoryExhausted, RewindBudgetDepleted) |

| Member | Description |
|--------|-------------|
| static Instance | The manager of the scene (created with default settings when first used) |
| StartRewind(speed), StopRewind(), RewindBy(seconds) | Rewind the whole scene |
| BeginPreview(), PreviewTime, PreviewOldestTime, ConfirmPreview(), CancelPreview() | Preview a moment and go back to it |
| SetBookmark(name), RewindToBookmark(name), HasBookmark(name), RemoveBookmark(name), ClearBookmarks() | Bookmarks |
| BookmarkCount, GetBookmarkName(i), GetBookmarkTime(i) | Read the bookmarks |
| AddRewindBudget(amount), RewindBudget | The rewind budget |
| CurrentTime, OldestTime, ShownTime, RecordedDuration, IsRewinding, IsPreviewing, RewindSpeed, Objects | State |
| CreateClip(seconds, objects), CreateClipBetween(start, end, objects) | Cut a clip (objects = null: every object) |
| RecordMemoryInUseBytes, RecordMemoryAllocatedBytes, RecordMemoryMaxBytes, RecordCountTotal, RecordStepMilliseconds, LastRecordStepMilliseconds | Memory and time of the records |

### RetraceObject

| Parameter | Default | Description |
|-----------|---------|-------------|
| RecordPosition / RecordRotation / RecordScale | On | The Transform (relative to the parent) |
| RecordRigidbody | On | Rigidbody or Rigidbody2D (with a Rigidbody the pose is always recorded from the body) |
| RecordActive | On | SetActive |
| RecordAnimator | On | The Animator on this object |
| RecordAudio | On | The AudioSources on this object |
| ReverseAudioWhileRewinding | On | Play the recorded sounds backward while rewinding (off = silent) |
| RecordParticles | On | The ParticleSystem on this object (with its children) |
| RecordRenderers | On | Renderer.enabled of this object (and of children without their own RetraceObject) |
| RecordCustomValues | On | [Retraceable] fields, IRetraceState scripts and AddState states on this GameObject |
| RecordSpawnDestroy | On | When this object appears and is destroyed |
| ReplayId | (empty) | Name used to find this object when a clip loaded from a file is replayed (empty = its path in the scene) |
| PlayAudioInReplays | On | Play its sounds during replays (forward or backward, pitch follows the speed) |
| RecordNavMeshAgent | On | The NavMeshAgent on this object |
| OnRewindStarted / OnRewindStopped / OnHistoryExhausted | - | Events of rewinds of this object only |

| Member | Description |
|--------|-------------|
| StartRewind(speed), StopRewind(), RewindBy(seconds) | Rewind only this object |
| AddState(component, capture, restore) | Record a component you cannot change (call before the object starts recording) |
| IsRewinding, IsReplaying, IsKeptAfterDestroy, ShownTime, RecordedDuration, RecordCount, Manager, Id | State |
| RecordMemoryInUseBytes, GetRecordPosition(index, out time, out position) | Its records (for your own debug view) |

### RetraceReplay

| Parameter | Default | Description |
|-----------|---------|-------------|
| Speed | 1 | Playback speed (0 to 8). Can be changed while playing |
| Direction | Forward | Forward or Backward. Can be changed while playing |
| EndMode | End | End, Stop or Loop |
| Interpolation | Interpolate | Interpolate (smooth between records) or Snap (the record at or before the time) |
| UseUnscaledTime | Off | Play while Time.timeScale is 0 |
| PlayOnCopies | Off | Play on copies instead of the original objects |
| RestoreOnStop | On | Stop() puts the objects back to the state from before the replay |
| EndVelocity | Zero | Velocity of the Rigidbodies after the replay: Zero or RestoreBefore |
| DisableColliders | On | Colliders of the replayed objects are off during the replay |
| DisableOtherScripts | On | Other scripts of the replayed objects are off during the replay |
| KeepEnabled | (empty) | Scripts that stay on |
| OnReplayStarted / OnReplayFinished / OnReplayLooped | - | UnityEvents (C#: ReplayStarted, ReplayFinished(reason), ReplayLooped). Finished is called once per start: Completed or Stopped |

Methods: `Play(clip)`, `Play(clip, endVelocity)`, `Play(clip, standIns)`, `PlayLast(seconds, objects)`, `PlayLast(seconds, endVelocity, objects)`, `Stop()`, `Stop(restore)`, `Stop(endVelocity)`, `Stop(restore, endVelocity)`, `Pause()`, `Resume()`, `Seek(time)`, `StepRecord(frames)`, `SeekToBookmark(name)`, static `FindPlaying()`. State: `IsPlaying`, `IsPaused`, `PlaybackTime`, `NormalizedTime`, `Length`, `Clip`, `SkippedObjectCount`.

### RetraceGhost

| Parameter | Default | Description |
|-----------|---------|-------------|
| GhostColor | light blue, alpha 0.35 | Colour and transparency |
| GhostMaterial | (empty) | Material for the ghost (empty = the see-through material of Retrace) |
| UseUnscaledTime | Off | Play with unscaled time |
| EndMode | End | End (removed), Stop (stays on the last frame) or Loop |
| FollowSceneTime | On | Follow rewinds, previews and replays of the scene |
| OnGhostFinished | - | UnityEvent (C#: GhostFinished) |

Methods: `Play(clip, standIns)`, `Stop()`. State: `IsPlaying`, `PlaybackTime`, `Clip`.

### RetraceClip

| Member | Description |
|--------|-------------|
| Length, StartTime, ObjectCount, RecordInterval | The clip |
| GetObjectId(i), GetObject(i), GetRecordCount(i) | Its objects |
| BookmarkCount, GetBookmarkName(i), GetBookmarkTime(i), FindBookmark(name), AddBookmark(name, time), RemoveBookmark(name) | Its bookmarks |
| NextRecordTime(time), PreviousRecordTime(time) | For stepping |
| Save(path), static Load(path), ToBytes(), static FromBytes(bytes), FileFormatVersion | Files and bytes |

### Retrace Debug View / Retrace Dev Panel

| Parameter | Default | Description |
|-----------|---------|-------------|
| Manager | (empty) | The manager (empty = RetraceManager.Instance) |
| ToggleKey | H / Tab | Key that shows / hides it (None = no key) |
| StartHidden | On | Start hidden (a small key hint is shown) |
| PathColor, BookmarkColor, RecordPointColor | - | Colours (Debug View) |
| MinTravel | 0.05 | Objects that moved less (m) are not drawn (Debug View) |
| MaxObjects / MaxSegments / MaxRecordPoints | 100 / 2000 / 1000 | Drawing limits (Debug View) |
| ShowRecordPoints | Off | A dot at every kept record (Debug View) |
| ShowTuningTab, StartTab | Off, Monitor | The Tuning tab (Dev Panel) |
| RecommendedMemoryMB | 50 | Above it the numbers turn yellow (Dev Panel) |
| Replay, ReplaySeconds | (empty), 10 | The replay of the Replay tab (Dev Panel) |

### Other Types

| Type | Description |
|------|-------------|
| [Retraceable] | Marks a field to record |
| IRetraceState, RetraceStateWriter, RetraceStateReader | Save and restore your own values (IsFinal, IsReplay) |
| RetraceBudgetMode | Off, Seconds, Count |
| RetraceReplayEnd | End, Stop, Loop |
| RetracePlaybackDirection | Forward, Backward |
| RetraceInterpolation | Interpolate, Snap |
| RetraceReplayVelocity | Zero, RestoreBefore |
| RetraceReplayEndReason | Completed, Stopped |

---

## Performance

Measured in a Windows IL2CPP build (Unity 2022.3), Rigidbody boxes pushed every physics step (a motion that thinning cannot reduce), 60 fps, physics at 50 Hz:

| Objects, length, records per second | Memory (in use / at most) | One record step (all objects) | Per object | Rewind, one frame | Replay of the originals, one frame |
|---|---|---|---|---|---|
| 100, 10 s, 30/s | 2.53 / 3.65 MB | 0.129 ms | 1.29 µs | 0.141 ms | 0.127 ms |
| 300, 10 s, 30/s | 7.60 / 10.94 MB | 0.353 ms | 1.18 µs | 0.336 ms | 0.251 ms |
| 300, 10 s, 50/s | 12.64 / 15.99 MB | 0.392 ms | 1.31 µs | 0.353 ms | 0.346 ms |
| 100, 60 s, 30/s | 15.12 / 16.28 MB | 0.154 ms | 1.54 µs | 0.167 ms | 0.135 ms |
| 300, 60 s, 30/s | 45.37 / 48.84 MB | 0.325 ms | 1.08 µs | 0.343 ms | 0.323 ms |

Recording takes about 1 to 1.5 µs per object per record, and rewinding or replaying about the same per frame. Memory is about 2.6 KB per object per second at 30 records per second (4.3 KB at 50). The RetraceManager Inspector's estimate matched these builds. These are the largest values (a motion that thinning cannot reduce): objects that stand still or move in a straight line take much less. With Mono, recording and rewinding take about 1.5 times as long. Recording makes no garbage every frame.

---

## Known Limitations

- Unity's physics does not give the same result twice: after a rewind, objects that collide with each other (a falling pile) may move differently than the first time. Objects that touch nothing move exactly as before
- Objects moved in Update are recorded up to one frame late (see "Moving Objects in Step with Physics")
- Animator triggers, IK done in OnAnimatorIK and materials / colours are not recorded. Animation events are not sent while rewinding or replaying
- The Animator, AudioSources and ParticleSystem are recorded only on the RetraceObject's own GameObject (give children their own RetraceObject). Changing the parent of a recorded object while recording is not supported
- Sounds play backward only with Load Type Decompress On Load
- A Rigidbody2D that was sleeping on the ground, rewound there, may wake once at the next physics step (it does not move)
- Unity 6: creating and destroying objects with Instantiate / Destroy again and again makes the managed heap grow a little (a Unity behaviour with components that hold UnityEvents; RetraceObject keeps copies of destroyed objects, so it grows more). For many bullets and the like, use a pool (SetActive to reuse objects). Destroyed objects are released
- Raycasts and other physics queries called while rewinding, or while the original objects are replaying (also while paused), hit the colliders at the positions shown on screen (a Time.timeScale of 0 does not change this)
- Networking is not included: Retrace records and rewinds on the machine it runs on

---

## Demo Scenes

Open `Demo_Retrace_Menu` (`Assets/LogicDevSupport/Retrace/Demo/Scenes/`) and press Play (the menu scene is opened once by itself right after the import, and pressing Play in any demo scene starts from the menu). Click a demo, or use the arrows + Enter, or 1 - 7. In a demo, **Esc** goes back to the menu and **Backspace** restarts it.

1. **Puzzle** (LITE) - Rewind a falling stack. **Space** throws the ball, hold **R** to rewind (**Shift** x3), **B** rewinds 2 s at once, **P** preview (**Left / Right** choose the moment, **Enter** go back there, **P / Esc** cancel), **L** rewind budget on / off (3 s), **1** set a bookmark, **2** go back to it. A gauge shows the record (20 s; when it is full the oldest is overwritten)
2. **2D** (LITE) - Rigidbody2D boxes and a ball: **Space** throws, hold **R** to rewind
3. **Effects** (LITE) - Animator (windmill), particles (torch), audio (music box, backward while rewinding), SetActive (a lamp that is on at the start and switched off by a ball) and a bridge. Hold **R** to rewind everything, hold **T** to repair only the bridge while everything else keeps going, **C** collapses the bridge again, **L** turns the lamp on again and rolls the ball again
4. **Stealth** (PRO) - Reach the green goal without being seen by the two guards (NavMeshAgent). **WASD / arrows** move, **Space** throws a ball (breaks crates: [Retraceable] HP, debris, Destroy), hold **R** to rewind when seen and try again. The guards' patrol state is restored with IRetraceState, and the blue rewinding screen is wired with the RetraceManager UnityEvents. At the goal, watch it again on the dev panel's Replay tab (Tab)
5. **Kill Cam** (PRO) - **A / D** move, **Space** shoots. A hit plays a kill cam of the last 3 s (slow, ends by itself); **K** plays the last 8 s now; **G** shows a ghost of your last 4 s. During a replay: **Up / Down** speed, **V** reverse, **P** pause, **Left / Right** seek, **X** stop, **E** end mode of K (Stop / Loop / End), **O** velocity after the replay (Zero / Restore)
6. **Race** (PRO) - **W / S** or **Up / Down** faster / brake, **A / D** or **Left / Right** steer. Your best lap is saved to a file (Application.persistentDataPath) and its ghost races you, also the next time you press Play. **Delete** erases the saved lap
7. **Recording** (PRO) - 100 still boxes, 100 boxes moving in straight lines and 100 bouncing balls, with the Tuning tab and the record lines and dots shown. Raise the length (longer lines, R goes further back, more memory) or the records per second (more dots) and press Apply; raise the thinning and the still and straight boxes lose their dots while the balls keep theirs. In this scene the dot limit of the Debug View is 80000 (default 1000): up to 5 s at 50 records per second every path has dots; with longer recordings only some do (the hint tells how many)

In the Pro demos, **H** shows the recorded paths and **Tab** the dev panel (Editor and Development Builds only; the key hints are not shown in a release build).

> Note: the demo scripts (`Demo/Scripts/`) are samples of how a game can use Retrace (input, HUD, guards, a kill-cam camera). They are not part of the product: delete the `Demo` folder and Retrace still works.

> Note: the demo scenes use primitive shapes only. A demo using Starter Assets characters is available on the Asset Store page (not included in this package).

---

## Videos

- Setup guide: https://youtu.be/YuAUt4_nmUE
- Overview: https://youtu.be/rEfxRi_GjH0
- Short: https://youtu.be/gmqtFXqoPB8
- Retrace Lite (free version): overview https://youtu.be/w3XLe4K6aeY / short https://youtu.be/JNukKeEXA5c

---

## Before You Import (Important)

If Retrace Lite (the free version) is in your project, Retrace Pro can be imported on top of it: both use the same folder (`Assets/LogicDevSupport/Retrace/`), the same class names and the same file identities, so the Lite files are replaced and the scenes and settings you made with Lite keep working (Pro has every class, setting and event of Lite with the same names). To start clean, you can also delete the Lite folder before importing; back up any files you edited inside it (such as a demo scene) first.

Do not import Retrace Lite after Retrace Pro: it would put older files back into the folder.

---

## Upgrade Path

To try the free version first, Retrace Lite is available here:

https://assetstore.unity.com/packages/slug/417124

---

If you find this asset useful, please consider leaving a review - it really helps!

Leave a review here (via the Reviews tab):

https://assetstore.unity.com/packages/slug/424450
