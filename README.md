# StudyDock

**A calm, offline-friendly study workspace for notes, flashcards, quick quizzes, and planning.**

StudyDock is a free, open-source project built to make everyday studying more organized and accessible. Its core experience runs in the browser and stores information locally on the user's device.

> Status: early prototype / active development. The project does not claim existing user numbers or adoption.

## Features

- **Notes:** create, edit, delete, and search personal study notes.
- **Flashcards:** create question-and-answer cards and flip through them for active recall.
- **Quick quiz:** try a short built-in knowledge check with explanations.
- **Study planner:** create tasks, assign subjects, and mark work complete.
- **Local-first storage:** notes, cards, and tasks persist in browser `localStorage`.
- **Responsive interface:** designed for desktop and mobile screens.
- **No account or API key required:** the core app works without a backend or paid AI service.

## Run locally

No build tools or dependencies are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, you can use VS Code's Live Server extension or run:

```bash
npx serve .
```

## Data and privacy

StudyDock currently stores its data in the browser's `localStorage` under the key `studydock.v1`. Data remains in that browser profile on that device. Clearing site data or using another browser/device may remove or make the data unavailable. There is currently no cloud sync, account system, analytics, or server-side storage.

Do not store sensitive personal information in this prototype.

## Project structure

```text
studydock/
├── index.html
├── src/
│   ├── app.js
│   └── styles.css
├── docs/
│   ├── ROADMAP.md
│   └── PRIVACY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). Planned work includes editable flashcards, user-created quiz sets, export/import backups, accessibility improvements, and automated tests.

## Contributing

Contributions, bug reports, and thoughtful feature suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

StudyDock is released under the MIT License. See [LICENSE](LICENSE).

---

Built as an independent open-source learning project. If you find it useful, consider starring the repository, reporting bugs, or contributing an improvement.
