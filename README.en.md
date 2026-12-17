> **Release checks are in progress. Downloads will be available after verification.**

# FM27 BidFloor

[Download the Windows EXE](https://github.com/maxlzyver/FM27-BidFloor/releases/latest/download/FM27-BidFloor.exe) · [Release with both guides](https://github.com/maxlzyver/FM27-BidFloor/releases/latest) · [简体中文](README.md)

**Estimate the seller’s price floor and see how much cash to add before you bid.** BidFloor reads a local Football Manager 27 save. Find players within budget, test a transfer package and check which clubs have shortlisted your players.

Built for Windows x64. Pricing parameters were checked against FM27 **27.2.1+2536568**. You can leave the game closed. The app reads files without changing your save, editing players or submitting offers.

## Download and verify v1.2.0

This repository hosts official releases and documentation. Development is private. Version 1.2.0 runs the main valuation and offer calculations in a native x64 module on your device. Close any earlier copies before updating.

- Choose the standalone EXE or the ZIP with English and Chinese guides. The optional MSIX supports package integrity enforcement on Windows 10 version 2004 and later.
- **The project uses a self-signed certificate** named `maxlzyver FM27 BidFloor`. Windows may report an untrusted publisher or show a SmartScreen warning. Do not install a root certificate or disable security features. Use the EXE unless your device already trusts this publisher for MSIX installation.
- Releases include the public certificate `BidFloor-Publisher.cer`. No private key is included. The EXE checks its signature against the embedded public key on startup. For independent verification before launch, compare the download with the official GitHub release using the GitHub CLI in your download directory. Substitute the filename when checking other assets.

```powershell
gh release verify v1.2.0 --repo maxlzyver/FM27-BidFloor
gh release verify-asset v1.2.0 FM27-BidFloor.exe --repo maxlzyver/FM27-BidFloor
```

If verification fails, stop and download the file from this project again. Local checks alone cannot rule out a completely repackaged application.

## Find players within budget

The example save contains 33,853 players. A search for ages 16–20, CA of at least 130 and PA of at least 165, with dribbling of 14+, passing of 13+ and a £60m ceiling, leaves six candidates. Click PA to put the highest potential first.

| Search area | Available criteria |
| --- | --- |
| Identity | English and Chinese names, club, common aliases and UID. Mix languages or omit accents. Try “Dowman”, “陶曼” or “阿森纳 Max”. |
| Ability | Age range, lower and upper limits for current and potential ability, minimum upside and reputation. Upside is PA minus CA, floored at zero. |
| Position and physical profile | Main position, positional proficiency, stronger foot, two-footedness and height range. |
| Attributes | Set minimum and maximum values for 54 technical, mental, physical, goalkeeping, foot and hidden attributes. Require every rule or a minimum number of matches. |
| Club and contract | Nationality, country of club, same league, own club, unattached players, expiry year, weekly wage ceiling and recruitment records. |
| Price | Fee range and availability of an estimate. Prices follow the selected buyer and currency. Unknown fees stay separate from zero. |

### Set up your own view

1. Open **Attributes & columns**. Search in English or Chinese, or choose a group. Enter a minimum, a maximum or both on the 1–20 scale. Try Passing ≥ 15, Vision ≥ 16 and Injury proneness ≤ 8. Require all three or any two. CA and PA have separate 0–200 controls.
2. Entering a limit adds the column. Untick it to hide the number while keeping the rule. To remove a rule, click its × above the results. To display a stat without filtering, tick it and leave its limits blank. Use the buttons on the right to move a field to the top, move it up or down or hide it. The name stays pinned. Click **Apply**, then a heading to sort the full list.
3. **Positions** includes secondary positions rated 10+ by default. Choose 2+, 5+, 15+, 20 or **Main only**. Dowman can show up as **AMC 20, AMR 19 and MC 17** on the same row. Multiple 20s remain visible. Expand **All 15 positions** on a player’s profile to see every rating.
4. Open **More filters** for contracts, nationalities and upper CA/PA limits. **Include my club** adds your own players. Results are shown in pages of 50. **Back to players** keeps your filters, page and scroll position. **Reset** clears filters and keeps your columns. To reset the layout, use **Defaults** in the field picker and apply.
5. On Buy or Sell, **List fields** lets you choose and order the data under each name separately. Both layouts are saved on your device. The profile shows nationality, height, weekly wage, expiry, employer, reputation, foot ratings and the attributes you chose. Expand **All 54 attributes** and switch between targets to compare them.

## Work out the upfront shortfall

Here Aston Villa are looking at Arsenal’s Max Dowman. The example uses £10m upfront plus £12m in instalments, paid every six months over one year. Amounts below are in millions of pounds.

| Calculation | Example |
| --- | ---: |
| Estimated seller target | £47.518m |
| Guaranteed face value of the current package | £22m |
| Offer credit with instalments valued at 80% or 90% | £19.6m to £20.8m |
| Extra upfront cash needed with other terms fixed | **£26.718m to £27.918m** |
| New upfront at the upper end | **£37.918m** |

**Fill upper estimate** changes only the simulated upfront payment. Expand the breakdown to compare guaranteed fees, the maximum including bonuses, prior sell-on deductions and supported counteroffer scenarios. Switching the buyer can change the target.

The **price floor estimate** is what reaches the modelled target with the selected assumptions. The seller can counter with a premium or additional bonuses, or reject the offer.

### Reputation and reserve squads

**How the price is calculated** shows the team, regional price table, reputation band and interpolated amount. A reserve squad can have a separate team ID. BidFloor follows its club record and checks the club UID before linking a first team. A known region can still supply a table when the first team is missing. League and budget information then stay unknown. Nationality does not select the price table.

In the example save, Eduardo Conceição plays for Palmeiras’ reserves. His reputation of 4488 gives **£16,848** on Brazil’s table. His saved amount is **£2,512,083**, the default starting point for Villa in this example. Select another pricing source to explore the reputation, position and cost recovery calculation. Never add the two figures together or assume the lower amount will buy the player.

## Compare potential buyers

The Sell tab lists players at the selected club. In this example two clubs have shortlisted Boubacar Kamara. Select a buyer to compare its allocation for that position, remaining transfer funds, the asking price and a scenario without a scouting report. You can also inspect a specific club. When the evidence is insufficient, its likely bid stays unknown.

## Which scenarios are covered?

| Part of the deal | Inputs and alternative assumptions |
| --- | --- |
| Seller pricing | Cached player amount, regional price tables, reputation bands, primary position, same-league ranking tiers and club relationships |
| Recovery and net proceeds | Previous acquisition fee and date, 300- and 500-day recovery scenarios, a contract-specific cost floor and existing sell-ons with thresholds |
| Guaranteed terms | Upfront payment and up to three instalment groups, frequency, order and deferred payment adjustments, over at most 60 months |
| Bonuses | League and international appearance milestones, per-match payments, goal milestones and alternative league appearance weights |
| Future sale | Percentage of total fee or profit, the assumed resale price and separate calculations for current credit and future payout |
| Counteroffers | Solving for cash while holding other terms constant, thresholds for further checks and some bonus-inclusive counteroffers |
| Buyer interest | Recruitment plans, candidate state, allocation by position, available funds, asking price, scout valuation, assessor ability and cash-only scenarios |

For a matching game build, the program reads identified coefficients and events from the local `game_plugin.dll`. Its own code models those branches. Players, clubs, competitions, contracts, shortlists and exchange rates come from the selected save. Pre-bid mode skips news and historical deals, so no prior negotiation is required.

## Getting started

1. Download **FM27-BidFloor.exe** or extract the release ZIP. Microsoft Edge WebView2 Runtime is required. No Java, Python, Node.js or FM plug-in is needed to run it.
2. Click **English** on the welcome screen. Select **Don’t show at startup** to dismiss it permanently. The Guide and Settings buttons remain available, including the project link and an optional, expandable WeChat support code.
3. The app looks for recent full local saves in the adjacent `games` folder, FM27’s Documents folder and common custom locations. Drag in a `.fm` file or use **Open save**. After saving in FM, click **Load latest**.
4. If auto-detection fails, select the game root containing `fm_Data` and your saves folder under **Settings**. Restart the app to apply the paths. **Auto-detect** restores automatic lookup.
5. Check your club, currency and unit. Supported currencies are GBP, EUR, CNY and USD when present in the save. Select individual units, tens of thousands or millions. The weekly wage ceiling uses the same unit. Choose a colour palette, custom theme and accent colours, language and row density.

## Coverage and privacy

- The list covers players loaded in the save. Filters for live match form, full injury history, willingness to join, work permits and agent demands are not available.
- Bilingual names and nationalities come from the user's local `lang_db.dat`. For ambiguous translations, custom players and reserves, try the original name or UID. Individual attributes are converted from stored values. Some mappings and rounding remain unverified. For loans and special contracts, check the employer because pricing uses the current team.
- The model cannot predict every dynamic reputation change, contract flag, scouting decision, negotiation round or board intervention. A club can have the funds and decline to bid. Check warnings about price caps, missing language data or built-in fallback parameters. Other game versions may have incompatible save layouts.
- Processing is local. The app does not upload saves. Preferences and WebView2 data are stored in `%LOCALAPPDATA%\FM27-BidFloor`. The project link opens GitHub in your browser. When reporting a problem, include the build, player UID, currency and a screenshot with personal details removed.
- This is an independent, unofficial utility. Game files, name databases and saves are excluded from the release. Third-party notices are available in the app footer.

[Report an issue](https://github.com/maxlzyver/FM27-BidFloor/issues)

