Welcome to the kumarajiva-vercel wiki!

This is for developers to document and share how to develop for this project.

This project is a website to help streamline translation work for Buddhist texts.

## Local deployment

`npm` is a dependency. You can install this now using fast node manager ([fnm](https://github.com/Schniz/fnm)).

For example, to install `fnm` on Linux,
```
curl -fsSL https://fnm.vercel.app/install | bash
```

Then you can install the latest node/npm with

```
fnm --latest install 
```

now in the root directory of this repository, install the node dependencies with

```
npm install
```

Alternatively, can manage node versions with [pnpm](https://pnpm.io/). `pnpm` is required for husky's pre-commit git hook.

install [vercel cli](https://vercel.com/docs/cli), to be able to download environment variables.
```
vercel env pull
```

you'll need to log into vercel, and link the codebase to a project. Interactive messaging will guide you.
