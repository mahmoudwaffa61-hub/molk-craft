# Molk Craft: portal build with rewarded ads

File: `molk-craft-portal-adbuild.html` (258,836 bytes)
Built from the live `index.html` of 2026-12-22 (250,849 bytes, md5 `da119711088ec5f856fbb4f76c71c927`).
The live game file was not modified. This is a separate file for HTML5 portals.

## What changed (additions only, 255 lines, nothing removed)

1. **AdBridge module** (one block, above the game state section)
   - `AdBridge.isAvailable()`, `AdBridge.isTest()`, `AdBridge.isBusy()`, `AdBridge.showRewarded(onComplete)`.
   - Picks a provider in this order: Playgama (`window.bridge.advertisement`), GameDistribution (`window.gdsdk` + a gameId), mock.
   - `showRewarded` takes a lock, so a second call while one ad is in flight returns `false` and is ignored. Each call produces exactly one result.

2. **Adapters**
   - **Playgama**: `bridge.advertisement.showRewarded()`, listens for `bridge.EVENT_NAME.REWARDED_STATE_CHANGED` (falls back to `'rewarded_state'`). `rewarded` grants, `closed` and `failed` do not. `isRewardedSupported === false` disables the button.
   - **GameDistribution**: `gdsdk.showAd('rewarded')`; the reward is granted only on `SDK_REWARDED_WATCH_COMPLETE` from `GD_OPTIONS.onEvent`. `SDK_REWARDED_WATCH_SKIPPED` and a rejected `showAd` grant nothing. A resolved `showAd` promise without the reward event waits 900 ms and then counts as closed, so the promise alone never pays out.
     - `AD_CONFIG.gameDistributionGameId` is empty by default. When set, the SDK script is loaded once at startup, as GameDistribution's docs require.
   - **Mock** (no SDK: local file, GitHub Pages, plain browser): a short full-screen "test ad" with a countdown and a skip button. It is labelled `إعلان تجريبي · مش إعلان حقيقي` / `TEST AD - not a real ad`, and logs `[AdBridge] TEST MODE` to the console.

3. **Coins**
   - Granted in one place only, after `status === 'rewarded'`: `coins += AD_CONFIG.reward` (50), then `save()` and `refreshShop()`.
   - Nothing is granted on close, skip, error, no-fill or unavailable.

4. **UI** (skins shop, under the coin balance)
   - Gold button: `اتفرج على إعلان` + `50 كوينز` with the coin dot, matching the shop's existing style.
   - Disabled while an ad is loading, and when no provider is available.
   - Status line under it reports the outcome (rewarded, closed early, failed, no fill).
   - Coin balance updates in place (`#coinBal`, `#skinsBtn`) because it goes through the existing `refreshShop()`.

5. **i18n**: 9 new keys in Arabic and English through the existing `I18N`/`t()` system (`I18N6`, merged like the earlier I18N2..I18N5 blocks). Other languages fall back to English, as the game already does.

## Deliberately not done

- No interstitials. Playgama's published portal requirements include them, so **this build is not Playgama-compliant on its own** and must not be described as such.
- No pre-roll or mid-roll ads: GameDistribution asks for both, and that is a product decision, not a wiring one.
- No gameId, account, terms acceptance or deployment.
- Ads only run from the shop screen, which is outside gameplay, so the match is never interrupted.

## Verified (headless Chrome, mock path and fake SDK objects)

50 checks, 0 failures, both over http://localhost and from `file://`:

- rewarded ad: +50 coins exactly once, balance shown in the shop, saved to localStorage;
- three rapid clicks and a direct `AdBridge.showRewarded()` call during an ad: one grant, second call refused;
- button disabled with the loading label while an ad runs;
- close, fail and no-fill: no coins, button usable again, mock overlay removed;
- a second ad later grants again (one grant per ad, not per session);
- Arabic and English labels, RTL preserved;
- buying a skin still deducts its cost, the skin is owned and equipped;
- with no SDK and the mock off: button disabled, `showRewarded` returns `false` and grants nothing;
- fake Playgama bridge: `rewarded` grants, `closed`/`failed` do not, a late `closed` after `rewarded` does not double-grant, `isRewardedSupported=false` disables the button;
- fake `gdsdk`: `showAd('rewarded')` called, `SDK_REWARDED_WATCH_COMPLETE` grants, `SDK_REWARDED_WATCH_SKIPPED` does not, resolved promise without the event does not, rejected promise does not;
- a match still starts, kills count, pause works, title intact.

## Not verified

- A real Playgama or GameDistribution ad. No portal account, no gameId and no inventory here, so both adapters were tested only against fake SDK objects that follow the published APIs.
- Real device touch behaviour; the button uses a normal click handler.
- Whether GameDistribution's SDK actually assigns `gdsdk` as `window.gdsdk` in every host page (their docs assume it).

## To go live on a portal

1. Playgama: upload the file, let Playgama inject the SDK. Interstitials still need to be added before it can pass their requirements.
2. GameDistribution: put the dashboard gameId into `AD_CONFIG.gameDistributionGameId`, turn on the rewarded flag for the game in their panel, and upload.
