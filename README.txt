# StudyForge AP Practice Hub

## What is included
- Responsive HTML/CSS/JavaScript frontend
- Home dashboard with streaks, question totals, accuracy, topic progress, and continue learning
- Practice interface with MCQ, fill-in, free-response, and matching question formats
- Local adaptive difficulty and weak-topic tracking
- Exam center with original sample questions and official College Board resource links
- Flashcard review section
- Settings, local progress export/reset, and AI chat panel
- LaTeX rendering through MathJax

## Run locally
Open `index.html` in a modern browser. Internet access is needed for MathJax.

## Put it in Google Sites
Google Sites is best used as the portal, not as the application host:
1. Deploy `index.html` and any backend to a static hosting provider (for example, Firebase Hosting, GitHub Pages, or another HTTPS host).
2. In Google Sites, choose Insert -> Embed -> By URL and paste the deployed app URL.
3. Adjust the embed height so the app has enough vertical space.

Some Google Sites embed configurations may restrict storage, scripts, or third-party requests. Test the deployed URL in the published site.

## Real AI integration (important)
The frontend deliberately does NOT contain an AI API key. Browser-side API keys can be copied by anyone who can view the page source. Create a server endpoint and put its HTTPS URL into Settings.

The frontend sends JSON POST requests:
- Chat: `{ "action": "chat", "message": "...", "subject": "...", "studentProgress": {} }`
- Question generation (recommended extension): `{ "action": "generate_question", "subject": "...", "topic": "...", "difficulty": 1, "type": "mcq" }`
- Grading (recommended extension): `{ "action": "grade", "question": "...", "studentAnswer": "...", "rubric": "..." }`

For chat, the backend should return `{ "answer": "..." }`.
For question generation, return a validated question object with fields like `subject`, `topic`, `level`, `type`, `q`, `opts`, `a`, and `ex`.
For grading, return `{ "correct": true, "feedback": "...", "score": 1 }`.

Do not trust AI output blindly. Validate generated questions and answers, use a rubric for free response, and keep a teacher/admin review process for content quality.

## Important content note
The Exam Center links to official College Board resources. The bundled sample questions are original examples, not reproduced official released exam questions. Use College Board/AP Classroom access for authorized past exam materials.

## Current prototype limitations
- Progress is stored in the current browser only; no login or cross-device sync.
- The question bank is a small demonstration set, not a complete course curriculum.
- Free-response scoring is a basic placeholder, not valid AP rubric grading.
- Matching is a simple exact-match demonstration.
- AI endpoint is used for chat only in this starter build; full generation and rubric grading need backend routes and frontend wiring.
