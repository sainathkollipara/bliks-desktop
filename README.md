# bliks Desktop

**Chat with your own AI. Remember everything.**

bliks Desktop is a macOS app where you chat with Claude using the subscription
you already pay for — and every conversation becomes memory in
[bliks](https://storyboard-pied-ten.vercel.app): decisions, ideas, and context
that seed your next session. No re-explaining.

## Download

**[Download bliks Desktop for macOS (Apple Silicon)](https://github.com/sainathkollipara/bliks-desktop/releases/latest/download/bliks-desktop-arm64.dmg)**

macOS 13+ · Apple Silicon · Free during beta

### Install
1. Open the `.dmg` and drag **bliks** to Applications.
2. First launch: right-click the app → **Open** → **Open** (beta builds aren't
   notarized yet). On macOS Sequoia, go instead to **System Settings →
   Privacy & Security** and click **"Open Anyway"** next to bliks.
3. If macOS still blocks it, run once in Terminal:
   `xattr -cr /Applications/bliks.app` — then open normally.
4. Follow onboarding — sign in with your bliks account and connect your Claude
   subscription (Claude Pro/Max via Claude Code) or an Anthropic API key. Add
   your ChatGPT plan (Codex CLI) or OpenAI key later in Settings → Providers.

> Seeing **"bliks is damaged and can't be opened"**? That was a v0.2.0 packaging
> bug — download the latest build above (v0.2.1+) and it won't happen.

## How it works

- **Your rails, not ours.** Conversations run through your own Claude
  subscription (headless Claude Code) or your own API key. Inference never
  touches bliks servers; credentials stay in your macOS keychain.
- **Auto-capture.** Every conversation syncs to your bliks Inbox for review
  before becoming memory. Toggle per chat.
- **Compounding context.** New chats start pre-seeded with your project's
  decisions, open tasks, and carry-forward context.

This repository hosts releases. Get your bliks account at
[bliks](https://bliks.info).
