IMPOSTOR - install it as an app on your Android phone
=====================================================

What's in this folder
  index.html             the game
  manifest.webmanifest   app name, icon and colours
  sw.js                  makes it work offline
  icon-*.png             app icons
  fonts/                 the game's font, so it looks right offline

STEP 1 - Put it online for free with GitHub Pages (about 10 minutes, easiest on a computer)
  1. Create a free account at https://github.com (skip this if you have one).
  2. Click "+" (top right) > "New repository".
     Name it: impostor   - set it to Public - click "Create repository".
  3. On the next page click "uploading an existing file".
  4. Unzip this package and drag EVERYTHING inside the folder (including the
     "fonts" folder) into the upload box. Click "Commit changes".
  5. Go to Settings > Pages. Under "Branch" choose "main" and "/ (root)", then Save.
  6. Wait 1-2 minutes and refresh. Your address appears at the top, like:
     https://YOUR-USERNAME.github.io/impostor/

  Note: anyone who has this address can open the game, but nobody will find it
  unless you share it.

STEP 2 - Install it on your phone
  1. Open that address in Chrome on your Android phone.
  2. Tap the menu (three dots) > "Install app" (or "Add to Home screen" > Install).
  3. Impostor now has its own icon, opens full screen and works with no internet.

OPTIONAL - Get a real .apk file
  1. Go to https://www.pwabuilder.com and paste your address.
  2. Choose "Package for stores" > Android > "Generate", and download the zip.
  3. Copy the .apk file to your phone and open it. Android will ask you to allow
     installing from that source. That's normal for apps that don't come from the Play Store.
  (Step 2 above gives you almost the same thing with less effort.)

GOOD TO KNOW
  - Game history and scores are saved on your phone only. They don't sync with the
    claude.ai version, and clearing Chrome's data for the site removes them.
  - To update the game later, upload the new index.html to the same repository.
    The phone picks up the new version the next time it opens the app with internet.
