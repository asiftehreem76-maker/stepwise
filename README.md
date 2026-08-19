# StepWise — Support & Privacy site

Two static pages for GitHub Pages. No build step, no dependencies.

- `index.html` — Support & contact (use this as your **Support URL**)
- `privacy.html` — Privacy Policy (use this as your **Privacy Policy URL**)
- `style.css` — shared styles

## Publishing on GitHub Pages

1. Create a public repo, e.g. `stepwise-support`.
2. Upload `index.html`, `privacy.html` and `style.css` to the repo root.
3. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → **Save**.
4. Wait ~1 minute. Your URLs will be:

```
https://<your-username>.github.io/stepwise-support/
https://<your-username>.github.io/stepwise-support/privacy.html
```

## App Store Connect

- **Support URL** → the index URL above
- **Privacy Policy URL** → the privacy URL above

Both fields are required before you can submit.

## Before you publish

- Confirm the effective date in `privacy.html` (currently 19 August 2026).
- If you add a feature that sends anything new off-device, update the
  "What leaves your device" section — it is written as a complete list.
