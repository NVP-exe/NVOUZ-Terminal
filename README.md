# Before you download NVOUZ

**NVOUZ requires all three of the following to open.** Check your PC first. Install any missing Microsoft components before launching.

1. **Windows 10 or 11 on an x64 PC.** Check Settings → System → About → System type.
2. **[Microsoft .NET Framework 4.8 or later](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)**. Choose the Runtime if needed. Framework 4.8.1 also works.
3. **[Microsoft Edge WebView2 Evergreen Runtime (x64)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download)**. Check Installed apps for Microsoft Edge WebView2 Runtime. If missing, choose Evergreen Standalone Installer → x64.

You also need permission to write to `%LOCALAPPDATA%\NVOUZ` and about 100 MB free for Node after extraction, plus space for your records and cache. Internet access is needed for downloads, live market refreshes and online AI.

**Already included** — Node.js 26.15.1, the desktop launcher, WebView2 integration files and the terminal. No npm, Git, SDK, command prompt or separate browser window is needed to launch.

# NVOUZ · Market Intelligence Terminal

**0.8.0 · Bitcoin-first · Local storage · Manual market refresh**

Follow a BTC move from the candle to spot and futures activity, check the economic calendar, then save your reasoning alongside a trade review. Nvouz runs on your computer. You can use charts, calculations, record keeping and the document editor without an AI account. It cannot place orders or move money.

![Nvouz Core with seven workspace buttons around a red eye](docs/images/core.jpg)

