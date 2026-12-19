# Ateej Rice Traders

Static demo website for Ateej Rice Traders. Product inquiry buttons open WhatsApp with a prefilled message; there is no cart, checkout, or on-site ordering.

Live demo: https://ateej-rice-traders.vercel.app

## Structure

- `index.html` — the complete page (styles and scripts inline)
- `assets/` — optimized product and gallery images

No build step is required.

## Moving this to GitHub + Vercel (keeping the same live link)

The current live site was deployed directly to the existing Vercel project
`ateej-rice-traders`. To switch to your normal GitHub workflow **without
downtime and without changing the link**:

1. Create a new GitHub repository, e.g. `ateej-rice-traders` (empty — no README, so the first push is clean).
2. Push the contents of this folder to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Ateej Rice Traders static site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/ateej-rice-traders.git
   git push -u origin main
   ```

3. In Vercel, open the **existing** `ateej-rice-traders` project (do not create a new project — a new project would get a different URL).
4. Go to **Settings → Git** and connect the GitHub repository.
5. Confirm the settings: Framework Preset **Other**, Root Directory `./`, no Build Command, Output Directory `./`, Production Branch `main`.
6. Trigger one deployment from Git (push a small commit, or use **Deployments → Redeploy** after connecting).
7. Verify https://ateej-rice-traders.vercel.app still loads and a WhatsApp "Ask for rate" button opens correctly.

The site stays live throughout: Vercel only switches the production alias to
the new Git-based deployment once it is ready, so the client sees no downtime
and keeps using the same link. After this, every push to `main` deploys
automatically.

Do not delete the current deployment or the Vercel project before step 7 is verified.

## Still to confirm with the client

- Correct email to publish
- Correct domain, if any
- Whether to publish "Est. 1985"
- Packing sizes, and whether prices stay hidden (WhatsApp rate inquiries)
- A clear photo of IRRI-6
