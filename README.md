# tejal-daga.vercel.app

Personal portfolio site for Tejal Daga. Plain HTML, CSS and JS — no build step.

## Files to add before going live

| File | What it is |
|---|---|
| `images/me.jpg` | Your photo for the About section (portrait crop works best). Until it exists, the frame shows "TD". |
| `Tejal_Daga_Resume.pdf` | The resume behind the "Download resume" button. Keep this exact file name. |

## Option A — keep your name in the URL for free (recommended)

You already own **tejal-daga.vercel.app**. Replace that project's files with this folder:

1. Open the GitHub repo connected to your Vercel project.
2. Delete the old site files and drop in `index.html`, `images/` and your resume PDF.
3. Commit and push. Vercel redeploys automatically in about a minute.

## Option B — GitHub Pages

1. Create a public repo named **`TejalRD.github.io`**.
2. Upload this folder's contents to the repo root and commit.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Live at **https://tejalrd.github.io** (your GitHub handle, not your full name).

To get your full name on GitHub Pages, buy a domain like `tejaldaga.com` and add it under Settings → Pages → Custom domain.

## Editing

Everything lives in `index.html`. Colors are the variables at the top of the `<style>` block; each section is marked with an `id` (`about`, `experience`, `projects`, `education`, `resume`, `contact`).
