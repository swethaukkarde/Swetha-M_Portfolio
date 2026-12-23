# Swetha M — React Portfolio

## Run locally
1. Install Node.js 18+.
2. Extract this ZIP and open the folder in VS Code.
3. In the terminal run `npm install`.
4. Copy `.env.example` to `.env` (`copy .env.example .env` in Windows CMD, or `Copy-Item .env.example .env` in PowerShell).
5. Add your OpenAI API key to `.env` as `OPENAI_API_KEY=...`. Never put the key in React code or commit `.env`.
6. Run `npm run dev`.
7. Open `http://localhost:5173`.

The frontend runs on port 5173 and the Express chatbot API on port 3001. The AI chatbot needs an OpenAI API key and API usage may incur charges. Without a key, the rest of the site still works and the chatbot shows a setup message.

## Resume
The Resume buttons download the resume PDF supplied for this portfolio at `public/resume/Swetha_M_Resume.pdf`. Replace that file if you update your resume, keeping the same filename.

## Add your photo later
Your supplied portrait is displayed in the hero from `public/images/swetha-profile.webp`. Replace this file to update the portrait, keeping the same filename.

## Before deployment
Project cards link to the individual GitHub repositories supplied. Deploy the React frontend and Express API, configure the frontend origin on the server, and set `OPENAI_API_KEY` as a server-side environment variable. Check all public contact details before publishing.
