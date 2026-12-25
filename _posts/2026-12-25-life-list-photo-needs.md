---
layout: post
title: "A Christmas Gift for Birders: Life List Photo Needs"
date: 2026-12-25
tags: [general, open science, open data, birds]
---

Merry Christmas, birders! I've wrapped up a little something for you: [Life List Photo Needs](https://life-list-photo-needs.pages.dev/), a free web tool that shows which birds on your [eBird](https://ebird.org) life list you haven't photographed yet. I just vibe coded it with Claude this morning, and the [code is on GitHub](https://github.com/cmarcum/life-list-photo-needs) under the MIT License for anyone who wants to tinker with it.

When I [confessed to becoming a birder](https://doi.org/10.59350/eaetw-2tj55) back in April, I wrote about how eBird lets contributors download their own slice of its data. That feature is what makes this gift possible. You download two files, hand them to the page, and get back your photographic to-do list (along with some charming [bird stickers by Huashu](https://github.com/alchaincyf/huashu-bird-sticker), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

<img width="1272" height="1425" alt="Screenshot_20261225-095927" src="https://github.com/user-attachments/assets/89bc0f76-dc1d-4561-92eb-4c6e0de848d5" />

# Unwrapping it

You'll want to be on a computer and logged into eBird; the eBird apps don't fully support downloading your data and my site isn't optimized for mobile anyway. 

1. Go to "My eBird", click "Species observed" to get to your [world life list](https://ebird.org/lifelist?time=life&r=world), and click "Download (CSV)".
2. Go to "My eBird", click "Species with photos", and click "Export" in the [media catalog](https://media.ebird.org/catalog).
3. Load both files into [my Life List Photo Needs tool](https://life-list-photo-needs.pages.dev/).

Your files are read by your own browser on your computer and are never 'uploaded" to CloudFlare. That's still no guarantee of privacy though because your web host can log your visit (as usual), and GitHub (which serves the stickers) can tell which birds are on your screen. You can switch the stickers off if you'd rather not use them or pass your list to GitHub.

# A minor issue with eBird naming conventions

Building this tool turned up a quirk. eBird's two files don't always call a bird by the same name; there are two different naming conventions in both the 'common name' and 'scientific name' across both files. For example, your life list may say "Redpoll" (*Acanthis flammea*) while your photo export file may say "Redpoll (Common)" (*Acanthis flammea flammea/rostrata*). Another example of the inconsistency involves birds where there are 'domestic' types: Muscovy Ducks are listed that way on your life list but as "Muscovy Duck (Domestic type)" in your media export file. In a test, matching on names overcounted the missing species. I resolved this by relying on the "parent species" field in the media file and matching that to the binomial name in the scientific name field in the life list file. 

I wrote to eBird (actually, filled out a support ticket - they really should push the code to GitHub so that these can be filed as proper issues), making these recommendations;

1. Add a species-level eBird species code to both files.
2. Include the parent species' common and scientific names in both, under the same column headings.
3. Document how subspecies groups, forms, and domestic types count toward a life list, and link to that guidance from the download pages.
4. Check the "Taxon Category" labels in the photo export, since some redpoll records with subspecies names are tagged as "Species".

These are small changes that would make eBird's already excellent open data easier for everyone to reuse.

If the tool gets a bird wrong, [open an issue](https://github.com/cmarcum/life-list-photo-needs/issues) and tell me the two names (keep your files to yourself - they record where you've been and when). Happy holidays, and good luck with that lens during your [Christmas Bird Count](https://www.audubon.org/community-science/christmas-bird-count).
