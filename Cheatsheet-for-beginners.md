This application is in remix/react.

Below is information we incrementally learned to help you understand how the application is structured.


## Sidebar
The sidebar can be found in `app/components/SideBarMenu.tsx` set to `menuItems`. This contains the icon, the label, and the route.

The routes themselves are in `app/routes` and each filename is a route, where the period is replaced with a forward slash in the url. 


## What Remix brings on top of React

Think of Remix as a full-stack framework built around React, not a replacement for it.

React alone:

 * Handles UI rendering
 * Leaves data fetching, routing, auth, forms, errors, caching, deployment up to you

Remix:

 * Uses React for rendering
 * Adds strong opinions about how the app should talk to the server

### Remix’s core ideas (the “aha” bits)

1. Server-first by default 
   * Data is fetched on the server, not in useEffect
   * Pages load with data already there → faster, simpler, more reliable

2. File-based routing
   * Routes come from files in app/routes
   * URLs == folder structure (with a few conventions)

3. Loaders & Actions
   * loader() → fetch data for a route (GET)
   * action() → handle mutations (POST/PUT/DELETE)

   These run on the server, right next to your UI

   ```
   export async function loader() {
     return json(await getUsers());
   }
   
   export async function action({ request }) {
     const formData = await request.formData();
     await createUser(formData);
   }
   ```

4. HTML + web standards first
   * Real <form> submissions
   * Progressive enhancement (works without JS, gets better with JS)
   * No client-side data-fetching libraries required (though you can still use them)

5. Deployment-agnostic
   * Runs on Node, Deno, Cloudflare Workers, etc.
   * The framework stays the same; adapters change



## Is there a “recommended” Remix structure?

Remix is opinionated about routing, but very flexible elsewhere.

What Remix really cares about
```
app/
  routes/   👈 this one matters a LOT
  entry.client.tsx
  entry.server.tsx
  root.tsx
```

Everything else is your team’s convention.

## Interpreting the folders in the app you’re maintaining

This structure looks very normal for a grown-up Remix app. Here’s what each folder is probably doing:

### routes/ ⭐ (most important)

* Maps directly to URLs
* Each file usually contains:
   * React component
   * loader()
   * action()

Example:
```
routes/
  login.tsx        → /login
  dashboard.tsx    → /dashboard
  users.$id.tsx    → /users/123
```

### components/
* Reusable UI components
* Buttons, modals, tables, forms, etc.
* Usually pure React, no Remix loaders/actions

### authorisation/ (or authorization)
* Auth logic
* Likely contains:
   * Session handling
   * Role checks
   * requireUser, requireAdmin helpers
* Often used inside loader() and action()
```
await requireUser(request);
```

### hooks/
* Custom React hooks

Examples:
```
useUser()

useTheme()
```

* Mostly client-side helpers

### lib/
* Low-level shared utilities
* DB clients, API wrappers, config
* Stuff that isn’t “business logic” but everything depends on

### services/
* Business logic layer
* “What the app does”

Examples:
```
userService.ts

invoiceService.ts
```
* Called from loaders/actions

This is a very good sign—it means logic isn’t stuffed into route files.

### providers/
* React context providers
* Things wrapped around the app:
   * AuthProvider
   * ThemeProvider
   * Feature flags
* Usually wired up in root.tsx.

### utils/
* Generic helpers
* Formatting, parsing, small shared functions
* Should not know about Remix or React

### validations/
* Schema validation (often Zod or Yup)
* Used in actions/loaders to validate form data
```
loginSchema.parse(formData);
```

### styles/
* Global CSS, Tailwind config, or CSS modules

### images/
* Static image assets
* Sometimes imported directly, sometimes served from /public

### pages/ 🤔 (the odd one)
*This one is not Remix-standard.

Possible meanings:
* Legacy from Next.js or CRA
* Non-route “page-like” components
* Layouts or large view components used by routes

👉 Worth searching:
* Are files in pages/ imported by routes/?
* Or is it unused legacy
