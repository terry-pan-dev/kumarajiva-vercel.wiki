Welcome to the kumarajiva developers wiki!

This project is a website to help streamline translation work for Buddhist texts.

This wiki is for developers to document and share how to develop for this project.

This application is a remix/react application. New to this framework? Checkout our cheatsheet for understanding how this application is structured.

This application is deployed using Vercel. It has convenient branch and PR deployments, but these are only visible to members of the team in Vercel - to share these deployments with other people, you must change the permissions to allow anyone with the link.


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

## Developer Tips

### Tests
we have unit tests run by vitest, and end to end tests run by playwright. 
to run the unit tests, you can run `pnpm run test`
to run the e2e tests, first install the compatible browser
`pnpm exec playwright install chromium 2>&1 | tail -20`

then run `pnpm run e2e`

## Database migration 

if the schema changes, you can create migration script for the database tables using

```
pnpm run db:generate
```

This creates a new sql script within `drizzle/migrations` that iterates the prefix number with a random name, and adds a new entry to `drizzle/migrations/meta/_journal.json`. You might want to rename the file to something more indicative of the work. 

to run the new sql script, run `pnpm run db:migrate`

Actual data migrations live in `drizzle/migrations/data` and the command for executing it are in package.json.

## Database model refactor

Currently considering a database refactor.

### Current
the current model in DBML

```
Table sutras {
  id uuid [pk]
  title text [not null]
  subtitle text
  category text [not null]
  translator text [not null]
  language varchar [not null, note: 'enum: chinese, english, sanskrit, indonesian']
  parent_id uuid [ref: > sutras.id]
  finish boolean [not null, default: false]
  cbeta text [not null]
  team_id uuid [not null]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table rolls {
  id uuid [pk]
  title text [not null]
  subtitle text [not null]
  parent_id uuid [ref: > rolls.id]
  sutra_id uuid [not null, ref: > sutras.id]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table paragraphs {
  id uuid [pk]
  parent_id uuid [ref: > paragraphs.id]
  roll_id uuid [not null, ref: > rolls.id]
  number integer [not null, default: 0]
  order text [not null, default: '0']
  language varchar [not null, note: 'enum: chinese, english, sanskrit, indonesian']
  content text [not null]
  search_id text
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table references {
  id uuid [pk]
  paragraph_id uuid [not null, ref: > paragraphs.id]
  order text [not null, default: '0']
  sutra_name text [not null]
  content text [not null]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table paragraphs_history {
  paragraph_id uuid [not null, ref: > paragraphs.id]
  updated_at timestamp [not null]
  old_content text [not null]
  new_content text [not null]
  updated_by text [not null]
}

```

### Proposal
the proposed model in DBML

```
Table works {
  id uuid [pk]
  title text [not null]
  cbeta text [not null]
  category text [not null]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table documents {
  id uuid [pk]
  work_id uuid [not null, ref: > works.id]
  title text [not null]
  subtitle text
  language varchar [not null, note: 'enum: chinese, english, sanskrit, indonesian']
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table contributors {
  id uuid [pk]
  document_id uuid [not null, ref: > documents.id]
  name text [not null]
  role varchar [not null, note: 'enum: author, translator, commentator, editor']
}

Table sections {
  id uuid [pk]
  document_id uuid [not null, ref: > documents.id]
  parent_id uuid [ref: > sections.id]
  title text
  order integer [not null, default: 0]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table paragraphs {
  id uuid [pk]
  document_id uuid [not null, ref: > documents.id]
  section_id uuid [ref: > sections.id]
  passage_key text [not null, note: 'unique within a work by convention; aligns equivalent passages across documents']
  order integer [not null, default: 0]
  content text [not null]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table projects {
  id uuid [pk]
  name text [not null]
  source_document_id uuid [not null, ref: > documents.id]
  target_document_id uuid [not null, ref: > documents.id]
  finish boolean [not null, default: false]
  team_id uuid [not null]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  created_by text [not null]
  updated_by text [not null]
}

Table project_references {
  project_id uuid [not null, ref: > projects.id]
  document_id uuid [not null, ref: > documents.id]
  order integer [not null, default: 0]

  indexes {
    (project_id, document_id) [pk]
  }
}

```

