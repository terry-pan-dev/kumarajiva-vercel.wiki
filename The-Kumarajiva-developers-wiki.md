Welcome to the kumarajiva developers wiki!

This project is a website to help streamline translation work for Buddhist texts.

This wiki is for developers to document and share how to develop for this project.

This application is a remix/react application. New to this framework? Checkout our cheatsheet for understanding how this application is structured.


# Local deployment
To deploy locally, we need to
  1. install all application dependencies
  2. set up all deployment dependencies
  3. deploy the application with `pnpm run dev`

## Application Dependencies

The application uses the remix framework, which is built on React.js. Therefore you will need to install node.js. 

We recommend to install node manager [fnm](https://github.com/Schniz/fnm), and package manager [pnpm](https://pnpm.io/). `fnm` is known to be faster, and `pnpm` is known to resolve dependencies better, and it keeps a central repository of packages, saving disk space. `pnpm` is required for husky's pre-commit git hook.


For example, to install `fnm` on Linux, run
```
curl -fsSL https://fnm.vercel.app/install | bash
```

Then you can install the latest node/npm with

```
fnm install --latest 
```

To install pnpm,

```
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

now in the root directory of this repository, install the node dependencies with

```
pnpm install
```

to update pnpm itself, run `pnpm self-update`.

## Deployment Dependencies
To deploy locally, we need the environment variables. These are stored in Vercel, both `dev` and `production` versions.

Install [vercel cli](https://vercel.com/docs/cli), 

```
pnpm i -g vercel
```

to be able to download environment variables.

```
vercel env pull
```
    
you'll need to log into vercel, and link the codebase to a project. Interactive messaging will guide you.

You'll need access to the resend api key - either from the maintainer, or from your own resend account. 

## Maintenance Tips

You can keep an eye on the versions of dependencies using `pnpm outdated`.
It gives a list outdated packages, the current version, and the latest version, so you can targettedly update packages.

if the pre-commit linter has fixable errors. you can fix them by running `pnpm run lint --fix`
