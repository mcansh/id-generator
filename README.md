# ID Generator

Generate cuid, uuid, nanoid, and hyperid values at [id.mcan.sh](https://id.mcan.sh).

HTML pages emit a canonical URL on `https://id.mcan.sh` even when the app is served from `cuid.mcan.sh` or `cuid.logansteele.llc`. The home page description is the sentence above.

## React Router

- [React Router Docs](https://reactrouter.com/home)

## Deployment

Import your Git repository into [Vercel](https://vercel.com/new). Vercel detects the React Router app and deploys it.

If you'd like to avoid using a Git repository, you can also deploy the directory by running [Vercel CLI](https://vercel.com/cli):

```sh
npm i -g vercel
vercel
```

It is generally recommended to use a Git repository, because future commits will then automatically be deployed by Vercel, through its [Git Integration](https://vercel.com/docs/concepts/git).

## Development

Use Node.js 20 or newer. This repo uses pnpm.

Install dependencies:

```sh
pnpm install
```

Start the development server:

```sh
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173).

Other scripts:

```sh
pnpm build
pnpm typecheck
pnpm lint
```
