# Nunchuckers

An anime-style fly-swatting game. Pick Rick San Warrior or J-Lee Nunchako, defend a giant bowl of vegetarian food from flies, hornets and horseflies, and survive 50 levels.

- All food contained is vegetarian.
- Music by cornyjordan.

## Files

- `index.html` — the whole game (code, styles, sounds).
- Everything else is the character art, food art, intro video, music and voice clips.

Keep all the files together in the same place. The game won't load its images and sounds if they're separated.

## Run it on GitHub Pages

1. Create a new public repository on GitHub.
2. Select every file in this folder and upload them all to the top level of the repository.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After a minute or two the game is live at `https://<your-username>.github.io/<repo-name>/`.

## Run it on your computer

Opening `index.html` by double-clicking won't load the music, because browsers block that for local files. From this folder, run `python3 -m http.server` and open http://localhost:8000.
