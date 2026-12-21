---
name: defprod-realize-product-from-template
description: Realize a new product from a DefProd template end-to-end — copy the template's definition, scaffold a working codebase from the template's linked starter Git repo, register and link the new repo, verify it builds, and hand off to the new repo to connect and onboard. Use when the user wants to create a product from a template that has an associated starter repo.
allowed-tools:                              # Used by Claude Code for tool permissions — other agents ignore this field
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - Edit
  - AskUserQuestion
  - mcp__defprod__whoAmI
  - mcp__defprod__listProducts
  - mcp__defprod__getProduct
  - mcp__defprod__listAreas
  - mcp__defprod__listUserStories
  - mcp__defprod__copyTemplateAsProduct
  - mcp__defprod__getRepo
  - mcp__defprod__listRepos
  - mcp__defprod__createRepo
  - mcp__defprod__patchRepo
  - mcp__defprod__linkProductToRepo
  - mcp__defprod__listSuites
  - mcp__defprod__createSuite
  - mcp__defprod__setProductSuite
---

> **Local extensions.** If a file named `SKILL.local.md` exists in this skill's
> directory, read it now and fold it into the steps below. It records this
> installation's local policies, additions, and overrides; where it conflicts
> with the instructions here, the local file takes precedence.

# Realize Product from Template

Creates a new product from a DefProd **template** and scaffolds its codebase from the template's linked **starter Git repo**, then registers the new repo in DefProd, links the product to it, and hands off to the new repo so it can be connected and onboarded.

A DefProd template is a product definition marked as a template. A template may *additionally* carry a starter Git repo — a battle-tested codebase (auth, payments, admin, app conventions) that new products can be scaffolded from instead of being built from scratch. This skill chains the definition copy and the code scaffold into one flow.

The realized product is **fully independent** of the template once this skill completes: the only thing DefProd retains is a non-functional `createdFromTemplateId` breadcrumb (stamped automatically when you create a product from a template). There is no live link and no upgrade path back to the template.

## When to use

- The user wants to "create a product from template X" or "spin up an app from the <name> starter".
- Invoked via `/defprod-realize-product-from-template`.

## Terminology

The word "repo" is overloaded. This skill concerns the **actual Git repository** that a template is linked to (via its `repoId`), not DefProd's internal data model. DefProd stores only the repo's metadata and a `bootstrapCommand`; it never clones or executes anything itself — your coding agent runs the command locally.

## Which connection to run it from

Run this skill from a session whose DefProd connection **reaches the template's team** — a connection to the whole team, typically one you use outside any particular repository. Two things depend on it:

- A connection limited to one repository or one product **cannot see templates**, so the template will not resolve.
- The new repository has **no DefProd connection yet**. It cannot have one until its repo record exists in DefProd, and a connection limited to it only sees products already linked to it. That is why this skill registers and links the repo itself (step 4) and leaves connecting and onboarding to the end (step 8).

## Inputs

- The **template** to realize (a product with `isTemplate: true`). Accept a name or product ID; resolve with `listProducts({ isTemplate: true })` and confirm with the user if ambiguous.
- The **parent directory** on disk where the new repo should be created (default: the parent of the current working directory, i.e. `..`).
- The **app name** for the new repo (kebab-case). Default: the template name with a trailing " Template" removed, kebab-cased.
- The **product name** for the realized product. Default: the app name in title case.
- The **product slug** — permanent once set, and unique across DefProd. Default: the app name.
- The **team** the product goes to. Default: the template's team.

## Procedure

### 1. Resolve the template and its starter binding

1. **Check the connection can see the template.** Call `listProducts({ isTemplate: true })`. If the template is not there (or nothing is), call `whoAmI` to read what the connection reaches, and **stop**: explain, naming that reach, that this session's DefProd connection does not reach the template's team — a connection limited to one repository or one product cannot see templates — and that the person should run this skill from a session connected to that team. Do not create anything.
2. Resolve the template product and confirm `isTemplate === true`.
3. Read the template's `repoId`. If set, `getRepo(repoId)` and read its `bootstrapCommand` and `bootstrapParameters` (the parameters the template author declared; may be absent).
4. Branch:
   - **Has `repoId` and `bootstrapCommand`** → full path (steps 2–8).
   - **No binding** → degrade gracefully: do the definition copy only (step 2), tell the user there is no starter repo to scaffold, and stop.

### 2. Copy the definition

