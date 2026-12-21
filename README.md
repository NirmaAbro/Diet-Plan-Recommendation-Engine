# AI-Based Diet Plan Recommendation Engine

Final-year project: a web app that generates diet plan suggestions from a user’s profile and goals.

## The problem
General diet charts ignore differences in age, body measurements, activity, food preferences and goals.

## How it works
1. The user creates an account with age, gender, weight and height.
2. The user chooses a dietary preference, goal and activity level, and says whether they have an illness.
3. The app builds a structured prompt and sends it to a model on Azure OpenAI.
4. The model returns two alternative plans.
5. The user can select a plan, download it as a PDF or hear it read aloud.

## Features
- Sign-up and login
- Two AI-generated plan options
- Saved plan history, with delete
- PDF download
- Voice read-out using the browser’s speech feature
- Sentiment score for typed feedback, using the `sentiment` JavaScript library

## Tech stack
- **Front end (this repository):** React, React Router, Tailwind CSS, Axios, jsPDF
- **Back end (not in this repository):** Node.js, Express, MongoDB
- **AI:** GPT-3.5-Turbo-Instruct on Azure OpenAI (a pre-trained model, not trained by us)

## Project structure
```
src/Components/   Pages and UI parts
src/context/      Login state
src/service/      API client
src/Sentiment/    Feedback page
```

## Run it locally
The back end must be running at `http://localhost:8080`.

Create a `.env` file. Never commit it.
```env
REACT_APP_API_BASE_URL=http://localhost:8080
REACT_APP_OPENAI_API_BASE=
REACT_APP_OPENAI_ENGINE=
REACT_APP_OPENAI_API_VERSION=
REACT_APP_OPENAI_API_KEY=
```
Then run:
```bash
npm install --legacy-peer-deps
npm start
```
Open http://localhost:3000.

## Known limitations
- The Azure key is used in the browser. It should move to the back end before any public deployment.
- Some back-end addresses are fixed to `localhost`.
- Long plans may not fit correctly in the PDF.
- AI output has not been clinically checked.

TeamLead: Nirma Abro 
Teammate's: Madeeha, Misbah

## Disclaimer
This is a student project. It is not medical or nutritional advice. Anyone with an illness or an eating disorder should speak to a doctor or dietitian and should not rely on these plans.
