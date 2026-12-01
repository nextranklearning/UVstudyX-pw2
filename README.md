# UVstudyX Student Library

Static single-page iframe wrapper for `https://og-edu-pro.ai.studio/sjplay/batches`.

## Deploy
- Keep `index.html` and `uvstudyx-logo.png` together in the repository root.
- For Vercel, import this GitHub repository as a project. No build command is required for this static page; use the repository root as the output directory.

## Important security note
The current key-gate is a client-side demonstration. AroLinks link shortening is not proof that a user completed a verification step, and secrets embedded in `index.html` can be read by visitors. A secure production key system requires server-side verification and protected secrets.
