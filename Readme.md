# NextGram

<a href="https://github.com/drylikov/NextGram/actions/workflows/ci.yml"><img src="https://github.com/drylikov/NextGram/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="package.json"><img src="https://img.shields.io/badge/Next.js-14-000000?logo=next.js&logoColor=white" alt="Next.js"></a>
<a href="tsconfig.json"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>

A sample Next.js App Router application demonstrating intercepting and parallel routes.

The photo route renders in two distinct ways:

1. When navigating inside the app, it opens as a **modal** (`@modal`).
2. When refreshing or opening the URL directly, it renders as a **standalone page**.

## Getting Started

```bash
npm install
npm run dev
```

## Building for Production

```bash
npm run build
npm run start
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
