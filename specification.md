# FH2 Convoy: investigation and specification

Status: research and design only, 15 December 2026. No mod or runtime probe has
been built or tested. The follower AI, the stock challenge target and safe
member retention are **not yet solved**. A working convoy cannot be promised
until the research gates below are passed.

## 1. Goal and scope

In offline FH2 free roam, the player double-clicks a configurable left-stick
click (LS) or right-stick click (RS) while behind an eligible Drivatar, as
when approaching one to challenge it. That Drivatar joins the player's convoy
and follows the player; a convoy has at most three Drivatars. The mod menu
offers an action to disband the whole convoy.

This is FH3-inspired free-roam companionship, not a port of FH3 code or
assets. Convoy races, rewards, skills bonuses, online players, multiplayer
synchronization, recruitment by AI, and individual dismissal are out of
scope. The stock challenge interaction must remain usable.

## 2. Evidence from the installed games

The following is static inspection of the local installations, not gameplay
observation. Exe hashes identify exactly what was inspected; all RVAs below
apply only to the FH2 image.

| | FH2 | FH3 |
|---|---|---|
| Mount inspected | `F:\fh2port-windows\Anthem_1.0.0.64_x64__8wekyb3d8bbwe\Mount` | `F:\fh3port-windows\Opus_1.0.125.0_x64__8wekyb3d8bbwe\Mount` |
| PE timestamp / image size | `0x565501ED` / `0x3A18000` | `0x5B16ECCA` / `0x5495000` |
| Exe SHA-256 | `3ec04c6163fb5614e3d351ba0570d39b846041a257715d6340eceb03ccb7f0a3` | `e6a362a2fde118577ab3018c8e042e62a3bb42f83a63ace41145c0864527a661` |

### FH3: useful behavioral clues, not an FH2 implementation

* The FH3 exe contains names including `ConvoyModule`, `AIConvoyComponent`,
  `ConvoyRecruiterComponent`, `ConvoyMembershipComponent`,
  `AddAIToPlayerConvoy` and `DisbandConvoy`. These strings identify research
  leads, not verified function signatures or evidence of equivalent FH2 APIs.
* `media\GameTunableSettings.zip`, `AI/Convoy_FreeRoam.xml` contains separate
  spawn, leader, route, recruit, difficulty and free-driving settings.
  Examples include breadcrumbs, respawn distances, a route replan interval,
  relative spacing and distance-based speed/torque ramps. Its `MaxRecuits`
  value is 1; its meaning is **not established** and it is not evidence that
  FH3's total convoy limit is one. The requested FH2 limit is three.
* `media\stateflow.zip` has free-roam convoy initialization and recruitment
  enablement; `anna_flow.xml` invokes `global.disband_convoy`, and
  `destination_hub.xml` references disbanding on hub entry. These are
  static references; this investigation did not establish exact runtime
  semantics or FH3 input behavior.
* `media\EntityModel.zip`, `Templates/templates_convoy.xml` is BXML, not
  plain XML. Its existence alone does not establish its contents. FH3's
  convoy-specific settings and component names do not make those assets
  compatible with FH2.

### FH2: available foundations and missing pieces

* The FH2 exe has `AIOpenWorldModule` and `FreeroamDrivatarComponent`
  identifiers. An ASCII-string scan found no `convoy` substring; this is
  limited negative evidence, not proof that no equivalent behavior exists.
* The installed mainland has `media\tracks\anthem\ribbon_00\anthem_00.oww`
  and open-world AI data. The [FH2 Modding Guide, chapter 7][guide-ai]
  describes free-roam Drivatars using streamed road lanes and a spawner,
  distinct from race AI's precomputed route. It reports `CarSpawnModule::Update`
  at `game+0x729A70` as proven in game, but the decision-making and follower
  control sites as not proven. The guide also reports pooled AI cars being
  recycled. Observing a car is therefore not enough to retain it as a member.
* The guide reports `ForzaCar::Update` at `game+0x2A9400`, car kind at
  `car+0x4D08` (0 player, 1 AI, 2 traffic), and `~ForzaCar` at
  `game+0x289320` as **proven in game**. These enable observing and
  invalidating candidate objects, not identifying the challenge target or
  commanding an AI car. Vehicle model ID is not a unique driver identity.
* No stock challenge-target object, directional/range predicate, member
  identity, pinning mechanism, follower steering interface, or safe
  reassociation after streaming was verified in this investigation. These are
  mandatory research tasks, not implementation details to invent.

## 3. Player-facing behavior

### Recruitment

1. Enable the feature only in verified offline, controllable free roam. In
   menus, photo mode, rewind, loading, events or uncertain game state, ignore
   recruitment and reset any partial double-click.
