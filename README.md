# Ronak Panchal — Portfolio

## Setup (30 seconds)

1. Make sure you have Node.js installed (https://nodejs.org)
2. Open terminal in this folder
3. Run:

```
npm install
npm start
```

4. Opens at http://localhost:3000

## Deploy to GitHub Pages (free)

```
npm install --save-dev gh-pages
```

Add to package.json scripts:
```
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

Then run:
```
npm run deploy
```

Your site goes live at: https://yourusername.github.io/ronak-portfolio
