# CPIYU

A preemptive priority CPU scheduling simulator.

## Run the website

1. Install Node.js 24 LTS (includes npm).
2. Download this repository as a ZIP and extract it.
3. Open a terminal in the extracted folder containing `package.json`.
4. Run:

   ```sh
   npm ci
   npm run dev
   ```

5. Open the local URL printed in the terminal. Keep the terminal running while reviewing the website. Press Ctrl+C to stop it.

## Check the production build

```sh
npm run build
npm run preview
```

Open the URL printed by the preview command.

The `src` and `public` folders, HTML entry point, package files, and TypeScript/Vite configuration files are required to run or build the website. Dependencies (`node_modules`) and build output (`dist`) are generated locally and are excluded from the download.
