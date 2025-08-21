# GreyHat-Solutions

This account is a lightweight public curation of forks — a mirror of trending, interesting, and useful open-source repositories that I surface on my website. Nothing more: no private projects, no packages, no CI except for automated fork syncs when configured.

Why this account exists
- Keep discoverable copies of noteworthy projects for display/rotation on a personal site.
- Preserve attribution to original authors (always link back to upstream).
- Provide a single curated manifest so the website can deterministically choose what to show.

What you'll find here
- Forks of upstream projects with "Forked from ..." attribution.
- A small curated manifest (curated/manifest.json) that my website reads for rotation, weights, and short notes.
- Optional automation (per-repo sync workflows or a central sync repo) to keep forks up-to-date.

Manifest (recommended)
- Location: curated/manifest.json
- Purpose: control which repos are shown, their weight in rotation, featured flag, and a short blurb.
- Example entry:
  {
    "original": "owner/original-repo",
    "fork": "GreyHat-Solutions/original-repo",
    "display_name": "Original Repo",
    "short_description": "One-line blurb why this is interesting",
    "weight": 10,
    "featured": true,
    "note": "Why I picked this."
  }

Attribution & licenses
- This account mirrors forks only. Always view the original repository for source, license, and contribution guidelines.
- I do not relicense upstream code. Check each repo's LICENSE in the upstream project before copying or redistributing.

Contributing / Suggesting repos
- Open an issue in this account (or submit a PR to curated/manifest.json) with:
  - upstream repo full name (owner/name)
  - short reason (1–2 sentences)
  - suggested display name (optional)
- I will review and add high-signal projects that fit the curation goals.

Automation & syncing
- Forks may include a per-repo sync workflow (.github/workflows/sync.yml) to keep the default branch in sync with upstream.
- If you want a central sync bot (to update many forks), that can be implemented in a separate repo and will require a PAT or GitHub App.

Contact / more info
- Purpose: simple curated mirrors for my website rotation.
- If you'd like this account to stop mirroring your project or want attribution changes, open an issue here or contact me at the link in my profile.

Thanks to all upstream authors — this account exists to highlight your work, not replace it.
