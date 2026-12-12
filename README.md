# Fils

A private money tracker for iPhone, built for banks and wallets in Bahrain (ila, BISB, BenefitPay and any other bank you add). It runs as a Home Screen web app, works offline, and keeps all your data **on your phone only**. There is no account, no server and no tracking. The app makes no network requests apart from loading its own files.

## What it does

- Reads pasted bank and BenefitPay SMS alerts and logs them automatically
- Overview dashboard plus one view for each bank or source you track. Add, rename or remove banks yourself
- Monthly spending, income and net, a category donut, and a day-by-day chart
- A 6-month comparison and a per-category trend against your budget
- Budgets per category, savings goals with a monthly target, and recurring items
- Editable transactions and your own categories
- Copy CSV, month summary and full backup

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets it install as an app |
| `sw.js` | Makes it work offline and update itself |
| `icon-180.png`, `icon-512.png` | App icon (Bahraini 100 fils) |

## Install on iPhone

### Option A: GitHub Pages
1. Put all the files above at the top level of a GitHub repository.
2. Go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**. Leave **Custom domain** empty.
3. Wait a minute or two, then open the link shown at the top of the Pages screen (it looks like `https://USERNAME.github.io/REPO/`) in **Safari**.
4. Tap **Share → Add to Home Screen → Add**.
5. Open it once with internet so the offline files are saved. After that it works in airplane mode.

The site is public, but it only contains the app's code. Your numbers are never uploaded.

### Option B: Xcode (not hosted anywhere)
1. Install Node.js and Xcode. Put the files in a folder called `fils`.
2. In Terminal:
   ```
   mkdir fils-ios && cd fils-ios
   npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/ios
   cp -r ../fils ./fils
   npx cap init Fils com.zahra.fils --web-dir fils
   npx cap add ios && npx cap sync && npx cap open ios
   ```
3. In Xcode, open **Signing & Capabilities**, tick **Automatically manage signing** and choose your personal Apple ID as the Team.
4. On the iPhone, enable **Settings → Privacy & Security → Developer Mode** and restart.
5. Connect the phone, select it in Xcode and press **Run**.
6. Trust your Apple ID in **Settings → General → VPN & Device Management**.

With a free Apple ID the app expires after 7 days. Plug in and press **Run** again to renew it.

## Using the app

**Always open Fils from the Home Screen icon.** The icon and Safari keep separate data, so anything logged in a Safari tab will not appear in the icon.

### Adding spending
Tap **+** and choose **Spending**:
- **Paste from clipboard** reads a copied bank alert in one tap. If iOS asks, tap **Allow Paste**.
- You can also paste one or several messages into the box, one per line, and tap **Read messages**. Duplicates are skipped.
- To add one by hand, enter the amount, merchant, pick a category from the icon grid, choose the account, and tap **Add spending**. Use **Own transfer** for moves between your own accounts so they are not counted as spending.

### Adding income
Tap **+** and switch to **Income**, or use **Add income** on the Home screen. Turn on **Repeats every month** for something like a salary.

### Fixing a transaction
In **Activity**, tap any transaction. You can change the merchant, amount, date and time, account, category and type, then tap **Save changes**. Changing a category teaches Fils that merchant, so it is filed correctly next time.

### Your own categories
Open **⋯ → Categories**, the **Categories** button on the Budget tab, or the **＋ New** tile in the Add spending screen. Enter an emoji and a name. Deleting one of your categories moves its transactions to Other.

### Banks and sources
Fils starts with ila, BISB and Cash, but you can track any bank, wallet or cash source. Open **⋯ → Banks & sources** or tap **＋ Banks** at the end of the account chips.
- **Add:** enter a name, plus optional **match words**, then tap **Add**.
- **Match words** are phrases that appear in that bank's alerts, separated by commas. Use the bank's name, or a number the alerts always include, such as its hotline. When you paste a message, Fils files it under the first account whose match words appear in it. Words are matched as whole words, so `ila` will not match "similar". If nothing matches, the message goes to the account you are viewing, or the first account when viewing Overview.
- **Rename:** edit the name or match words in place. Existing transactions follow the new name.
- **Remove:** tap **Remove** and choose to move its transactions to another account or delete them. At least one account must remain.

Alerts that show amounts as `BHD` or `BD` are read. Other currencies are not converted.

### Activity
Search by merchant and filter by category or type. While a filter or search is active it covers all months.

### Budget
Set a limit per category, or tap **Suggest from my history** to fill them from your earlier months. The **Category trend** card shows six months for one category against its limit. The **Recurring** card shows whether each repeating item has appeared this month.

### Goals
Enter a name, a target and a date. Fils works out the monthly amount to set aside. Add savings to a goal as you go.

### Your data (⋯ button)
- **Copy CSV** for spreadsheets
- **Copy month summary** for a short text summary
- **Copy backup** to save everything. Paste it somewhere safe, such as Notes.
- **Restore backup** to load a backup into the box and restore it

Make a backup now and then. Removing the icon from the Home Screen deletes its data.

## Shortcuts: capture bank alerts automatically

A Shortcut cannot fill the app directly. Instead it saves every bank alert to a note, and you paste them into Fils whenever you like. Menu names can differ slightly between iOS versions.

### Set up once, for each bank
1. Open **Shortcuts → Automation → ＋ → Message**.
2. Under **Sender**, choose the contact that ila or BISB messages come from. If you cannot pick one, use **Message Contains** `BHD`.
3. Choose **Run Immediately** and turn off **Notify When Run**.
4. Tap **Next → New Blank Automation**.
5. Add the action **Append to Note**, choose a note called "Fils inbox", and set the text to add to **Shortcut Input**.
6. Tap **Done**.

### Using it
1. Alerts from ila, BISB and BenefitPay arrive by SMS and are added to the "Fils inbox" note automatically.
2. Open the note, select all, and copy.
3. Open Fils, tap **+ → Paste from clipboard** and tap **Allow Paste**.
4. Everything is added at once. You do not need to clear the note, because duplicates are skipped.

To test it, text yourself a copy of an alert with the `BHD` trigger on and check that it appears in the note. If **Append to Note** is not available, use **Copy to Clipboard** with Shortcut Input instead. That only keeps the latest message, so paste after each alert.

## Messages it understands
- Card purchases from ila, BISB and other banks whose alerts show the amount as BHD or BD
- Fawri+ transfers and payments, sent and received
- Incoming credits ("Your BHD Ac credited with BHD … received from …")

If a message is read wrongly, tap the transaction in Activity and correct it. If a format is not recognised at all, share a sample (with names and numbers blanked out) with Claude and ask for the parser to be extended.

## Updating the app
After you change files in the repository, GitHub takes a minute or two to publish them. The app then updates itself in the background: open Fils once while online, close it fully, and open it again to see the new version. You do not need to reinstall it.

The one exception is the **Home Screen icon**. iOS only reads it when the app is added. To get a new icon you must remove the app and add it again, which deletes its data, so **copy a backup first** and restore it afterwards.

## Troubleshooting
- **404 page on GitHub Pages:** make sure `index.html` is at the top level of the repository, or add the folder name to the end of the link.
- **App shows old content:** close it fully (swipe it away), open it with internet, then close it and open it again.
- **Paste does nothing:** copy the message again and tap **Allow Paste** when iOS asks, or paste into the text box instead.
- **Data missing:** check you opened the Home Screen icon and not a Safari tab, then restore your latest backup.
