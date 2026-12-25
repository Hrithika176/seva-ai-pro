# Seva AI — Service Companion

A polished, mobile-friendly frontend prototype for a public-service information companion.

## Features included
- Responsive app-style layout for desktop and mobile
- Overview, service directory, saved services, service detail guides, and chat interface
- 15 built-in general service guides with steps, checklists, notes, and official starting-point links
- Search and category filters
- Saved services and appearance preference stored locally in the browser
- Built-in guided chat responses for common topics
- Browser speech recognition for voice input when supported, and text-to-speech for assistant responses when supported
- No GitHub required for manual deployment

## Important limitations
This is a frontend prototype. The chat uses built-in responses; it is **not connected to a live AI model**, does not have a backend, and does not submit applications or verify eligibility. Voice features depend on browser support and microphone permission. The service information is general guidance and should be checked against current official rules for the user's state and service.

## Deploy directly on Netlify
1. Unzip this archive on your phone or computer.
2. In Netlify choose **Add new project** → **Deploy manually / Upload your project files**.
3. Upload the *contents* of the extracted `seva-ai-pro` folder (including `index.html`, `styles.css`, `app.js`, and `manifest.json`). If the upload tool accepts a folder, select this folder. If it accepts only files, upload the four files together.
4. Wait for deployment, then open the published site and test the main sections.

Do not upload the ZIP as the website's root if Netlify expects the extracted site files.

## Run locally
Open `index.html` in a modern browser. Voice input works only in supported browsers and usually requires a secure context (HTTPS or localhost).

## To become a production AI app
A production version needs a secure backend and configured AI/voice services, plus authentication and data protection if user accounts or saved data across devices are needed. Never place secret API keys in `app.js` or any frontend file.
