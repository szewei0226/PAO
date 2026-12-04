# PAO Memory Playground

A playful web app to practice and retain your Person-Action-Object (PAO) memory system.

Currently loaded with your **00–29** list + attached images & videos.

## Features
- Flashcard mode (recall then reveal with image/video)
- Quick multiple-choice quiz
- Scene Builder (random vivid scenes)
- Streaks, score, and progress tracking (saved in your browser)
- Confetti on correct answers
- Media support (videos auto-playable with controls, images)

## Folder structure
- `index.html` — the app
- `PAO/` — your images and videos (00.mp4, 10.png, 20.jpg, etc.)

## How to host on GitHub Pages (free)

1. Create a new repository on GitHub (e.g. `pao-playground`)
2. Upload **both** `index.html` **and** the entire `PAO/` folder (drag the folder in)
3. Go to **Settings → Pages**
4. Under "Source", choose **Deploy from a branch** → `main` / `root`
5. Save. After a minute you’ll get a link like:
   `https://yourusername.github.io/pao-playground/`

That’s it — your private practice app is live with all media!

## Customize
Open `index.html` and edit the `PAO` array to add more numbers or change entries.  
Put new media files in the `PAO/` folder using the number as filename (e.g. `30.mp4` or `30.jpg`).

Data stays only in your browser (localStorage). Nothing is sent anywhere.
