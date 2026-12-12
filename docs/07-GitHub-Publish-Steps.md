# 07 - GitHub Publish Steps

Goal: put this project on GitHub and turn on GitHub Pages, so the interactive demo has a public link.

Before you start, read this once: **never upload API keys, passwords, your phone number, Google Sheet IDs or the real webhook address.** The files in this package are already clean. If you add an n8n export, remove credentials first (Step 4).

## Step 1 - Extract the zip
1. Right-click the zip file and choose **Extract All** (Windows).
2. Open the extracted folder `warm-lead-callback-assistant`.
3. You should see: `index.html`, `README.md`, and the folders `docs`, `workflows`, `screenshots`.
4. Open `index.html` from inside this folder. It should show the case study. (Opening only the file elsewhere would break screenshots if you add any later.)

## Step 2 - Create the repository
1. Go to github.com and sign in.
2. Click the **+** at the top right, then **New repository**.
3. Repository name: `ai-warm-lead-callback-assistant`.
4. Description: `n8n + Retell AI demo built on sample data`.
5. Choose **Public**.
6. Leave "Add a README" unchecked (this package already has one).
7. Click **Create repository**.

## Step 3 - Upload the files
1. On the new empty repository page, click **uploading an existing file**.
2. Open the extracted folder on your computer, select everything inside it (`index.html`, `README.md`, `docs`, `workflows`, `screenshots`) and drag it into the browser window. Dragging the folders keeps the structure.
3. Wait until all files show in the list.
4. In **Commit changes**, type: `Add case study, docs and interactive demo`.
5. Click **Commit changes**.
6. You should see the files in the repository.

Note: Git does not store empty folders. If `screenshots` is empty it will not appear. That is normal until you add screenshots.

## Step 4 - Add the n8n export (optional, recommended)
1. In n8n, open the workflow. Click the **three dots** menu at the top right, then **Download**.
2. Open the downloaded `.json` file in a text editor.
3. Search for `"credentials"`. Delete each credentials block, including the id and name inside it.
4. Search for your Google Sheet ID and your email address. Replace them with `YOUR_SHEET_ID` and `owner@example.com`.
5. Search for the webhook `path` value and replace it with `your-random-path`.
6. Save the file as `warm-lead-callback-assistant.json` and upload it into the `workflows` folder of the repository (Add file, Upload files).

I have not tested importing this export into a fresh n8n, so say "export for reference" in the README rather than "ready to import".

## Step 5 - Turn on GitHub Pages
1. In the repository, click **Settings**.
2. In the left menu, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
5. Wait 1 to 3 minutes and refresh the page. A link appears: `https://YOUR-USERNAME.github.io/ai-warm-lead-callback-assistant/`.

## Step 6 - Verify the live page
1. Open the link in a new tab.
2. Confirm the page loads and the "Demo built on sample data" line shows at the top.
3. Click **Try the interactive demo**, run the 5-minute check, and send one call result on tab 2.
4. Open it on your phone and check that nothing runs off the screen.
5. Only after this works, copy the link into your portfolio entries.

## If something goes wrong
- **404 on the link:** wait a few minutes. Check that Pages is set to the `main` branch and root.
- **The page looks unstyled:** make sure `index.html` is at the top level of the repository, not inside a folder.
- **You uploaded something private by mistake:** delete the file, then change the key or password that was exposed, because the old version remains in the history.
