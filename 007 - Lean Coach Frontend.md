Let's design and build the front end application for the lean coach using React / TS

User Interface: Responsive UI components for:

- Problem Display (scenario, metrics).
- Problem Solving Method Selection (Buttons/Cards for 5 Whys, Fishbone, DMAIC).
- Chat Interface (Input box, message display for user and AI).
- Progress Indicators (Maybe show which "Why" level, which Fishbone category, or which DMAIC phase).
- Root Cause Identification Notification.
- Solution Input Area.
- Report Generation/Download/Email Trigger.
- State Management: Using React Context API or Redux Toolkit to manage application state (current problem, chosen method, chat history, session status, identified root cause).
- API Interaction: Uses fetch or Axios to communicate with the Backend API endpoints.
- TypeScript: Ensures type safety for API calls, state management, and component props.

## Workflow Details:

- Start Session & Generate Problem:
  - User clicks "Start Coaching".
  - Frontend calls POST /api/sessions. Backend creates session in DB.
  - Frontend calls GET /api/sessions/:sessionId/problem.
  - Frontend displays the problem.
- Select Method:
  - User selects 5 Whys, Fishbone, or DMAIC.
  - Frontend calls POST /api/sessions/:sessionId/method with the chosen method.
- Problem Solving Chat:
  - User types a message (e.g., a "Why?" question, a potential cause).
  - Frontend calls POST /api/sessions/:sessionId/chat with the user's message.
  - Frontend displays the AI response. If root cause found, it prompts the user for the solution.
- Propose Solution:
  - User enters a solution.
  - Frontend calls POST /api/sessions/:sessionId/solution with the solution text.
- Generate & Email Report:
  - User clicks "Generate Report" (or it's automatic after solution).
  - Frontend calls POST /api/sessions/:sessionId/report/email.
