# IssuePilot AI

Helps maintainers sort GitHub issues. Paste the link of a public issue and it suggests a type, a priority and labels, lists what information is missing, and drafts a reply.

![The start page of IssuePilot AI](docs/screenshot.png)

## Features

- Type, priority and severity of the issue
- A short summary: problem, expected behaviour, impact and evidence
- Suggested labels, each with a reason
- A checklist of missing details, such as steps to reproduce or logs, and a completeness score
- A polite reply that you can copy
- A duplicate check against other issues that you paste in
- Copy the result as Markdown or download it as JSON

IssuePilot only makes suggestions. It never changes anything on GitHub.

## How it works

1. The browser loads the issue from the public GitHub API, without a login. GitHub limits how many requests you can make per hour.
2. The text goes to `src/app/api/analyze/route.ts`, which asks Gemini for a structured answer.
3. The duplicate check uses `src/app/api/duplicate/route.ts` in the same way.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/Amit0730/issuepilot-ai.git
cd issuepilot-ai
npm install
npm run dev
```

Open http://localhost:3000.

Create a file named `.env.local` to turn on the AI part:

```bash
GEMINI_API_KEY=your_key
```

Get a key from [Google AI Studio](https://aistudio.google.com/apikey). Never commit this file.

You can also type a key into the dashboard at `/app`. It is kept only until you reload the page and is sent to the app's server with each request.

## Known issues

- **The AI analysis does not work at the moment.** The app asks for `gemini-1.5-flash`, which Google has [shut down](https://ai.google.dev/gemini-api/docs/changelog). Change the model name in both files under `src/app/api/`.
- Issues without a description cannot be analysed.
- Private repositories are not supported.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, Google Generative AI SDK