1. **Confirm the name, slug and team with the user first**: the slug cannot be changed afterwards.
2. **Ask for the declared parameters** (step 3.2 says how), because the answers also shape the copy.
3. Call `copyTemplateAsProduct { productId: <template id>, name, slug, teamId, starterOptions }`, with `starterOptions` holding every answer keyed by parameter name (text for a value, `true`/`false` for a flag; leave out the built-ins `appName` and `parentDir`). The copy takes the definition (brief, areas, stories, architecture) into a new product with `isTemplate: false` and stamps `createdFromTemplateId` automatically. Areas and stories the template marks with a starter option that does not hold are left out. If the slug is refused as taken, ask for another — never let a number be appended silently. (An older server may not accept `slug`; omit it there and report the slug it derived. An older server may refuse `starterOptions`; omit it there and say the whole definition was copied.)
4. **Report what was actually left out, never what might have been.** Compare the new product's area and story counts with the template's (`listAreas`, `listUserStories`). If they match, say the whole definition was copied: the template has no starter-option marks that your answers excluded.

Capture the **new product ID** and its **team ID** (`getProduct`). Everything below happens on that team, not the template's.

### 3. Scaffold the codebase from the starter repo

1. Determine the app name (input or derived) and parent directory (input or `..`). **Resolve the parent directory to an absolute path first**: expand a leading `~` to the home directory and resolve a relative path against this session's working directory. The command runs from the starter repo's root (step 5), so a relative path would point somewhere else, and the quoting rule below quotes `~`, which stops the shell expanding it.
2. **The declared parameters** are asked in step 2, before the copy; reuse those answers here and do not ask again. This is how to ask them: if the repo has any `bootstrapParameters`, ask about each one in order, using its `label` (or `name`) and `description`:
   - a `value` with `choices` — offer the choices; with none, take free text;
   - a `flag` — ask yes or no;
   - offer the `default` as the suggested answer;
   - a `required` value must be answered: do not build the command until it is.
   Accept answers given up front (for example, "domain acme.io, with payments") instead of asking again.
