# Quiz App testing guide

## Start

Run `npm ci` and `npm run dev`. Open the URL printed by Vite.

## Quiz and data persistence

1. On Dashboard, enable Demo User in the Debug Panel.
2. Open Quiz, choose a subject and difficulty, and generate questions.
3. Complete the quiz and review answers and explanations.
4. Open History and verify the completed quiz appears.
5. Refresh the page and check that the quiz history persists.
6. Open AI Tutor, ask a question, and verify chat history after another refresh.

User progress, quiz results and chat history are stored in browser localStorage.

## Debugging

The debug panel shows user status and storage counters. It can add sample data or reset local demo data. Resetting deletes the browser's existing demo history.

If question generation fails, check the browser console and test fallback mode. Provider integrations depend on valid configuration and network access. Public deployments should use a backend to protect provider credentials.

## Expected results

- Quizzes have selectable answers and explanations.
- Completed assessments appear in the history view.
- Dashboard counters reflect saved results.
- Browser refresh preserves local demo history.
