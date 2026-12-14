# Neko Cats: Why the Same Cats Keep Coming

The cat (Neko) Easter egg is AOSP code (Android 7, 11, 12 and 13). A common
complaint is that "the same 3 cats keep coming and nothing else". That is not a
rendering bug — it is how the egg works by design, plus one probability detail
specific to this app. This page explains the mechanics and how to get new cats.

## How a cat visit works

Neko runs as a periodic `JobScheduler` job. When the job fires and food is
loaded, the food is eaten and a cat arrives:

- No cats yet → a **new** cat is always created (your first cat).
- Otherwise, a probability decides the outcome:
  - hit `new_cat_prob` → a **new** cat appears;
  - miss → a **random cat from your existing collection** returns.
- A cat's look is generated deterministically from a random seed (`Cat.java`).

So with only a few cats collected, most visits are *returning* cats by design.

## New-cat probability per Android version

| Egg | New-cat probability | Out-of-range food fallback | "0% new cat" trap |
|-----|---------------------|----------------------------|-------------------|
| Android 7 (Nougat) | Food Bits / Fish / Chicken / Treat → **5 / 35 / 65 / 90 %** | fixed **50 %** (unreachable via UI) | No |
| Android 11 (R) | Food table, else water level | `waterState / 2 / 100` | **Yes** |
| Android 12 (S) | Food table, else water level | `waterState / 2 / 100` | **Yes** |
| Android 13 (Tiramisu) | Food table, else water level | `waterState / 2 / 100` | **Yes** |

### Android 11 / 12 / 13: the water-bowl fallback

The app's quick-settings "refill" action writes `foodState = 11`
(`NekoControlsService.kt`). The AOSP food table only covers 0–3
(`{0, 5, 35, 65, 90}`), so the code falls back to the **water level**:

```java
final float new_cat_prob = (food < probs.length) ? probs[food] : waterLevel100;
```

where `waterLevel100 = waterState / 2` (the water slider ranges 0–200 and
defaults to **0**):

- water = 0 → new-cat probability **0 %** → every visit returns an existing cat
  (the "always the same 3 cats" symptom);
- water = 100 → **50 %**;
- water = 200 → **100 %** (always a new cat).

### Android 7 (Nougat)

There is no water bowl. Food is chosen from the tile dialog (Bits / Fish /
Chicken / Treat), with new-cat probabilities 5 / 35 / 65 / 90 %, and the cat
arrives 15–120 minutes later depending on the food. The cheapest food (Bits)
means 95 % of visits are returning cats, which *feels* like the same cats — but
new cats do appear, and better food raises the odds immediately.

## Why two "different" cats can look identical

Body color is drawn from weighted tables: black / white / gray / brown make up
≈ 64 % of all cats. Two different seeds often produce cats that look almost the
same, so a genuinely new cat may be indistinguishable from one you already have.

## Seed randomness (fixed in v5.8.1)

All four Neko eggs share the seed generator `CatRandom`. The old implementation
seeded one `kotlin.random.Random` per process from a single UUID: the whole seed
sequence was deterministic and replayable across process restarts (each Neko job
wakes a fresh process), so the same seeds — and the same-looking cats — could
repeat. Since v5.8.1 (`4a25b782`) every new cat gets a truly fresh seed
(`SecureRandom` plus time mixing).

## Verified on emulator

Forced `JobScheduler` runs against the real `onStartJob` path (API 37
emulator, v5.8.2 debug build) logged the probability directly:

| food | water | logged `new_cat_prob` | result |
|------|-------|----------------------|--------|
| 11 | 0 | 0.0 | `A cat has returned` (repeat) |
| 11 | 100 | 0.5 | new cat |
| 11 | 200 | 1.0 | new cat |

(The first run with an empty collection always creates a new cat — the new-cat
branch is forced when there are no cats yet.)

## Getting new cats

- **Android 11 / 12 / 13:** raise the water bowl to the maximum (200) and keep
  refilling the food bowl — the new-cat probability goes to 100 %.
- **Android 7:** feed Chicken (65 %) or Treat (90 %) instead of the cheapest Bits.

These are AOSP rules; the app intentionally keeps the original behavior
unmodified.

## Water bowl: tap to randomize

The Android 11 / 12 / 13 water bowl uses `ToggleRangeTemplate` instead of the
AOSP `RangeTemplate`, so the Device Controls card supports both gestures:

- **Drag** the card left/right to pick an exact level (the original behavior).
- **Tap** the card to jump to a random level (a multiple of 10 mL, 10–200).

Tapping is useful where the panel does not forward the drag gesture — some OEM
panels (e.g. MIUI/HyperOS) render the third-party card but ignore horizontal
drags, which would otherwise leave the level stuck at its default of 0 and the
new-cat probability at 0 %.
