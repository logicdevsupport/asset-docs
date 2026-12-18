# Retrace Lite - Time Rewind

Rewind time in your game. Add `RetraceObject` to anything that should go back in time and call `RetraceManager.Instance.StartRewind()`: positions, rotations, Rigidbody and Rigidbody2D velocities, Animators, sounds and particles are recorded right after every physics step and played back smoothly. When the rewind stops, every object gets the exact state of that moment (position, rotation, velocity) and physics simply goes on from there: nothing pops or loses its momentum. Free, with no limits on builds.

---

## Features

- **Add one component** - `RetraceObject` on what should rewind. The scene's `RetraceManager` is created with default settings if there is none. No Update code, no registration
- **Rewind the whole scene or one object** - Hold to rewind at any speed, jump back some seconds, preview a moment and confirm it, go back to a named bookmark, or rewind only one object while the rest of the scene keeps moving
- **Physics goes on correctly** - Rigidbody and Rigidbody2D: position, rotation, velocity, angular velocity, kinematic state and sleeping are restored, so physics continues from exactly the rewound state. Trigger and collision events are not sent twice while rewinding
- **Records more than the Transform** - Animator (states, transitions, layer weights, parameters), AudioSource (sound plays backward while rewinding), ParticleSystem and SetActive
- **Rewind budget** - Optional game rule: limit rewinding by seconds (recovering over time) or by count
- **Lightweight** - Records are thinned (objects that do not move add almost no records), memory is taken as the history fills, and recording and rewinding make no garbage every frame. The RetraceManager Inspector shows the memory estimate before you press Play
- **Events** - C# events and UnityEvents for rewind started / stopped, history exhausted and budget depleted

Replays, kill cams, ghosts, saving to files, your own values and more are in **Retrace Pro** (see "Retrace Pro" at the end).

---

## Requirements

| Item | Details |
|------|---------|
| Unity Version | Unity 2022.3 LTS / Unity 6.3 LTS |
| Render Pipeline | Built-in Render Pipeline, URP and HDRP (tested: Unity 2022.3 and 6.3, each with Built-in / URP / HDRP). Recording and rewinding do not depend on the render pipeline. The included demo scenes are made for URP: in Built-in and HDRP their materials are pink, but the demos work |
| Packages | The product (Runtime and Editor folders) needs no extra package. The demo scenes need the Input System and uGUI; the 2D demo needs the Physics 2D module. In a project without the Input System the demo scripts are not compiled (the product still works) |
| Physics | 3D (Rigidbody) and 2D (Rigidbody2D) |
| Input | The product does not read any input. Only the demos use the Input System |
| Scripting backend | Mono and IL2CPP (Windows, managed stripping High: no link.xml or other setting needed) |

---

## How to Use

### Setup (one component)

