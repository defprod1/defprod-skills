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

Call `copyTemplateAsProduct { productId: <template id>, name, slug, teamId }`. It copies the full definition (brief, areas, stories, architecture) into a new product with `isTemplate: false` and stamps `createdFromTemplateId` automatically. Confirm the name, slug and team with the user first: the slug cannot be changed afterwards. If the slug is refused as taken, ask for another — never let a number be appended silently. (An older server may not accept `slug`; omit it there and report the slug it derived.)

Capture the **new product ID** and its **team ID** (`getProduct`). Everything below happens on that team, not the template's.

### 3. Scaffold the codebase from the starter repo

1. Determine the app name (input or derived) and parent directory (input or `..`).
2. **Ask for the declared parameters**, if the repo has any `bootstrapParameters`. Ask about each one in order, using its `label` (or `name`) and `description`:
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
2. **Choose the product's package path**: the generated **front-end application** (for example `apps/acme-crm-front`). Ask when there is not exactly one obvious front-end app.
3. **Record the product on the repo**: `patchRepo` with
   ```json
   [{ "op": "replace", "path": "/products", "value": [
     { "name": "<product name>", "mappingType": "single", "packagePaths": ["<package path>"] }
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

1. In the new repo, install dependencies if needed and run the project's build/typecheck command.
2. Report: new product (name, slug, ID), new repo record (ID), link status, suite (or standalone), the new repo's location, and the build result.

### 8. Hand off to the new repo

The rest happens **in the new repo**, with a connection of its own. Give the person these steps, filled in:

1. Open a coding-agent session in the new repo's directory.
2. Add the DefProd connection there, using the MCP address shown on DefProd's **Connect** page. For Claude Code:
   ```
   claude mcp add --transport http -s local defprod <mcp url>
   ```
3. On first use the agent opens DefProd's consent page. Choose **One repository** and pick the new repo, then allow it. This is the only step a person has to take.
4. Run `/defprod-onboard-repo`. **Keep the product's name** when it proposes products: onboarding matches existing products by name, and a renamed product would be proposed as a new one, leaving the realized product without its repo.

Then stop. Onboarding, and the per-product definition work that follows it, belong to that session.

## Notes

- **Cross-team:** always create and link the new repo on the realized product's team. The starter repo's URL and command are read as plain strings — the new product is never linked back to the starter's repo record, which keeps the realized product independent of the template.
- **No starter binding:** if the template has no linked repo or no `bootstrapCommand`, this skill copies the definition only (step 2) and stops.
- **Trust:** `bootstrapCommand` is executed locally by your agent. Only run starter repos and commands you trust.
- **Order matters.** The repo record must exist before the new repo can have a connection, and a connection limited to that repo sees only products already linked to it. Onboarding before step 4 finds no product, and a product renamed during onboarding is proposed as a new, unlinked one.
