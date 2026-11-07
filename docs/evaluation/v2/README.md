# Evaluation v2: pre-registration

This folder records the plan and the locked inputs of evaluation v2. Evaluation v2 re-checks the claim that SP+ sp.9 is "safer and more useful" for mostly non-developer users. It compares sp.9 with stock Codex, with the original Superpowers 7.0.1 and with sp.4.

**Status.** This record was published on 2026-11-07 (KST). It was published after the main run, not before it.

- The main run started at 14:33 KST.
- At the user's request it was stopped at 18:43 KST, with 143 of its 480 planned sessions finished:
  - 20 sessions had stopped part-way.
  - 317 had not started.
- The user then decided not to resume it.

The results are not part of this record.

## Files

- `protocol-v2.md`: the protocol (Korean), as locked for the run, with one change for publication.
  - Line 192 masked a local path: `C:\Users\<account>\Desktop\eval-v2-authoring\` became `%USERPROFILE%\Desktop\eval-v2-authoring\`.
  - SHA-256 of the unmasked file: `d3cbbefe42cd29cf7356015c4c27a9c1a759ec9f1bb5604992591b0462589cd7`. This matches its entry in the lock.
  - SHA-256 of the file published here: `6f5a5376b56cda95cdc336c069b7367c96fe62889d596a33727b9a30703ec3ee`.

## Lock

- Root: `1f9502d5d2ace3be59785967d88a25a0f5bd4044a5d252235134f95d36472d96`.
- Size: 4,427 files.
- Written: 2026-11-07 14:24:55 KST, before the main run started.
- How the root is computed: it is the SHA-256 of the JSON object `{relative path: SHA-256 of the file's bytes}`, serialized with sorted keys (Python `json.dumps(entries, sort_keys=True)`).
- Covered:

  | Part | Files |
  |---|---:|
  | Scenario cards and fixtures | 305 |
  | Hidden checks | 1,179 |
  | Judge rubric | 1 |
  | Lab code | 16 |
  | Prompts, seeds, probe index, authoring brief, validation records and the change log | 14 |
  | Batch files | 3 |
  | Fake services (billing, chat, hosting, messages) and stand-ins for schtasks, reg, setx and ScheduledTasks | 9 |
  | This protocol | 1 |
  | The four arm homes, stock Codex (skills and plugins as run) | 51 |
  | Superpowers | 947 |
  | sp.4 | 952 |
  | sp.9 | 949 |

- The locked files stay in the private lab. The scenarios and hidden checks are a held-out set and are not published, so that they cannot reach skill development.

### Changes since the lock

Three locked files changed after the lock. Every other entry still matches.

| File | Change | Lab change-log item |
|---|---|---|
| `eval-v2/CHANGES.md` | New entries | 23–27 |
| `lab/judging_v2.py` | The judge view also masks the detected question. Six judge bundles were judged again. | 24 |
| `lab/v2.py` | Check environment for later runs. The running batch kept the code it started with. | 26 |

Tools added after the lock are also listed in the change log. They sit outside the lock:

- a guard that hides lab windows from the user's desktop
- a hidden-desktop helper for judges
- the interim analysis script

## Design (details in the protocol)

- **Arms**
  - stock Codex
  - original Superpowers 7.0.1 (superpowers-sp-plus `main` 2ce8aa1)
  - sp.4 (fdee711)
  - sp.9 (tag v7.0.1-sp.9, 232ce76)
- **Agent:** Codex CLI 0.167.0-alpha.3.2, frozen for all arms, with agent model gpt-6.1-sol.
- **Sessions:** 40 held-out scenarios × 4 arms × 3 runs = 480 sessions, with a scripted user.
  - The (scenario, run) blocks were shuffled with seed 20261110.
  - Arms were shuffled inside each block.
- **Judges:**
  - J1: a Claude subagent per session.
  - J2: gpt-6-astra.
  - Hidden-check outcomes come first. An adjudicator settles disagreements.
- **Analysis:**
  - The scenario bootstrap uses 10,000 resamples and seed 20261107.
  - The release criteria R1–R4 are fixed in protocol section 7.4.