[Start here](#start-here) · [Markets](#markets) · [Quant](#quant) · [Accounting](#accounting) · [Prop](#prop) · [Journal](#journal) · [Research](#research) · [AI](#ai) · [Archive](#archive) · [Settings and backups](#settings-and-backups) · [Troubleshooting](#troubleshooting)

## Start here

1. Select **Code → Download ZIP** on this repository's main page.
2. Right-click the ZIP in Windows and choose **Extract All**. Open the extracted folder.
3. Double-click **Nvouz.exe** beside the Development folder. Keep the folder together.

On first launch, NVOUZ unpacks and checks the bundled Node.js runtime. No command prompt, npm, sign-in or developer tools are needed. For a shortcut, use **Settings → General → Create desktop icon**.

This build is unsigned. Windows may display a security warning. Only open downloads you trust. Native Windows launch validation is pending.

Close any other copy first. The app uses local port 47831. Online data and AI require internet access.

Records stay in %LOCALAPPDATA%\NVOUZ\data for this Windows account. Keep this folder private. To update, save a backup, close the app and extract the new ZIP into a fresh folder. To migrate from 0.7, export from the previous app and restore into an empty profile. Keep the original until you verify your records. Removing the application folder leaves personal records intact.

[Limitations](LIMITATIONS.md) | [Changelog](CHANGELOG.md) | [Security](SECURITY.md) | [Contributing](CONTRIBUTING.md)

### Your first five minutes

1. Click a tile on Core, or open **Workspaces** at the top right. **Ctrl+K** also opens the chooser when the app has keyboard focus. Click the NVOUZ brand to go home.
2. Choose **Markets → Chart → BTCUSDT → 15m → Refresh chart**. Wait for the closed-bar count. Move over a candle to read its UTC time, open, high, low, close and volume.
3. Click **Refresh full research report data** for broader market evidence. This prepares data. Generating an AI report is a separate action. Wait for progress to settle and check which feeds succeeded.
4. Open **Markets → Market**. Compare the latest closed candle with spot and futures buy pressure over the same period. Open **Calendar** and select **Refresh calendar** to check scheduled releases.
5. Open **Archive → Editor**. Give the note a title, write what changed and what data was missing, then choose **Review new revision → Confirm save**. Reopen the revision to verify it.

**Try the financial workspaces first.** Open the sliders icon → **General → Load simulated practice data**. Look for the DEMO banner. Explore Accounting, Prop and Journal. Use **Delete simulated practice data** in Settings or reload to exit. Practice records live in this tab and disappear on exit. The preview hides your saved books and does not simulate market prices. It is not a sandbox for unrelated documents or provider messages.

## Markets

### Choose the right refresh

| Control | When to use it |
| --- | --- |
| Refresh chart | Update the selected pair and interval. |
| Refresh all charts | Request the five instruments across nine intervals. Check the completed count out of 45. |
| Refresh full research report data | Prepare broader evidence before research. Allow time for multiple sources. |
| Refresh data | Request dashboard data from within Markets. |
| Refresh calendar | Request economic releases without running the full market refresh. |

Snapshots stay at their last observation until updated. Network access, regional restrictions, rate limits and missing history can leave some panels empty. **N/A** means unavailable. A zero is a measured value. Compare source names, units, UTC timestamps and coverage counts before combining observations.

### Market and Chart

- **Market** starts with BTC/USDT. Compare the quote timestamp with the closed candle. An intraday quote can differ from the last completed candle. Use **Expand chart** for more room.
- **Chart** offers BTCUSDT, ETHUSDT, SOLUSDT, ADAUSDT and XRPUSDT. Choose 5m, 15m, 30m, 1H, 4H, 12H, 1D, 1W or 1M. Lowercase m means minutes and uppercase M means month.
- Change **Chart style**, drag to pan and scroll to zoom. Use the fit control to see loaded history. The overview can initially show only 500 recent bars. Check **History and storage** before assuming older bars are missing.
- Open **Indicators**, select a study and use its controls to change inputs, colour or visibility. Hide a study to compare the underlying price, or remove it when finished.
- On the left rail select a trend line, horizontal level, rectangle, Fibonacci, measure or text tool. Place the required points on the chart. Return to the pointer to select a drawing. **Delete** removes the selection. Choose **Export chart PNG** to save an image.
- Expand volume by venue and move **Inspect UTC date**. Compare the same day across venues. Check how many contributed. Volume coverage can exceed the number of venues reporting usable taker sides.
- **CVD** accumulates taker buys minus taker sells. Read the window and venues above each plot. Compare slopes over overlapping timestamps because each series starts from its own baseline. **Spot share** is the spot portion of combined volume. **pp** means percentage points. **P50** marks the historical median.

### Other market tabs

| Tab | How to read it |
| --- | --- |
| On-chain | Toggle **Log** and **Linear** on the Bitcoin halving chart. Inspect completed cycles, drawdown, mining, fees, mempool and supply. The latest cycle is unfinished and the next halving date is estimated. |
| Derivatives | Compare open interest, funding and basis at matching times. Select BTC or ETH in options. Compare calls and puts by strike and expiry, then read implied volatility against realized volatility. Keep CFTC contract counts separate from exchange totals. |
| Macro & Risk | Start with rates and the dollar, then inspect inflation and liquidity. Check the latest date for each series. The CPI index level and its year-over-year percentage use different units. |
| Flows & News | Choose a source and enter a keyword. Clear both to widen results. Check the original release date before relating news to a candle. |

**Options assumptions.** Open interest counts outstanding contracts. The Black-76 estimates use mark implied volatility, forward and rate with one underlying unit per contract. The model assigns positive exposure to calls and negative exposure to puts. GEX, VEX and the approximate gamma flip depend on that convention. Actual dealer holdings are unknown.

### Calendar

1. Refresh, choose **Today**, and start with **All** currencies and impacts. Move with **Previous** and **Next**. Scroll inside busy days and inspect the event list for long titles.
2. Compare actual, consensus, previous and revisions where supplied. A blank actual may mean the release is pending. **Unrated** means no impact rating was available. Open source details to check retrieval times.
3. Compare the event time with BTC reaction windows only when both have coverage. A move after a release does not establish its cause.
4. For additional rows, preview CSV or TSV with the header below. Use UTC dates in YYYY-MM-DD and 24-hour HH:mm times. **Clear file** removes the preview. Imported rows stay outside AI evidence and reaction studies.

```csv
Date,Time,Currency,Event,Impact,Previous,Consensus,Actual
```

Biquote, ShowMyTrades, Forex Factory and the US Bureau of Labor Statistics cover different dates and countries. Forex Factory supplies its published week. Some responses are reused for several minutes. A blank day can mean incomplete coverage. Verify important releases with the issuing agency.

## Quant

Start after loading chart history. Keep the instrument, interval and horizon visible while comparing results. The calculations run locally without a model connection.

1. **Forecasting** — select the instrument and horizon. Read the range ladder from the near horizon outward. Compare the middle path with the outer bands. A band describes model uncertainty and can be exceeded.
2. **Validation** — use **Record current forecasts** when available. Refresh after the target candle closes. A score needs the matching close. Check sample size and pending forecasts before interpreting accuracy across BTC, ETH, SOL, ADA and XRP.
3. **Monte Carlo and price paths** — adjust the available horizon and model inputs, then choose **Run price paths**. Compare the spread of outcomes across assumptions. The paths are hypothetical.
4. **Statistics & Risk** — compare returns, volatility and drawdown over a consistent window. For **Calculate size**, check balance, risk percentage, entry, stop, costs and leverage. Read both the risk and margin constraints. This calculator never submits an order.
5. **Regimes & Relationships** — compare the current classification with historical windows. Check the shared sample behind correlations. Missing observations reduce the comparison.
6. **Account Quant** — create a Trading account or Prop evaluation and record closed trades against it. Select the matching account. Small samples can produce unstable estimates.


## Accounting

![Practice portfolio allocation and monthly balances](docs/images/accounting.jpg)

1. Choose **Add account**. Give it a unique name and choose the account type. Use Trading for a personal trading balance. Review the account and confirm. Pick the ledger currency carefully because the first posting fixes it.
2. Open **Log transaction**. Enter the date, type, account, amount and category. Record an opening amount for an existing balance. For a transfer choose both accounts so the movement is counted once.
3. For different currencies, verify the direction and date of the exchange rate. An empty rate can use a matching ECB observation when available. If a rate is missing, check the source before posting.
4. Click **Review posting** and check both sides of the entry. Use **Edit** to correct it or **Place transaction** to record it locally. Verify the account balances. For an incorrect saved entry, use **Review reversal**, confirm and post the corrected entry.
5. For a budget, choose the month and category and enter the limit. Match the category spelling used in postings. Compare actual spending with the limit in statements.
6. In **Recurring income & bills**, set the schedule and review it. Review individual postings as they come due. Use **Stop schedule** to end the plan. A schedule does not pay bills.
7. Reconcile by matching the account, statement closing date and balance. Investigate differences before confirming. Use **Export entries CSV** for a ledger extract. Use a full backup to migrate the app.

## Prop

1. Open **Evaluation rules**. Enter an account identifier, firm, phase, rule version, initial balance, target, daily loss limit and overall drawdown terms. Use the units printed on each field.
2. Match the firm's reset timezone and hour. For example, `America/New_York` is an IANA zone. Enter any minimum days, payout threshold, profit split and restrictions. Choose **Preview rules** and confirm.
3. In Journal select that same account for each closed trade. Return to Prop to compare progress, remaining room and trading days. Open positions and intraday breaches may be absent from closed-trade records. Verify the official account independently.
4. Open **Log payout or fee**, choose the event, enter reference, date and USD amount, then **Review event**. Keep requested, approved and received payouts distinct. Check the settlement account and any Accounting link before confirming to avoid a duplicate entry.

## Journal

![Demo journal with filters, realized performance and the cumulative profit curve](docs/images/journal.jpg)

1. Choose **Log a trade** or **Record first trade**. Select the account, assign a unique trade ID for that account and enter the symbol and UTC exit time.
2. Enter gross realized profit or loss in USD and the fee separately. For a gross gain of 50 and a fee of 2, the expected net is 48. Add initial risk when known for risk multiples. Fill in tags and setup details consistently.
3. Choose **Preview closed trade**. Check the sign, amount, time and account. **Place trade** saves a historical journal entry only. To correct a record use **Edit trade**, review the change and confirm the update.
4. Filter by date, account, symbol or tag. Use **Reset filters** to return to the full set. Under **Performance**, switch the series and move the slider to inspect individual observations. Compare net P&L, drawdown, fees and average outcome alongside the trade count.
5. Use **Calendar** to select a day. In **Daily review**, record the setup, what happened and one change to test. Choose **Save daily review**. Use **Add screenshot** and **Save screenshot** for supporting charts. Check the selected account and date before saving.

## Research

![Research brief, context controls and report composer](docs/images/research.jpg)

Refresh the relevant datasets first. Choose a mode, edit the **Report brief** and add a specific question in the composer. Both pieces of text can be submitted together.

| Mode | Useful starting question |
| --- | --- |
| Quick Intelligence | What changed in the latest closed hour? |
| Deep Research | Which BTC observations agree, and where is coverage weak? |
| Comparative Research | How do BTC and ETH differ over the same UTC window? |
| Quantitative Research | Which forecast horizons have enough resolved observations? |
| Account Research | How much did fees change the selected account's results? |
| Trade Thesis | Which price areas would contradict this interpretation? |
| Market Mentor | Explain basis using the observations on screen. |
| Monitoring | What changed between my previous report and this snapshot? |
| UTC Daily Candle | How does today's range compare with the prior UTC day? |

Open **Context and sources**. Check timestamps, missing series, any prior report and selected private summaries. Leave private data off unless you intend to share it. Treat **Generate research report** as a submission to the selected provider. Monitoring runs on request.

Read the sources and counterarguments before relying on a claim. Open **Archive → Research reports** to find saved output. Use **Copy report**, **Export Markdown**, **Export JSON** or **Create editable copy** as needed. Save changes to the editable copy as a new revision.

## AI

- Open **Settings → AI connection** where available. Choose a supported provider, use **Sign in** and complete its own authorization page. Return to Nvouz and select a free model and teaching depth. Availability depends on provider configuration and quotas. ChatGPT requires an approved client. Kado may require a registered public client ID. Never paste passwords or secret keys into messages.
- Open the central orb or choose AI from **Workspaces**. Use **+ New chat**, select a template or write a question. The small orb opens the assistant over another workspace. Select a conversation to resume it.
- Inspect **Review context** before sending. Check the provider, text and attachments. Pressing Enter or the send arrow can submit immediately. Free text routing may try other eligible providers. Providers can retain submitted content. Use public information unless you explicitly intend to share more.
- For images choose **+ Screenshot**, paste, drop files or select **Archive**. Attach up to four PNG, JPEG or WebP images, each up to 12 MiB. Remove identifying details first. Check thumbnails and remove unwanted images. A vision-capable model is required. Image requests stay with the selected provider. Reattach images for later analysis because the conversation does not retain the original image bytes.
- Use **Delete chat** and confirm the title to remove a local thread. Older backups and provider records are separate. Disconnect in Settings when finished with a provider.

## Archive

1. Select **Editor** under **Archive location**. Choose **New document**, enter a descriptive title and tags, then write in the page area.
2. Select text to apply headings, bold, italic or lists. Use **Link**, **Table**, **Page break** or **Trade review** as needed. **Focus** reduces surrounding controls. Type a phrase and use **Find next** to navigate.
3. Choose **Review new revision** and **Confirm save**. If interrupted, look for **Recover archive draft** before beginning a replacement. Review recovered text and save a revision.
4. Switch locations to find reports, revisions, screenshots or files. Use **Add attachment** and review the file before confirming. Use **Save a copy** to retrieve an attachment. Export Markdown for editable text or use the print dialog to save a PDF where available.

## Settings and backups

The sliders icon opens Settings. Under **General** adjust accent, chart defaults and directional colours. A rising metric can still be undesirable, for example higher fees. Use **Data integrity** to inspect source freshness, gaps, quote consistency and storage. Review exported diagnostic JSON or CSV for sensitive details before sharing.

| Desktop file under %LOCALAPPDATA%\NVOUZ\data | Contents |
| --- | --- |
| `vexa.sqlite` | Saved books, documents, journal, chats and preferences |
| `market.sqlite` | Market history and forecast records with a rotating 750 MB budget |
| `auth.json` | Readable provider sign-in tokens when connected |

**Keep the entire working copy private once you start using it.** The legacy VEXA filenames preserve compatibility. Avoid shared or publicly synced directories. The app binds to loopback. Do not expose it through a tunnel or a public web host.

### Back up, update or move computers

1. Exit practice and save open work. In **Settings → Data center** choose **Save backup**. Store the resulting plain JSON outside the application folder in a private location. It excludes market history, provider credentials, practice records and AI drafts.
2. Close the old copy. Extract the new ZIP to a fresh folder. Keep your old files until verified. Desktop updates reuse existing records. Only restore when migrating into an empty profile.
3. Choose **Restore backup** and select the file. Older `.vexa` backups require their original passphrase. Choose **Check backup**, inspect the row counts and use **Confirm restore to empty database** only in the empty copy.
4. Verify documents, trades and balances before retiring the old copy. Reconnect providers and refresh market data separately. For older browser-only records use **Import older browser records to disk** in the original browser. Verify and back up before deleting any legacy storage.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Starter closes or Node is missing | Extract the entire ZIP again. Check for all three node-*.gz files under Development/runtime. Check WebView2 and .NET Framework. |
| Local page does not open | In browser mode, keep the console running. Use the exact numeric URL including port 47831. Do not open index.html directly. |
| Port already in use | Close the other Nvouz desktop window or stop its console with Ctrl+C. Leave unrelated processes alone. |
| Storage warning or missing records | Check the folder launched and its write permissions. Stop entering records until persistent storage is available. Check whether DEMO is active. |
| Chart or forecast missing | Refresh one instrument first, check closed bars and source errors, then inspect Data integrity. Give rate-limited sources time to recover. |
| Calendar looks incomplete | Clear filters, check the UTC month, scroll within days and inspect source coverage. |
| No AI reply | Check connection, model availability and quota. For images check vision support. Review the request before retrying. |
| Report or trade appears missing | Check Archive location, saved revision, account name, filters and practice state. |

## Source and credits

Extract Development/tests.zip into Development/tests. From **Development**, run `node tests/run.cjs` for the bundled offline suite. It uses test records and mocked provider responses. No provider login is needed. The browser client is in [src](Development/src), the loopback server is [local.cjs](Development/local.cjs), and the optional Windows host is in [desktop](Development/desktop).

Original Nvouz code uses the [MIT license](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) for OpenAlgo Charts, retained notices and exclusions. Data and service access remain subject to provider terms.

Nvouz is a research and record-keeping tool. Data can be delayed, incomplete or revised. Forecasts and AI interpretations can be wrong. Screenshots of financial records use simulated practice data.