3. **Build the command.** This is the same rule the DefProd app uses, so the same answers must give the same command:
   1. **Sections.** `{{#name}}…{{/name}}` keeps its text only when `name` is set: a value that is not empty, or a flag answered yes. Otherwise remove the whole section, including any sections nested inside it.
   2. **Whitespace.** In what is left of the template (before any values go in), collapse each run of spaces or tabs to one space, drop spaces around line breaks, and trim the ends. This is what keeps a left-out option from leaving a dangling flag or a doubled space.
   3. **Values.** Replace each `{{name}}` with its answer, trimmed: `{{appName}}` with the app name, `{{parentDir}}` with the parent directory, and a declared value with the user's answer. An empty answer inserts nothing. Quote any value containing a character outside `A-Z a-z 0-9 . _ / @ : = , + -` in single quotes, writing an embedded `'` as `'\''`. Never re-space a value.

   Example: the command `npx tsx scripts/generate-app.ts {{parentDir}} {{appName}} --domain {{domain}} {{#payments}}--payments{{/payments}} {{#mobile}}--mobile {{#bundleId}}--bundle-id {{bundleId}}{{/bundleId}}{{/mobile}}`, answered with domain `acme.io` and payments yes, builds:
   ```
   npx tsx scripts/generate-app.ts .. acme-crm --domain acme.io --payments
   ```
4. **Show the resolved command to the user and get explicit confirmation before running it.** `bootstrapCommand` is an author-supplied shell string — never run an unexpected or untrusted command.
5. Run the command from the **root of the starter repo** (clone it first from `repo.url` if it is not already on disk). Confirm the new app directory was created.
6. **A command that leaves no local checkout.** Some starters' commands are wrappers that also create the hosted repository and push to it, or generate somewhere other than the parent directory. If the expected directory is not there, do not guess: ask the person for the hosted repository's address and a local clone of it (offer to clone it), then continue at step 4 with that clone. Hosting the repository is the starter's or the person's own pipeline's business, never this skill's.

### 4. Register the new repo and link the product

Do this from **this** session, before the new repo has any connection of its own, on the realized product's team (step 2) — never the template's.

1. **Create the repo record**: `createRepo { teamId, name: <app name>, url, provider }`. Take `url` from `git remote get-url origin` in the new repo when it has a remote, and `provider` from its host (`github`, `gitlab`, `bitbucket`, otherwise `other`). With no remote yet, omit `url`; it can be added later.
2. **Choose the packages the product covers, and its package path.**
   - **Packages**: the generated applications that carry the product's behaviour. For a web app with a back end and an MCP server that is all three (for example `apps/acme-crm-front`, `apps/acme-crm-back`, `apps/acme-crm-mcp`). Leave out static content apps (a marketing site, a docs site) and libraries. This is the mapping `/defprod-onboard-repo` will propose in the new repo, so get it right here: once the product is linked, the new repo's own connection cannot change it (it would have to unlink the product, and then it can no longer see it).
   - **Package path**: the generated **front-end application** among them.
   Show both and ask the person to confirm; ask outright when there is not exactly one obvious front end.
3. **Record the product on the repo**: `patchRepo` with
   ```json
   [{ "op": "replace", "path": "/products", "value": [
     { "name": "<product name>", "mappingType": "<single for one package, multiple for several>", "packagePaths": ["<front-end path>", "<other packages>"] }
   ] }]
   ```
4. **Link them**: `linkProductToRepo { productId, repoId, repoPackagePath: <package path> }`. Re-read the product (`getProduct`) and confirm its `repoId` and `repoPackagePath` are set.

A connection limited to this repository can now see the product, which is what makes step 8 work.

### 5. Suite — recommend, then ask

A **suite** groups products that are designed to work together. A single product does not get one by default.

- Realization creates **one** product, so recommend leaving it **standalone**, and ask the person to confirm.
- If the person says this repository will hold **several** products, recommend **one suite containing them all** instead — a new one (`createSuite { teamId, name, description }`, drafting a 2–3 sentence description from the brief) or an existing suite of the team that fits (`listSuites`). Put the realized product in it with `setProductSuite { productId, suiteId }`. Later products join it when they are onboarded.

### 6. Write the new repo's DefProd configuration

Write `.defprod/defprod.json` at the root of the new repo (merge into it if it exists), so DefProd skills run there find the product without searching:

```json
{
  "productId": "<new product id>",
  "repoId": "<new repo id>",
  "products": [
    { "name": "<product name>", "frontendApp": "<package path>", "backendApp": "<back-end app path, if any>" }
  ]
}
```

It holds identifiers only, never a key or token. Leave it uncommitted for the person to review with the rest of the generated repo.

### 7. Verify

1. **Read what the generator printed.** Starters often end with their own next steps (install, dev config, how to start). Follow the ones that set up the new repo on this machine, and pass on any it says a person must do. Never run a step that needs `sudo` yourself: hand it over word for word.
2. In the new repo, install dependencies if needed and run the **project's own full check**, not just a build: the command its `AGENTS.md`/`CLAUDE.md` or README names as the gate (for example a preflight or `verify-compilation` script), including any check that the apps boot. If the repo names none, run its build and typecheck and say that no boot check exists.
3. If the check can't run (a port in use, a missing config file, a missing service), do not work around it silently: say which part did not run and why, and what the person needs to do.
4. Report: new product (name, slug, ID), new repo record (ID), link status, suite (or standalone), the new repo's location, the definition copied (areas and stories kept and left out, from step 2), and the result of each part of the check. Say "the apps start" only if something actually started them.

### 8. Hand off to the new repo

The rest happens **in the new repo**, with a connection of its own, limited to that repository. Give the person these steps, filled in:

1. **Create the connection in DefProd first.** On the **Connect** page choose **New connection**: the team the new product is in, **One repository** → the new repo, and **Read & write**. It shows the connection's own address, `https://…/mcp/g/OAUTHCONN-…`.
2. Open a coding-agent session in the new repo's directory and add that address there, **removing any existing `defprod` entry first**. For Claude Code:
   ```
   claude mcp remove defprod -s local
   claude mcp add --transport http -s local defprod <the connection's own address>
   ```
   The remove may report there was nothing to remove; that is fine. Keep the name `defprod`: skills call its tools as `mcp__defprod__…`. **Never use the general address** (`…/mcp` with nothing after it) or another connection's address. An agent reuses a sign-in it already holds for an address, so the new repo silently gets that sign-in's reach, often a whole team: every product on the team is visible and no consent page appears.
3. Start the session. The first use must open DefProd's sign-in for that address. If no sign-in or consent page appears, an existing sign-in was reused: stop and check step 2.
4. **Check the reach before anything else**: ask the agent to call `whoAmI`. It must show **repository** scope, naming the new repo. If it shows a team, a product or another repository, stop and fix the connection before going on.
5. Run `/defprod-onboard-repo`. It should propose the same product and packages as step 4; confirm them. **Do not let it unlink the product to change its packages**: from this connection it could not link it back. If the mapping must change, do that from a session that reaches the whole team. **Keep the product's name** when it proposes products: onboarding matches existing products by name, and a renamed product would be proposed as a new one, leaving the realized product without its repo.

Then stop. Onboarding, and the per-product definition work that follows it, belong to that session.

## Notes

- **Cross-team:** always create and link the new repo on the realized product's team. The starter repo's URL and command are read as plain strings — the new product is never linked back to the starter's repo record, which keeps the realized product independent of the template.
- **No starter binding:** if the template has no linked repo or no `bootstrapCommand`, this skill copies the definition only (step 2) and stops.
- **Trust:** `bootstrapCommand` is executed locally by your agent. Only run starter repos and commands you trust.
- **Order matters.** The repo record must exist before the new repo can have a connection, and a connection limited to that repo sees only products already linked to it. Onboarding before step 4 finds no product, and a product renamed during onboarding is proposed as a new, unlinked one.
