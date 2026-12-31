# ✦ SummarizeAI – AI-Powered Text Summarizer

A purpose-built AI text summarizer built with **Next.js, React, and the Gemini API**. SummarizeAI accepts articles, notes, and other long-form text, then streams a concise summary directly to the browser.

## ✨ Features

- **Purpose-built workflow** — Dedicated paste-text and summary-output interface (not a generic chatbot).
- **Streaming AI output** — Summaries stream to the browser in real time.
- **Server-side Gemini API call** — Your API key is never included in browser code.
- **Dual-layer validation** — Empty-input and 20,000-character limit checks on both client and server.
- **Clear UI states** — Visible loading, API error, and empty states.
- **Copy & responsive layout** — One-click copy summary action built for desktop and mobile.

## 🛠️ Technologies Used

| Technology | Purpose |
| --- | --- |
| Next.js | Full-stack framework and server-side API route |
| React | Frontend UI and interactive state management |
| Google Gemini API | AI-powered text summarization (`gemini-2.5-flash`) |
| Git & GitHub | Version control |
| Vercel | Cloud deployment |

## 📋 Requirements

- **Node.js** `20.9` or newer
- A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)

## ⚙️ Installation and Setup (Windows PowerShell)

### 1. Open the project

Extract the project ZIP and open the `summarizeai` folder in VS Code.

### 2. Install dependencies

```powershell
npm install
```

### 3. Configure environment variables

Create a local environment file:

```powershell
Copy-Item .env.example .env.local
```

Open `.env.local` and replace the placeholder with your key:

```env
GEMINI_API_KEY=your_real_key_here
GEMINI_MODEL=gemini-2.5-flash
```

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | Yes | — | Your Gemini API key from Google AI Studio |
| `GEMINI_MODEL` | No | `gemini-2.5-flash` | Gemini model used for summarization |

### 4. Start the application

```powershell
npm run dev
```

### 5. Open in your browser

```text
http://localhost:3000
```

Test with a paragraph or article to confirm streaming works.

## 🔐 Security

- API keys are stored in `.env.local` and used only on the server.
- Never commit `.env.local` or share your API key.
- `.gitignore` excludes `.env.local` from version control.

## 📡 API Reference

### `POST /api/summarize`

**Request Body**

```json
{
  "text": "Text to summarize..."
}
```

**Success Response**

- **Content-Type:** `text/plain` (streaming response)

**Error Responses**

Returns JSON with an error message and an appropriate HTTP status code:

| Status | Meaning |
| --- | --- |
| `400` | Invalid or empty input |
| `413` | Input exceeds the 20,000-character limit |
| `429` | Rate limit exceeded |
| `502` / `503` | Upstream Gemini API error or service unavailable |
| `500` | Internal server error |

## 🚀 Deployment (Vercel)

1. Push the extracted project folder to a new public GitHub repository.
2. Sign in at [Vercel](https://vercel.com) and choose **Add New → Project**.
3. Import your GitHub repository and keep the detected **Next.js** settings.
4. Before deploying, add these Environment Variables in **Vercel Project Settings → Environment Variables**:
   - `GEMINI_API_KEY` = your Gemini API key
   - `GEMINI_MODEL` = `gemini-2.5-flash` *(optional; this is the default)*
5. Deploy and open the generated `https://....vercel.app` URL.
6. Test the live app with valid text, empty input, and a long input. Confirm that a summary streams into the output panel.

> If you change environment variables after deployment, redeploy for the changes to take effect.

## 🤖 AI Usage

This project uses the Gemini API from a server-side Next.js route. If you used an AI assistant to help generate or understand this code, select the honest AI-assisted declaration when submitting the task. Make sure you can explain the frontend flow, server route, environment variable, validation, and streaming implementation.

## 👨‍💻 Developer

**Lijo Felix F V**

B.Tech – Information Technology

GitHub: [LijoFelix](https://github.com/LijoFelix)
## 📄 License

This project is licensed under the MIT License.
