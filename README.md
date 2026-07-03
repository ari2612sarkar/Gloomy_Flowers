# Gloomy_Flowers

Static single-page interactive art app built as a plain HTML file.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Deploy to Vercel

### Option 1: GitHub import

1. Push this repo to GitHub.
2. Open Vercel and create a new project from the repository.
3. Set the framework preset to `Other`.
4. Leave build command empty.
5. Leave output directory empty.
6. Deploy.

### Option 2: Vercel CLI

From this folder, run:

```bash
cmd /c npx.cmd vercel@latest deploy --prod --yes
```

On Windows PowerShell, the `npx` shim can be blocked by execution policy, so using `cmd /c` is the most reliable approach.

## Notes

- The app is fully static.
- No build step is required.
- Camera access requires `https://` or `http://localhost`.
