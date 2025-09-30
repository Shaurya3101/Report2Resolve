# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/1e4987dd-0dcb-4a45-b53d-426460a46d2c

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/1e4987dd-0dcb-4a45-b53d-426460a46d2c) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/1e4987dd-0dcb-4a45-b53d-426460a46d2c) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)

## OTP Server (Twilio Verify)

We include a minimal OTP server under `server/` to send and verify SMS OTP using Twilio Verify.

1. Create a Verify Service in Twilio and collect these env vars:
   - `TWILIO_ACCOUNT_SID`
   - `TWILIO_AUTH_TOKEN`
   - `TWILIO_VERIFY_SERVICE_SID`

2. Install and run the server locally:

```sh
cd server
npm install
TWILIO_ACCOUNT_SID=ACxxxx TWILIO_AUTH_TOKEN=xxxxx TWILIO_VERIFY_SERVICE_SID=VAxxxx npm run dev
```

3. In the frontend, set the API base (for local dev add to `.env` at project root):

```
VITE_API_BASE=http://localhost:3001
```

4. Deploy the server (Vercel/Netlify/Render/etc.) and configure the same env vars in the host settings. Point `VITE_API_BASE` to the deployed URL.

The chatbot calls `POST {VITE_API_BASE}/api/send-otp` and `POST {VITE_API_BASE}/api/verify-otp`.

## AI Chat (OpenAI)

Enable general Q&A answers via OpenAI.

1. In `server/`, set:
   - `OPENAI_API_KEY=sk-...`

2. Start the server (include your Twilio envs too if needed):

```sh
cd server
npm install
OPENAI_API_KEY=sk-xxxx npm run dev
```

3. Ensure the frontend points to the server:

```
VITE_API_BASE=http://localhost:3001
```

If `OPENAI_API_KEY` is not set, the chatbot falls back to rule-based replies.
