# Seoul or Bust: trip fundraising page

A one-file website for GitHub Pages.

## Put it online (about 5 minutes)
1. Create a free GitHub account, then a new **public** repository (for example `seoul-trip`).
2. Click **Add file → Upload files**, drag in `index.html`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then click **Save**.
4. After a minute, your page is live at `https://YOUR-USERNAME.github.io/seoul-trip/`.

## Day-to-day updates: use the Google Sheet
Updates, money raised, donation links, Instagram and supporter names come from the Google Sheet "Kate's Seoul Trip Updates" (its ID is `SHEET_ID` near the top of `index.html`). The sheet must be shared as "Anyone with the link can view" so the page can read it.

## Bigger changes: edit the TRIP block
For the story, budget, perks, plan or map places, open `index.html` on GitHub, click the pencil icon, and edit the **TRIP** block at the top:
- `name`, `instagram`, and the `donate` links (Venmo, PayPal, Cash App, GoFundMe)
- `raised`: change this whenever money comes in
- `updates`: copy an update block, paste it at the **top** of the list, and edit it. Tags: `Prep`, `Seoul`, `Reflection`
- `supporters`: add names only with permission
- `budget`: the goal is calculated automatically from this list

Click **Commit changes**. The live page updates in about a minute.

## Photos
Upload photos to the repository (Add file → Upload files) and use the file name as the `image`, for example `"image": "palace.jpg"`.

## Safety tips
- Don't post your Airbnb address, flight numbers, or real-time location. Post about places after you've left them.
- Collect supporters' mailing addresses privately, by DM or text, never on the page.
