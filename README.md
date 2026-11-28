Loomix — AI-Powered Social Media Creator Studio

Loomix is an AI-assisted social media content creation and planning platform designed to help digital creators develop content ideas, generate captions, plan short-form videos, and organise their publishing schedules.

Built with React, TypeScript, Express.js and Google's Gemini API, Loomix brings several creator tools together in one interface.

«Project status: Development-stage portfolio project. Some features use demonstration data, local browser storage, or fallback responses.»

Features

1. AI Account Analyzer

- Analyse a creator account using a handle, platform and niche.
- Generate account overviews and creator insights.
- Identify potential content gaps and content opportunities.
- Suggest content pillars and video formats.
- Uses Gemini with Google Search grounding when the AI integration is configured.
- Includes demonstration responses when the API key is unavailable.

Important: Fallback account information and metrics are sample data, not verified account analytics.

2. Video Studio

- Generate short-form video and vlog concepts.
- Create opening hooks and spoken scripts.
- Generate scene-by-scene shooting directions.
- Include framing, camera movement and visual descriptions.
- Support vertical and horizontal video formats.
- Export browser-rendered video using Canvas and MediaRecorder.

The current export implementation uses scene images, visual effects, on-screen text and optional synthesised instrumental audio. It does not automatically film footage or generate spoken voice recordings.

3. Caption Studio

- Generate multiple caption variations.
- Adapt content to different social media platforms.
- Choose a niche, tone and engagement goal.
- Generate hashtag suggestions grouped by reach category.
- Copy captions and hashtags for use elsewhere.

4. Content Scheduler

- Create and organise planned posts.
- View content in queue and calendar layouts.
- Filter posts by platform.
- Preview and delete scheduled entries.
- Save account and scheduled-post information in browser localStorage.

Current limitation: This is a local planning tool. It does not publish posts automatically to Instagram, TikTok or YouTube.

5. Optimal Posting Times

- Display recommended publishing windows.
- Explore suggested posting days and hours.
- Send selected time slots into the content scheduling workflow.

These recommendations are predefined guidance, not calculations from connected audience analytics.

Technology Stack

Area| Technologies
Frontend| React 19
Programming language| TypeScript
Build tool| Vite
Backend| Node.js, Express.js
AI integration| Google Gemini API
Styling| Tailwind CSS 4
Animation| Motion
Icons| Lucide React
Video processing| HTML Canvas, MediaRecorder API
Audio| Web Audio API
Local persistence| Browser localStorage

Architecture

Loomix uses a React frontend connected to an Express backend.

The frontend manages the creator dashboard, user interactions, content workflows and local browser state.

The backend provides API endpoints for account analysis, video-script generation and caption generation. Gemini requests are handled server-side so the API key does not need to be exposed in frontend code.

Loomix
│
├── React + TypeScript Frontend
│   ├── Account Analyzer
│   ├── Video Studio
│   ├── Caption Studio
│   ├── Optimal Posting Times
│   └── Content Scheduler
│
├── Express Backend
│   ├── Health Check
│   ├── Account Analysis API
│   ├── Video Generation API
│   └── Caption Generation API
│
└── External Integration
    └── Google Gemini API

API Endpoints

Method| Endpoint| Purpose
GET| "/api/health"| Check backend status and API-key availability
POST| "/api/gemini/analyze-account"| Generate creator account analysis
POST| "/api/gemini/generate-vlog-video"| Generate a video or vlog script
POST| "/api/gemini/generate-captions"| Generate captions and hashtag suggestions

The AI endpoints accept JSON requests and return JSON responses.

Getting Started

Prerequisites

- Node.js
- npm
- A Google Gemini API key for live AI functionality
- Git

1. Clone the repository

git clone https://github.com/april07-pi/Social-media-ai.git

2. Open the project

cd Social-media-ai

3. Install dependencies

npm install

4. Configure environment variables

Create a ".env" file in the project root:

GEMINI_API_KEY=your_gemini_api_key
PORT=3000

Keep your API key private. Do not commit your ".env" file to GitHub.

5. Start the development server

npm run dev

Open the local address provided by the development server.

6. Build the frontend

npm run build

7. Start in production mode

After building, run:

NODE_ENV=production npm start

The Express server serves the built frontend from the "dist" directory.

Current Limitations

Loomix is an evolving project. The following limitations are important:

- Some creator accounts, posts, analytics and scheduled entries are demonstration data.
- Account-analysis fallback responses are not real-time verified analytics.
- AI functionality requires a valid Gemini API key and internet access.
- Scheduled posts are stored in the browser and are not synchronised through a backend database.
- No verified social media OAuth or automatic publishing integrations are currently implemented.
- Optimal posting recommendations are predefined rather than personalised using connected audience data.
- Video export is a browser-based visual composition, not a complete professional video-editing or filming system.

Future Development Roadmap

Potential improvements include:

- User authentication and account management.
- Persistent database storage.
- Secure social media account integrations.
- Real audience analytics and performance tracking.
- Platform-specific publishing integrations.
- Backend-managed scheduling and publishing workflows.
- Improved video editing and media uploads.
- Automated testing and deployment pipelines.

What I Learned

Developing Loomix has provided practical experience with:

- Building component-based interfaces using React.
- Structuring frontend applications with TypeScript.
- Developing backend APIs using Express.js.
- Integrating generative AI through an external API.
- Managing asynchronous API requests and JSON responses.
- Working with browser storage.
- Rendering video using browser media technologies.
- Managing state across multiple application features.
- Designing a multi-feature application architecture.

Developer

Nokwazi Nobuhle Xaba

Student Developer | Full-Stack Technology

GitHub: "@april07-pi" (https://github.com/april07-pi)

---

Loomix is an independent development project created for learning, experimentation and portfolio development. It is not affiliated with or endorsed by Instagram, TikTok, YouTube or Google.
