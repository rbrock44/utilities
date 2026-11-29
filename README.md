# Utilities

> A place to hold many different utilities, like converters and calculations <br/>
> [Live - Utilities](https://utilities.ryan-brock.com/)

---

## Table of Contents

- [What's My Purpose?](#whats-my-purpose)
- [How to Use](#how-to-use)
- [Technologies](#technologies)
- [Getting Started (Local Setup)](#getting-started-local-setup)
  - [Run Locally](#run-locally)
  - [Test](#test)
  - [GitHub Actions](#github-actions)
  - [Build](#build)
  - [Deploy](#deploy)
- [How to Contribute](#how-to-contribute)

---

## What's My Purpose?

This is a client side single-page angular frontend created to hold many different utilities, like converters and calculators, all in one place.

---

## How to Use

- `Select Utility` - Select any utility from the home page to open it
- Each utility is self-contained on its own page

---

## Technologies

- Framework: `Angular 22`
- Language: `TypeScript 6`
- UI: `Angular Material 22`
- Testing: `Vitest 5`
- Runtime: `Node 26`
- Deployment: `GitHub Pages`

---

## Getting Started (Local Setup)

- Install [Node](https://nodejs.org/en) 26 (pinned in `.nvmrc`)
- Clone the [repo](https://github.com/rbrock44/utilities)

### Run Locally

```
npm install
npm start
```

Opens at `http://localhost:4200`.

### Test

```
npm test
```

Unit tests run with Vitest.

### GitHub Actions

- `deploy.yml`
    - Trigger: push to `master`
    - Steps: installs dependencies, runs unit tests (`ng test --watch=false`), builds with `npm run deploy`, adds the `CNAME`, publishes `dist/utilities/browser` to GitHub Pages
- `test.yml`
    - Trigger: pull request to `master`
    - Steps: installs dependencies, runs unit tests

### Build

```
npm run build
```

Output goes to `dist/utilities/`.

### Deploy

Pushing to `master` deploys through GitHub Actions.

---

## How to Contribute

Found a typo or a small, obvious fix? Open a PR directly.
Want to change behavior or add something bigger? Open an issue first so we can talk it through before you put in the work.
