# Hangman

Hangman is a browser-based word guessing game built with React and TypeScript. The game randomly selects a word, accepts guesses from the keyboard, reveals matched letters, and progressively draws a hangman for incorrect guesses.

## Key Features

- Start, replay, hint, and solve controls
- Keyboard-based letter guessing
- Progressive hangman drawing for incorrect guesses
- Hint count calculated from the selected word length
- Visual progress and incorrect-guess tracking
- Toast feedback for invalid actions, wins, and losses
- Local fallback word data when the remote word request fails
- Responsive, themed interface using Chakra UI

## Tech Stack

- React 18
- React DOM 18
- TypeScript 5
- Vite 6
- Chakra UI 2
- Emotion
- Framer Motion
- Lodash 4
- ESLint 10
- CSS

## Folder / Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   └── *.svg
├── src/
│   ├── components/
│   │   ├── App.tsx
│   │   ├── Content.tsx
│   │   ├── Game.tsx
│   │   ├── GameScore.tsx
│   │   ├── Hangman.tsx
│   │   ├── HangmanValues.tsx
│   │   └── index.ts
│   ├── constants/
│   │   └── index.ts
│   ├── css/
│   │   └── style.css
│   ├── data/
│   │   └── data.json
│   ├── enums/
│   │   ├── EMethod.ts
│   │   └── index.ts
│   ├── hooks/
│   │   ├── index.ts
│   │   ├── useApp.ts
│   │   ├── useAxiosConfig.ts
│   │   ├── useAxiosRequest.ts
│   │   ├── useCore.ts
│   │   ├── useDefaultValues.ts
│   │   ├── useFetchWords.ts
│   │   ├── useKeyBinding.ts
│   │   ├── useToast.ts
│   │   └── useToastValue.ts
│   ├── interfaces/
│   │   ├── IHangman.ts
│   │   └── index.ts
│   ├── theme/
│   │   ├── button.ts
│   │   ├── color.ts
│   │   ├── index.ts
│   │   ├── link.ts
│   │   ├── progress.ts
│   │   └── text.ts
│   ├── type/
│   │   └── index.ts
│   ├── utils/
│   │   ├── ArrayUtils.ts
│   │   ├── index.ts
│   │   ├── ObjectUtils.ts
│   │   └── StringUtils.ts
│   └── index.tsx
├── .eslintrc.cjs
├── .gitignore
├── .prettierrc
├── index.html
├── LICENSE
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Prerequisites

- Node.js 20
- npm

## Local Installation & Setup

Run these commands from the repository root:

```bash
npm ci
npm run dev
```

Vite starts the local development server and prints the local address in the terminal.

## Environment Variables

No environment variables are required or referenced by this project.

## Available Scripts / Usage

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run strict TypeScript compilation and create the production build in `dist` |
| `npm run lint` | Run ESLint across TypeScript and TypeScript React files |
| `npm run preview` | Preview the production build locally |

The GitHub Actions deployment workflow runs `npm ci` followed by `npm run build`.

## Deployment

The repository uses a GitHub Actions workflow that deploys the Vite build output to GitHub Pages. A deployment runs on pushes to `main` and can also be started manually from the Actions tab.

## Production URL

https://rajparsaniya.github.io/hangman
