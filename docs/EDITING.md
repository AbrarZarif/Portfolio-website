# Updating your portfolio

The website uses **GitHub Pages + Jekyll**. You don't need to install anything to edit it.

## Update your information

Open [the profile data](https://github.com/AbrarZarif/Portfolio-website/edit/main/docs/_data/profile.yml), edit the text, and commit changes to main. This file controls your biography, research interests, education, projects, publications, and links.

## Add a paper

Add another item under `publications:` in the profile data. Copy an existing publication item, preserve YAML indentation, and update its title, authors, venue, year, type, and DOI URL.

## Publish a new news update or milestone

Create a Markdown file in `docs/_posts/` named `YYYY-MM-DD-short-title.md`:

```markdown
---
layout: post
title: "My milestone"
date: 2027-01-15
category: Research
description: "One sentence about the update."
---

Write your update in Markdown here.
```

If the exact event day is unknown, use a sorting date and add `date_label` (for example, `date_label: "August 2026"`) to display only the known event date.

Commit the file. It will appear automatically in News and in the three latest updates on the homepage.

## Change photo

Replace `docs/assets/portrait.webp` with a WebP image of the same filename.

## Configure first-time hosting

In [Settings → Pages](https://github.com/AbrarZarif/Portfolio-website/settings/pages), choose `Deploy from a branch`, `main`, `/docs`, then Save. The address is https://abrarzarif.github.io/Portfolio-website/.

Please review dates, publication metadata, and the contact email before sharing publicly; the content is a starting point, not a complete LinkedIn export.