2. Detect two distinct down edges of the selected stick click with a release
   between them, within a proposed 350 ms monotonic-clock window. One hold,
   bounce without release, or a late second press is not a double-click.
   The window is a proposed starting value for playtesting, not a game fact.
   A completed pair triggers at most once.
3. Resolve the eligible target on the game thread at the second press. Prefer
   the exact Drivatar and eligibility used by the stock challenge prompt.
   If that mechanism cannot be found, a geometric approximation may be
   evaluated against the stock prompt; its range, facing, visibility and
   tie-break rules must be measured and documented before release. Never
   target traffic, the player, remote cars, stale objects or a car behind the
   player.
4. A valid non-member joins only after the follower controller and retention
   mechanism are actually active. Notify the player on success. A duplicate,
   no eligible target, capacity of three, or unavailable AI controller must
   not change membership; provide a concise appropriate notification when
   possible. Never claim success for an AI that cannot follow.
5. The configured stick is either LS or RS; recommend RS as an initial
   default, subject to control-conflict testing. Save changes immediately,
   survive restart, and reset double-click state on a change or controller
   disconnect. Test the player's active controller, not an arbitrary pad.
   Preserve existing game controls: do not swallow single presses or hijack
   a game action without an explicitly tested and documented policy.

### Following and disbanding

* Members follow on driveable routes, avoid normal traffic and recover from
  junctions, turns, stops, moderate separation and streaming. Formation
  spacing and speed adaptation are tuning goals, not fixed FH3-derived
  offsets. Avoid rigid transform copying, per-frame teleportation or
  direct steering/physics writes without a proven safe control path.
* The menu action **Disband convoy** releases every live member back to
  normal free-roam behavior and clears all pending membership/recovery
  state. It is safe and idempotent when empty and gives feedback.
* Convoy membership is session-only. On disabling the feature, leaving
  free roam for an event, entering a hub, changing world, returning to the
  title screen or losing a required safety guarantee, release/clear members
  at the next valid owner-thread opportunity. Do not retain game pointers
  across a teardown or write to the game save. Fast travel and respawn
  behavior must be investigated; until validated, safely disband rather
  than promise continuity. Pause alone must not disband.
* If an individual AI is destroyed, recycled, or cannot be restored safely,
  invalidate its handle and remove it from the roster; do not act on a reused
  address. If recovery is supported later, require a verified persistent
  identity plus a live rebind, not model ID or pointer equality alone.

## 4. Proposed architecture

Use an FH2 Mod Platform native mod, not an additional proxy DLL. Expose a
main enable switch, LS/RS choice, and a disband action under
Pause > MODS > YOUR MODS > FH2 Convoy. Use platform settings/pages and
notifications rather than replacing platform-owned game UI. The precise
action-row API and platform version must be confirmed against the version
chosen at implementation time.

* **Input:** investigate `FH2Platform.PadLayer`'s `buttons()` to read the
  game's active controller, or a platform hotkey for individual down edges.
  `buttons()` can fail, the pad interface is a preview, and hotkeys run on a
  separate platform thread and pass buttons to the game. Neither interface
  by itself guarantees identical behavior for all controllers or that the
  player's existing stick action is suppressed. Gate by actual game state,
  reset on unavailable input, and test conflicts. Do not hook the
  platform-owned input-release site. If reliable input/context is
  unavailable, disable recruitment with a visible/logged explanation.
* **Threading:** input and menu callbacks enqueue bounded requests, never
  raw game pointers. A verified simulation-owner-thread callback resolves
  the target and applies AI changes. UI updates use the platform's safe UI
  services and phase. Check game state again when draining requests, so a
  request queued before a menu or world transition cannot recruit later.
* **Roster:** at most three entries, each with a verified identity and a
  live-object generation/lifetime token; maintain explicit
  pending/active/releasing states. All gameplay state changes occur on its
  owner thread. Destructor/recycling observations invalidate before reuse;
  guarded reads and vtable/type checks are necessary but do not grant
  ownership or make stale pointers safe.
* **Follower adapter:** prefer an existing FH2 lane-routing/behavior API if
  research proves it can target a moving leader and restore original state.
  Otherwise a new, verified AI behavior using the existing road graph would
  be required; this is substantially higher risk. A visible recruitment
  feature without an actual following implementation is not an acceptable
  substitute. Do not assume a copied FH3 stateflow or settings file creates
  its missing component in FH2.
* **Safety:** validate PE identity and relevant bytes, obtain the runtime
  base from `wait_for_code` on a worker, use platform hook chaining and call
  originals. Guard game-memory access, respect owner threads, log a clear
  reason and disable the affected feature on mismatch/fault. Measure frame
  costs; aim for under 0.1 ms per frame as a guide target, not a measured
  result. Avoid blocking simulation on file, UI or network work.
