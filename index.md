---
layout: default
---

## About

Spleen Attack!! is an educational game that uses scientific data from a [peer-reviewed research paper](https://www.cell.com/cell-reports/fulltext/S2211-1247(24)00645-4){:target="_blank" rel="noopener"} to show you the internal structure of an immune organ, the spleen, and how this structure is critical for fighting infectious diseases & cancer.

<figure class="paper-figure">
  <a href="https://doi.org/10.1016/j.celrep.2024.114317" target="_blank" rel="noopener">
    <img src="{{ '/images/gr3_dark.webp' | relative_url }}" alt="Research Paper Fig. 3E" class="paper-image">
  </a>
</figure>

<p class="paper-ref">
  Williams CG, Moreira ML, Asatsuma T, …, Haque A.
  <em>Plasmodium</em> infection induces phenotypic, clonal, and spatial diversity among differentiating CD4<sup>+</sup> T cells.
  <em>Cell Reports</em>. 2024;43(6):114317. [<a href="https://www.cell.com/cell-reports/fulltext/S2211-1247(24)00645-4" target="_blank" rel="noopener">URL</a>]
</p>


## Download
🎮 Download the latest release for your OS:

<span id="latest-version" class="release-version" hidden></span>
[MacOS](https://github.com/unimelbmdap/spleen-attack/releases/latest/download/SpleenAttack-MacOS.zip){: .download-btn}
[Windows](https://github.com/unimelbmdap/spleen-attack/releases/latest/download/SpleenAttack-Windows-x64.zip){: .download-btn}
{: .download-buttons}

<script>
  // Show the latest release's version number (e.g. "v1.0") next to the links. If the request fails, the badge stays hidden.
  fetch("https://api.github.com/repos/unimelbmdap/spleen-attack/releases/latest")
    .then(function (r) { return r.ok ? r.json() : Promise.reject(); })
    .then(function (d) {
      var el = document.getElementById("latest-version");
      if (d.tag_name) { el.textContent = d.tag_name; el.hidden = false; }
    })
    .catch(function () {});
</script>

By downloading the game, you agree to the [Terms of Use](#terms-of-use) below.
{: .download-note}

## System Requirements

- **Windows:** a PC with a dedicated graphics card. On an NVIDIA RTX 4070 Ti the game runs at about 150–200 frames per second.
- **Mac:** a MacBook Pro with an Apple M3 chip runs the game at about 40 frames per second. Older or less powerful Macs may run it more slowly.

## Instructions for Installation and Use

1. Click **Download the latest release** above. It opens the game's page on GitHub.
2. Under **Assets**, download the zip file for your computer: the Windows one contains the game as an `.exe`, the Mac one as an `.app`.
3. Unzip the file, then double-click the `.exe` (Windows) or the `.app` (Mac) to start playing.

### Opening the game on a Mac

The Mac version isn't signed with an Apple developer certificate, so macOS blocks it the first time you open it, with a message that it can't be verified. You only need to allow it once:

1. Double-click the app. When macOS blocks it, click **Done** (or **OK**).
2. Open **System Settings → Privacy & Security** and scroll down to the **Security** section.
3. Next to the message saying "Spleen Attack" was blocked, click **Open Anyway**, then enter your password or use Touch ID.
4. Click **Open** in the final confirmation. The game starts, and macOS won't ask again.

On older versions of macOS (Monterey and earlier), right-click (or Control-click) the app, choose **Open**, then click **Open** in the dialog.

## Credits

Spleen Attack!! is a project of the Melbourne Data Analytics Platform (MDAP) and the Peter Doherty Institute for Infection and Immunity.

Developers:
- [Gabriele Marini](https://findanexpert.unimelb.edu.au/profile/831603-gabriele-marini){:target="_blank" rel="noopener"} (MDAP)
- [Edoardo Tescari](https://findanexpert.unimelb.edu.au/profile/428364-edoardo-tescari){:target="_blank" rel="noopener"} (MDAP)
- [Ashraful Haque](https://findanexpert.unimelb.edu.au/profile/787906-ashraful-haque){:target="_blank" rel="noopener"} (Doherty Institute)


Education consultants:
- Richard Bader (GTAC)
- Autumn Bricker (GTAC)


## Terms of Use

© 2026 The University of Melbourne. All rights reserved.

This game is provided free of charge for educational and personal use. 
You may download and play the game, and share it with students or colleagues 
for non-commercial educational purposes.

You may not modify, reverse-engineer, sell, or otherwise commercially 
exploit this software without prior written permission from the developers.

Screenshots and promotional materials from this page may be used in 
educational or academic presentations with appropriate credit.

This software is provided "as is", without warranty of any kind. The 
developers are not liable for any damages arising from its use.

For permissions or inquiries, contact: ashraful.haque@unimelb.edu.au
