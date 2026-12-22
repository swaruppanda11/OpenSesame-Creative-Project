# Open this page

An interactive page I made as the creative project for my OpenSesame internship application.

**Live site:** https://swaruppanda11.github.io/OpenSesame-Creative-Project/

Trace the word "open" and the page coaches your handwriting as you go. Further down there's a live grid of 50,000 simulated prices, a small sign-in demo with typo-tolerant search, a feedback exercise and a playable guitar neck.

## How it works

Everything is in `index.html`: plain HTML, CSS and JavaScript, with no build step. The only outside request is for a Google font.

- **Handwriting coach:** compares your line with the letter and scores how close, complete, smooth and steady it is.
- **Price grid:** draws 50,000 random prices to a canvas. It is a simulation, with no real market data.
- **School search:** uses edit distance, so misspelled names still match.
- **Guitar:** generates the string sounds in the browser with the Web Audio API.

I built it with Claude, which wrote the code from my direction and feedback.

## Run it locally

Open `index.html` in a browser.
