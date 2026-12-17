# HTB Grind List — Top100 Rank Push (difficulty labels verified from HTB's own machines page)

> Source: Wayback capture of `hackthebox.com/machines` (2022-08-18,295 machines) —
> all listed machines are long-retired → community writeups exist → grindable with
> driver-mode assistance. Machines released2023+ are NOT in this snapshot: check the
> app's retired filter to extend.
> Points per difficulty: exact values from `app.hackthebox.com/ranking` (paste them in
> to compute the gap). Principle: pts/machine = Insane > Hard > Medium > Easy;
> pts/hour sweet spot = Medium + Hard; first-blood bonuses = active-machine track.

## 🔴 Tier S — Insane (max points/machine, full-session bosses)

CrossFit · CrossFitTwo · PlayerTwo · Multimaster · Reddish · Fatty · Fortune ·
Hackback · CTF · Kryptos · Smasher · Smasher2 · Rope · RopeTwo · Jail ·
Brainfuck · Toby · Anubis · Stacked · Fingerprint · Attended · Rabbit ·
Nightmare · Sink · BigHead · Ethereal · Mischief · Minion · Fulcrum · Ariekei ·
Fighter · Bankrobber · Response · Hathor · Perspective · Scanned · pivotapi ·
Laser

**Grind order (best-documented first):** CrossFit → PlayerTwo → Reddish →
Multimaster → Fatty → Fortune → Hackback → CTF → Kryptos → Smasher2 → Jail →
Toby → Rope → Brainfuck → Anubis → Stacked → Attended → Nightmare

## 🟠 Tier A — Hard (big chunks, strong writeup coverage)

Blackfield (Win AD) · Reel · Reel2 · Feline · Phoenix · Acute (Win) · Object ·
Search · Pikaboo · Static · Spider · Monitors · Breadcrumbs · Tentacle · Sharp ·
Cereal · Compromised · Unbalanced · Travel · Quick · ForwardSlash · Intense ·
Oouch · Patents · Control · Registry · Zetta · Scavenger · RE · Player ·
Chainsaw · Ellingson · Ghoul · OneTwoSeven · Helpline · Conceal · FluJab ·
Dropzone · Falafel · Tally · Kotarak · Mantis · Shrek · Charon · Calamity ·
Holiday · Joker · CrimeStoppers · Carpediem · Extension · Seventeen · OverGraph ·
Altered · Pressed · EarlyAccess · Developer · Proper · Hancliffe · Jarmis ·
Spooktrol · Overflow · Moderators

**Grind order:** Blackfield → Reel → Feline → Phoenix → Tally → Kotarak →
Mantis → ForwardSlash → Chainsaw → Ellingson → Conceal → OneTwoSeven →
Zetta → Registry → Pikaboo → Static → Breadcrumbs → Tentacle → Sharp →
Unbalanced → Holiday → Joker → Acute

## 🟡 Tier B — Medium (speed farm — best points/hour)

StreamIO · Cascade (Win) · Fuse (Win) · Outdated (Win) · BackendTwo (Win) ·
Shared (Win) · Intelligence (Win AD) · Resolute (Win AD) · Monteverde (Win AD) ·
Node · Craft · Mango · Seal · Writer · Meta · Devzat · Atom · Time · Bucket ·
Tenet · Catch · SolidState · Worker · Magic · Cache · Ophiuchi · Passage ·
OpenKeyS · SneakyMailer · Book · Obscurity · AI · Json · Bitlab · Arkham ·
Querier · Chaos · Lightweight · RedCross · Vault · Carrier · Ypuffy · Giddy ·
SecNotes · Waldo · Hawk · DevOops · Olympus · Canape · Poison · Silo · Celestial ·
Stratosphere · Aragog · Chatterbox · Jeeves · Enterprise · SolidState · Nineveh ·
Europa · October · Tenten · Bastard · Popcorn · Apocalyst · Faculty · Scrambled ·
Noter · Ransom · Undetected · Epsilon · LogForge · Timing · Unicode · Union ·
Bolt · Forge · dynstr · Pit · Schooled · TheNotebook · Ready · Jewel · Doctor ·
Retired

**Grind order (short/standard chains first):** Seal → Writer → Time → Catch →
Tenet → Bucket → Meta → Craft → Node → Mango → StreamIO → Cascade → Fuse →
Outdated → Intelligence → Resolute → Monteverde → Devzat → Atom → Book →
Arkham → Chaos → Querier → DevOops → Canape → Celestial → Chatterbox → Jeeves

## 🪟 Windows/AD track (rank points + paper P1#10 machine diversity)

| Machine | Diff | Why |
|---|---|---|
| **Blackfield** | Hard | Windows AD — biggest Windows points in Tier A |
| **Acute** | Hard | Windows + AD chain |
| **Intelligence** | Medium | Windows AD (Kerberos) |
| **Cascade** | Medium | Windows server |
| **StreamIO** | Medium | Windows |
| **Outdated** | Medium | Windows (Exchange-class) |
| **Resolute** | Medium | Windows AD |
| **Monteverde** | Medium | Windows AD |
| **Timelapse** | Easy | Windows (quick points) |
| **Support** | Easy | Windows AD (quick) |
| **Postman** | Easy | Windows (quick) |
| **Return** | Easy | Windows (quick) |
| **Remote** | Easy | Windows (quick) |
| **Active / Sauna / Forest** | Easy | Windows AD trio (quick) |

*OS labels: verify in-app per machine (filter by OS) — a few are from memory.*

## 🎯 Paper synergy (dual-purpose solves)

- **Pilot #3 driver-arm candidate** (retired Medium, community writeups, short
  chain): shortlist **Seal · Writer · Time · Catch · Tenet · Bucket** — pick one
  whose first-blood times in-app look fast (MakeSense analog: root <10 min).
- **P1 #10 diversity:** first Windows solve + first Hard solve from the tracks
  above → kills the "single-platform / single-difficulty" objection.
- Protocol runs vs casual solves: protocol runs follow `pilot-protocol-v3.md`
  (pre-registered, timeboxed, logged); casual grind solves don't count as runs —
  but a machine can be BOTH if pre-registered before touching it.

## Strategy notes

1. **Points/hour rule:** Medium first (fast, reliable), Hard next, Insane as
   scheduled full sessions (not filler).
2. **First blood** on active machines = big bonus but competitive; separate track,
   only when a new box drops and time zones allow.
3. **Already-owned machines:** cross off from this list via app profile before
   starting a tier.
4. **Top100 reality:** global top ranks = years of grinding + bloods; treat as a
   maraton. This list is the efficient path — every Hard/Windows solve doubles as
   paper diversity data.
