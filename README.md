# 🃏 Card Game Peakatta -- Score Tracker

A simple, mobile-friendly web app for tracking scores during your card
games. Open it in a browser, enter player names, add round scores, and
let the app keep track of totals and player status.

**GitHub Repository:** https://github.com/sreesuave/Card_Game_peakatta\
**GitHub Owner:** [@sreesuave](https://github.com/sreesuave)

## ✨ Features

-   Supports multiple players (2--10).
-   Add and manage player names.
-   Enter scores round by round.
-   Automatically marks a player as **OUT** when they reach the
    configured points limit.
-   Edit or delete previous rounds.
-   Undo the latest change.
-   Automatically saves game data in the browser.
-   Mobile-friendly layout for phones, tablets, and desktops.
-   Export and import game data as JSON.

## 🚀 Live Website

After enabling GitHub Pages, the app should be available at:

https://sreesuave.github.io/Card_Game_peakatta/

If the link does not open, check that GitHub Pages has been enabled in
the repository settings.

## 📦 How to Run Locally

1.  Open the repository: https://github.com/sreesuave/Card_Game_peakatta
2.  Download or clone the repository.
3.  Open `index.html` in a modern web browser.

### Clone using Git

``` bash
git clone https://github.com/sreesuave/Card_Game_peakatta.git
cd Card_Game_peakatta
```

Then open `index.html` in your browser.

## 🌐 Enable GitHub Pages

1.  Open the repository on GitHub.
2.  Go to **Settings** → **Pages**.
3.  Under **Build and deployment**, select **Deploy from a branch**.
4.  Select the `main` branch and the `/ (root)` folder.
5.  Click **Save**.
6.  Wait for deployment to finish. GitHub will show the published
    website URL in the Pages section.

Make sure the main HTML file is named `index.html` and is in the
repository root (or configure Pages to use the folder where it is
located).

## 💾 Important: Score Storage

This version uses the browser's `localStorage` to save game data.

-   Scores are saved automatically in the browser and device where you
    play.
-   Reopening the website in the same browser on the same device should
    restore the saved game.
-   GitHub Pages hosts the website files; it does not store your scores.
-   Scores entered on one phone will not automatically sync to another
    phone.
-   Clearing browser site data, using private/incognito mode, or
    changing browsers/devices can make the locally saved game
    unavailable.

**Tip:** Use the same phone and browser whenever you continue the same
game.

## 🛠️ Updating the Live App

1.  Update the app files in your local project.
2.  Upload or commit the updated files to the `main` branch.
3.  GitHub Pages will publish the changes after the deployment
    completes.

## 🧰 Technologies

-   HTML
-   CSS
-   JavaScript
-   Browser `localStorage`
-   GitHub Pages

------------------------------------------------------------------------

Developed and maintained by [sreesuave](https://github.com/sreesuave).
