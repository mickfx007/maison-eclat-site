# Maison Éclat website

Live site: https://maisoneclatstudio.co.uk
Editor: https://maisoneclatstudio.co.uk/admin

## How it works
- All words, images, menus, notes, icons, windows and Work projects are kept in `content/site.json`.
- `index.html` reads that file and builds the page.
- The editor at `/admin` (Decap CMS) changes `content/site.json` and uploads images to `images/uploads/`.
- Every change goes through **Draft → In review → Ready → Publish**. Netlify builds a private preview of every draft, and you get the link from **View preview** in the editor. Nothing goes live until you click **Publish**.

## One-time setup
1. **GitHub repository:** create `maison-eclat-site` and upload everything in this folder. Then replace `GITHUB_OWNER` in `admin/config.yml` with your GitHub username.
2. **Netlify:** in Project configuration → Build & deploy, link the repository with **branch `main`**, **no build command** and **publish directory `/`**. Leave **Deploy Previews** switched on.
3. **GitHub login for the editor:**
   - On GitHub, go to Settings → Developer settings → OAuth Apps → New OAuth App.
   - Homepage URL: `https://maisoneclatstudio.co.uk`
   - Authorization callback URL: `https://api.netlify.com/auth/done`
   - Copy the Client ID and generate a Client Secret.
   - In Netlify, go to Project configuration → Access & security → OAuth → Install provider → GitHub, and paste both in.
4. **Pam's access:** in the GitHub repo, go to Settings → Collaborators → Add people and add Pam's GitHub username with **Write** access.

## Editing (for Pam)
1. Go to https://maisoneclatstudio.co.uk/admin and click **Login with GitHub**.
2. Open **Website → Site content**. The right-hand panel shows a live preview as you type.
3. Click **Save**. This saves a draft, so the live site is unchanged.
4. Set the status to **Ready**, then click **View preview** to try the full interactive site with your changes.
5. Click **Publish → Publish now**. The live site updates in about a minute.

Window IDs used for links: `brand`, `marketing`, `ai`, `work`, `about`, `contact`. Anything you add under **Windows** gets its own ID, and you can point menus, notes or icons at it. You can also point them at a full link (`https://…` or `mailto:…`).