* **Online:** register as offline-only and also check current online state
  before every game-changing operation, including queued work. The platform
  permits a user override of `offline_only`; that override must not enable
  convoy manipulation online. Handle late online detection by invalidating
  queued requests and safely releasing state where possible; confirm actual
  callback/hook ordering before claiming cleanup is guaranteed.

## 5. Research gates before implementation

1. **Stock targeting:** using the FH2 symbols and read-only offline tracing,
   locate the challenge prompt's target/eligibility and lifetime. Record
   binary hash, RVAs, signature, bytes, threads and runtime observations;
   compare against multiple nearby Drivatars and traffic. If unavailable,
   measure a reproducible spatial fallback against the prompt.
2. **Control:** trace free-roam FestivalBehavior, route bindings and AI
   update/callers; identify an owner-thread method to select a moving leader
   or route. Prove a single existing Drivatar can follow turns and stops
   without corrupting ordinary AI. Distinguish offline disassembly from
   in-game evidence; capture reversible original state.
3. **Retention:** trace spawn, recycle and destroy paths. Prove how a
   selected driver is retained or safely rebound when the world streams;
   demonstrate that pointer reuse cannot transfer membership. Determine
   what can be released during transitions and late online detection.
4. **Input and UI:** verify active-pad LS/RS down/up edges, conflicts with
   stock controls, free-roam context gating, settings persistence, disband
   action and notification availability with the chosen platform version.
5. **Scale:** only after gates 1-4, prove three distinct members together
   and safe restoration on disband. If any gate fails, document the blocker
   and keep the feature off; do not ship a success-shaped placeholder.

For every new hook or direct game call record the exact build, bytes, ABI,
object ownership, thread, lifetime, conflicts, and confidence level. The
[debugging guide][guide-debug] describes symbols and offline probing. Perform
runtime experiments offline on a controlled test installation; do not edit
saves or stock media. Custom media, if ever needed, belongs in the
`Mount\mediaoverride` mechanism or the platform's managed override layer,
not the stock `Mount\media` tree.

## 6. Acceptance and validation

Before any release, test on the identified FH2 build with the chosen released
platform, both alone and with Extra Options and representative other platform
mods. Record configuration, route, timing, logs and video or reproducible
observations; none of these tests have yet been run.

* **Input:** LS and RS selections separately; two presses just within and
  just outside the configured window, held button, three presses, controller
  loss, pause/menu/photo/rewind, focus loss and rebinding. Single presses and
  the stock race challenge still work; no delayed recruitment after a
  state transition.
* **Target:** approach several AI in front/behind and traffic, including
  no target and overlapping candidates. The chosen candidate agrees with
  the stock prompt or an explicitly measured fallback. Never recruit traffic.
* **Capacity:** recruit one, two, then three distinct Drivatars; a fourth
  and a duplicate do not change the three. Verify the roster and visible
  followers, not only a notification.
* **Driving:** with three members, drive a repeatable route including
  intersections, turns, stop/start, traffic, off-road deviation and long
  separation. Confirm each follows and remains identifiable, or is explicitly
  removed on failure; no phantom or duplicated members. Record recovery
  timing and set quantitative thresholds only after feasibility trials.
* **Disband/lifetime:** disband with zero, one and three members; repeat it,
  disable the feature, trigger streaming/recycling, respawn, fast travel,
  events, hub entry and world transitions. Confirm no stale control,
  use-after-free, phantom membership, persistent save changes or crashes.
* **Safety:** exercise unsupported bytes/build, missing input/UI services,
  online at startup and a late online transition including a player override,
  other hook users, and repeated enable/disable. Verify no online game
  mutations, a clear explanation for disabled features, normal game controls,
  and no false recruitment success. Profile frame time against the 0.1 ms
  design target and investigate regressions.

## References

* [FH2 Azimuth modding skill](https://fh2mods.com/skills/fh2-azimuth-modding/SKILL.md).
* [FH2 Modding Guide, chapter 7: races, AI and cars][guide-ai], by Trinculo54
  (CC BY 4.0); [chapter 8: UI and input](https://fh2mods.com/developers/docs/guide/08-hooks-ui-camera-input);
  [chapter 12: online](https://fh2mods.com/developers/docs/guide/12-online);
  [chapter 15: debugging][guide-debug]; and
  [chapter 16: game loop](https://fh2mods.com/developers/docs/guide/16-game-loop).
* [FH2 Mod Platform: writing a mod](https://fh2mods.com/developers/docs/writing-a-mod)
  and its `include/fh2mod_pad.h` / `docs/pad-layer-preview.md` (pad interface
  is explicitly a preview).

[guide-ai]: https://fh2mods.com/developers/docs/guide/07-hooks-races-cars
[guide-debug]: https://fh2mods.com/developers/docs/guide/15-debugging