1. Select the objects that should rewind and choose **Tools > LogicDevSupport > Retrace > Add Retrace Object (Selection and Children)** (also in the Hierarchy's right-click menu under LogicDevSupport > Retrace). Each object and its children get a **RetraceObject**; the checkboxes for Rigidbody, Animator, AudioSource and ParticleSystem are set to what the object has. Objects that only group others (nothing but a Transform) are skipped. You can also use Add Component > LogicDevSupport > Retrace > Retrace Object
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

The RetraceManager has **OnRewindStarted**, **OnRewindStopped**, **OnHistoryExhausted** and **OnRewindBudgetDepleted** (UnityEvents in the Inspector) and the C# events `RewindStarted`, `RewindStopped`, `HistoryExhausted`, `RewindBudgetDepleted`. Every rewind (StartRewind, RewindBy, RewindToBookmark, a preview) calls started once and stopped once. Use them for the screen effects of your game (for example a coloured overlay while rewinding).

### What Is Recorded

Choose it with the checkboxes of each RetraceObject:

- **Position / Rotation / Scale** - relative to the parent
- **Rigidbody** - Rigidbody or Rigidbody2D: pose, velocity, angular velocity, isKinematic (bodyType in 2D) and sleeping. While rewinding, the bodies are held by constraints (not made kinematic); while the whole scene rewinds the physics events are off, and when the rewind stops the contacts are rebuilt without events, so triggers do not get an extra Enter / Exit
- **Active** - SetActive on / off
- **Animator** - the state and its time on every layer, transitions in progress, layer weights, and the float, int and bool parameters (not triggers). A looping animation does not jump, however often you rewind. Animation events (footsteps) are not sent while rewinding
- **Audio** - the AudioSources: playing or not and the play position. While rewinding the sound plays backward at the rewind speed (**ReverseAudioWhileRewinding**); only clips with Load Type **Decompress On Load** can play backward (others stay silent, with one warning)
- **Particles** - the ParticleSystem with its children: time and play state. A rewound effect looks the same as before (the random seed is fixed when recording starts, a different one every Play). Particles colliding with the world are rewound without shaking

The Animator, AudioSources and ParticleSystem are taken from the RetraceObject's own GameObject: give children their own RetraceObject. Materials and colours are not recorded.

### Moving Objects in Step with Physics (Frame Lag)

Retrace records every object at the same moment, right after the physics step. Objects moved in **Update** (a Transform moved every frame, a NavMeshAgent with its default settings, an Animator in Normal update mode) are therefore recorded up to one frame late (at 3 m/s, up to about 0.05 m). Rigidbodies are exact. In most games this is not visible. When it matters (for example bullets that must hit or miss exactly as before after a rewind), move the object in step with physics in one of these ways:

1. Move it in **FixedUpdate** (the Transform, or a kinematic Rigidbody with `MovePosition`)
2. **Animator**: Update Mode **Animate Physics** (called **Fixed** in Unity 6)
3. Move it with a **Rigidbody** (velocity or forces)

In our tests (60, 20 and 10 fps, Unity 2022.3 and 6.3) these ways had no change in which bullets hit after a rewind (0 of 84) and no position error. Moved in Update, 2 of 84 hits changed at 60 fps, 8 at 20 fps and 20 at 10 fps.

```csharp
using LogicDev.Retrace;
using UnityEngine;

// Moves the object in FixedUpdate, in step with physics, so it is recorded without
// a frame of lag.
public class FixedStepMover : MonoBehaviour
{
    public Vector3 Velocity = new Vector3(3f, 0f, 0f);
    RetraceObject m_retrace;

    void Awake() { m_retrace = GetComponent<RetraceObject>(); }

    void FixedUpdate()
    {
        // while rewinding, Retrace moves it
        if (m_retrace != null && m_retrace.IsRewinding) return;
        transform.position += Velocity * Time.fixedDeltaTime;
    }
}
```

### Scenes and Scene Changes

- The objects of every loaded scene record with one manager. A manager in a scene loaded later is turned off with a warning; when the first one goes away, it takes over. Objects of scenes added with Additive loading can be rewound too
- Unloading a scene removes the records of its objects: rewinding to before the unload does not bring them back
- **Usual setup** (the manager is in the scene and goes away with it): every scene starts a new recording; you cannot rewind to before the scene was loaded
- **Manager with DontDestroyOnLoad**: the recording goes on across scene changes. Rewinding to before a change brings back only the objects that are left (the objects of the old scene do not come back; the objects of the new scene show the state they had when loaded). Do not put another manager in the other scenes then. To start again in every scene, put a manager that goes away with its scene in each scene
- **Only recorded objects with DontDestroyOnLoad** (for example the player): they go on recording with the next scene's manager (one is created if there is none) from the moment the scene is loaded
- Changing scenes while rewinding gives no error

### Memory and Recording Settings

Every RetraceObject keeps its records for **MaxDuration** seconds (older ones are overwritten), **RecordInterval** apart (1/30 s = 30 records per second, at most one per physics step). Between records the state is blended. Records that can be rebuilt from their neighbours within **PositionTolerance** / **RotationTolerance** are dropped (thinning), so objects that stand still or move in a straight line take very little. The memory is taken in small blocks as the records grow (not all at once at the start) and used again once records are dropped, so it grows during the first MaxDuration seconds and then stays. The RetraceManager Inspector shows the most the scene can take with its settings. Changing MaxDuration or RecordInterval while playing clears what is recorded.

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
| AddRewindBudget(amount), RewindBudget | The rewind budget |
| CurrentTime, OldestTime, ShownTime, RecordedDuration, IsRewinding, IsPreviewing, RewindSpeed, Objects | State |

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
| OnRewindStarted / OnRewindStopped / OnHistoryExhausted | - | Events of rewinds of this object only |

| Member | Description |
|--------|-------------|
| StartRewind(speed), StopRewind(), RewindBy(seconds) | Rewind only this object |
| IsRewinding, ShownTime, RecordedDuration, RecordCount, Manager | State |

### Other Types

| Type | Description |
|------|-------------|
| RetraceBudgetMode | Off, Seconds, Count |
| RetraceEvent | The UnityEvent of the events above |

---

## Performance

Measured with Retrace Pro, which records with the same code, in a Windows IL2CPP build (Unity 2022.3): Rigidbody boxes pushed every physics step (a motion that thinning cannot reduce), 60 fps, physics at 50 Hz. Recording takes about 1 to 1.5 µs per object per record (300 Rigidbodies at 30 records per second: about 0.35 ms), and rewinding about the same per frame (300 objects: 0.34 ms). Memory is at most about 2.6 KB per object per second at 30 records per second (4.3 KB at 50); 300 objects x 60 s: at most about 45 to 49 MB. Objects that stand still or move in a straight line take much less. With Mono, recording and rewinding take about 1.5 times as long. Recording makes no garbage every frame.

---

## Known Limitations

- Unity's physics does not give the same result twice: after a rewind, objects that collide with each other (a falling pile) may move differently than the first time. Objects that touch nothing move exactly as before
- Objects moved in Update are recorded up to one frame late (see "Moving Objects in Step with Physics")
- An object created while recording, rewound to before it appeared, stays in its first recorded state (it is not hidden), and a destroyed object does not come back (spawning and destroying are recorded in Retrace Pro)
- An object that is hidden when the scene starts is recorded from the moment it is first shown: rewound to before that, it stays shown. To bring back the state before it appears, show it at the start and hide it later (Retrace Pro also handles objects hidden at the start)
- Animator triggers, IK done in OnAnimatorIK and materials / colours are not recorded. Animation events are not sent while rewinding
- The Animator, AudioSources and ParticleSystem are recorded only on the RetraceObject's own GameObject (give children their own RetraceObject). Changing the parent of a recorded object while recording is not supported
- Sounds play backward only with Load Type Decompress On Load
- A Rigidbody2D that was sleeping on the ground, rewound there, may wake once at the next physics step (it does not move)
- Unity 6: creating and destroying objects with Instantiate / Destroy again and again makes the managed heap grow a little (a Unity behaviour with components that hold UnityEvents). For many bullets and the like, use a pool (SetActive to reuse objects)
- Raycasts and other physics queries called while rewinding hit the colliders at the positions shown on screen (a Time.timeScale of 0 does not change this)
- Networking is not included: Retrace records and rewinds on the machine it runs on

---

## Demo Scenes

Open `Demo_Retrace_Menu` (`Assets/LogicDevSupport/Retrace/Demo/Scenes/`) and press Play (the menu scene is opened once by itself right after the import, and pressing Play in any demo scene starts from the menu). Click a demo, or use the arrows + Enter, or 1 - 3. In a demo, **Esc** goes back to the menu and **Backspace** restarts it. The menu also shows the demos of Retrace Pro, grayed out ("PRO : in Retrace Pro").

1. **Puzzle** - Rewind a falling stack. **Space** throws the ball, hold **R** to rewind (**Shift** x3), **B** rewinds 2 s at once, **P** preview (**Left / Right** choose the moment, **Enter** go back there, **P / Esc** cancel), **L** rewind budget on / off (3 s), **1** set a bookmark, **2** go back to it. A gauge shows the record (20 s; when it is full the oldest is overwritten)
2. **2D** - Rigidbody2D boxes and a ball: **Space** throws, hold **R** to rewind
3. **Effects** - Animator (windmill), particles (torch), audio (music box, backward while rewinding), SetActive (a lamp that is on at the start and switched off by a ball) and a bridge. Hold **R** to rewind everything, hold **T** to repair only the bridge while everything else keeps going, **C** collapses the bridge again, **L** turns the lamp on again and rolls the ball again

> Note: the demo scripts (`Demo/Scripts/`) are samples of how a game can use Retrace (input, HUD). They are not part of the product: delete the `Demo` folder and Retrace still works.

> Note: the demo scenes use primitive shapes only. A demo using Starter Assets characters is available on the Asset Store page (not included in this package).

---

## Videos

- Setup guide: https://youtu.be/dYh5scbi_Y4
- Overview: https://youtu.be/w3XLe4K6aeY
- Short: https://youtu.be/JNukKeEXA5c
- Retrace Pro: overview https://youtu.be/rEfxRi_GjH0 / short https://youtu.be/gmqtFXqoPB8

---

## Retrace Pro

Retrace Pro has everything in Lite (the same classes, settings and events, with the same names) and adds:

- **Replays and kill cam** - Play any part of the records: slow motion, fast, reverse, pause, seek, step one record, bookmarks, loop. `PlayLast(3)` is a kill cam of the last 3 seconds; afterwards the game goes on as before. On the original objects or on copies
- **Ghosts** - A recorded run as a see-through copy that races you (Built-in, URP and HDRP), in step with rewinds and replays
- **Save clips** - To a file, or as bytes for your own save system, PlayerPrefs, a server or WebGL
- **Your own values** - `[Retraceable]` on a field (HP, ammo, timers), `IRetraceState`, and `AddState` for scripts you cannot change
- **More recorded data** - Objects created and destroyed (Instantiate / Destroy come back with a rewind), Renderer on / off, NavMeshAgent
- **Debug view and dev panel** - Recorded paths in the Game view, a monitor (memory, record time), a replay seek bar and a tuning tab (development only)
- **Memory readouts in code** - Memory in use and at most, record time
- **Four more demos** - Stealth (NavMeshAgent guards, your own state), Kill Cam, Race (a ghost saved to a file) and Recording settings

https://assetstore.unity.com/packages/slug/424450

**Moving from Lite to Pro**: Retrace Pro can be imported on top of Lite. Both use the same folder (`Assets/LogicDevSupport/Retrace/`), the same class names and the same file identities, so the Lite files are replaced and the scenes and settings you made with Lite keep working. To start clean, you can also delete the Lite folder before importing (back up any files you edited inside it first). Do not import Lite after Pro: it would put older files back.

---

If you find this asset useful, please consider leaving a review - it really helps!

Leave a review here (via the Reviews tab):

https://assetstore.unity.com/packages/slug/417124
