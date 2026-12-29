<div align="center">

# VK · Cypress Hybrid UI / API Suite

**One end-to-end scenario that proves the VK wall page updates itself: server-side changes are made through the official VK API, and the browser is checked against them — without a single page reload.**

[![Cypress](https://img.shields.io/badge/Cypress-12.9.0-E398AC?logo=cypress&logoColor=white)](https://www.cypress.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Node.js](https://img.shields.io/badge/Node.js-%5E14%20%7C%7C%20%5E16%20%7C%7C%20%3E%3D18-339933?logo=nodedotjs&logoColor=white)](#prerequisites)
[![VK API](https://img.shields.io/badge/VK%20API-v5.131-0077FF?logo=vk&logoColor=white)](https://dev.vk.com/method)
[![Pattern](https://img.shields.io/badge/pattern-Page%20Object%20%2B%20Element%20Wrapper-8A2BE2)](#architecture)
[![Source](https://img.shields.io/badge/source-machnov--andrey%2FVk--cypress-181717?logo=github&logoColor=white)](https://github.com/machnov-andrey/Vk-cypress)

</div>

> [!WARNING]
> This suite drives a **real VK account** against the **production website** (`vk.com`) and the **public VK API** (`api.vk.com`, version `5.131`). It creates, edits, comments on, likes and finally deletes a real wall post. Use a dedicated test account with an open wall — never a personal or corporate profile. See [Security and responsible use](#security-and-responsible-use).

---

## Table of contents

- [What this project does](#what-this-project-does)
- [Highlights](#highlights)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Architecture](#architecture)
- [The end-to-end scenario](#the-end-to-end-scenario)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Install](#install)
  - [Credentials](#credentials)
  - [First run](#first-run)
- [Configuration reference](#configuration-reference)
- [Running the test](#running-the-test)
- [Debugging](#debugging)
- [Framework reference](#framework-reference)
  - [Element wrappers](#element-wrappers)
  - [Page objects](#page-objects)
  - [Utility classes](#utility-classes)
- [VK API coverage](#vk-api-coverage)
- [Test data and fixtures](#test-data-and-fixtures)
- [Coding conventions](#coding-conventions)
- [Known limitations and gotchas](#known-limitations-and-gotchas)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Security and responsible use](#security-and-responsible-use)
- [Authors and license](#authors-and-license)

---

## What this project does

This repository contains a single Cypress end-to-end test that exercises the two faces of VK at the same time: the **VK method API** (JSON over HTTPS) and the **VK web client** rendered in a browser.

The interesting part is not that a post can be created — it is **how the browser learns about it**. Every server-side change (create post, upload photo, edit post, leave a comment, delete post) is issued as a direct API call from the test. The browser is never told about these changes and is **never reloaded**. Every subsequent check then reads the freshly rendered DOM and compares it with the API response that produced it. The reaction is the single deliberate exception: it is clicked in the UI so that the API can then confirm it.

That gives the suite a property most UI tests lack: it fails if the API misbehaves **and** it fails if the web client stops reflecting server-side state through its real-time (long-poll) channel.

```text
     API call  ──────────────►  VK backend  ──────────────►  VK web client (no reload)
        │                            │                              │
        │  response aliased          │                              │  DOM updated live
        ▼                            ▼                              ▼
   source of truth  ◄──────────  assertion  ◄────────────────  rendered value
```

### At a glance

| Metric | Value |
| --- | --- |
| Specs / tests | 1 spec, 1 test (`check API`) |
| Spec size | 192 lines, ~9.2 KB |
| Page objects | 7 (+2 base classes) |
| Element wrappers | 5 |
| Utility classes | 6 |
| VK API methods wrapped | 9 (8 exercised by the scenario) |
| Chai assertions | 8 |
| Runtime dependencies | none — the project has no `dependencies` block |
| Dev dependencies | 5 pinned, only `cypress` is actually referenced |

---

## Highlights

- **Hybrid verification in both directions.** Server-side writes travel over the API and are verified in the DOM; the reaction travels the other way — clicked in the UI, confirmed through `likes.getList`. A failure localises itself: an API error surfaces in the response step, a UI regression in the DOM step right after it.
- **Zero reloads by design.** The spec never calls `cy.reload()`; grep it and you will find none. A green run is therefore positive evidence that VK's client-side live update works, not just that a page renders.
- **Page Object + typed element wrappers.** Selectors live in exactly one place per control, pages expose intent-level methods (`typePassword`, `clickLike`), and a form can be nested inside another form through a `parentElement` scope chain.
- **Alias-first command style.** Cypress commands are queued, not returned, so every intermediate value is published under a named alias (`@newPostId`, `@fullName`, `@post`) and consumed later by any step, in any order. See [Architecture](#architecture).
- **Randomised payloads.** Post text, edited text and comment text are generated per run by `RandomUtil.getRandomString()`, so no two runs collide on the same wall content.
- **Self-cleaning.** The created post is deleted at the end; the comment and the like disappear with it, so the wall is left in its original state.
- **Readable command log.** Every phase is announced in the Cypress runner through `LogUtil.log()` with a `[UI]` / `[API]` prefix, so a failing run reads like a scenario, not like a stack trace.
- **No extra libraries.** No additional assertion stack beyond Cypress' bundled Chai, no HTTP client, no page-object framework — just Cypress plus six small utility classes.

---

## Tech stack

| Layer | Choice | Version | Notes |
| --- | --- | --- | --- |
| Test runner | [Cypress](https://www.cypress.io/) | `^12.9.0` (12.9.0 installed) | Electron bundler, default `e2e` configuration |
| Language | JavaScript (ES modules) | ES2022 | `export default` classes, private `#fields`, optional chaining not used |
| Target API | VK API (method API) | `v5.131` | `https://api.vk.com/method/<method>?<params>` |
| Target UI | VK web client | — | `https://vk.com/` |
| Verified with | Node.js / npm | v22.16.0 / 10.9.2 | Cypress declares `node: ^14.0.0 \|\| ^16.0.0 \|\| >=18.0.0` |
| Recording | Cypress Cloud | project `rngeqv` | `--record` needs a project key |
| Present but unused | `@cypress/webpack-preprocessor`, `webpack`, `webpack-cli`, `webpack-dev-server` | 5.x | Installed for a preprocessor that `cypress.config.js` does not wire up |

> [!NOTE]
> `cypress.config.js` keeps Cypress' defaults: no `baseUrl`, no custom viewport, no retries, no `video`/`screenshot` overrides, and an empty `setupNodeEvents`. Everything the suite needs is configured in `resources/Config.js` instead.

---

## Repository layout

```text
Vk-cypress/
├── cypress/
│   ├── e2e/
│   │   └── VkTest.cy.js          # the single end-to-end scenario
│   ├── fixtures/
│   │   └── picture.png           # 3136x2352 image attached to the wall post
│   ├── support/
│   │   ├── commands.js           # stock Cypress scaffolding, no custom commands
│   │   └── e2e.js                # imports commands.js
│   └── videos/
│       └── VkTest.cy.js.mp4      # recorded reference run (~1.1 MB)
├── enums/
│   ├── VkEndpoints.js            # VK method names (users.get, wall.post, ...)
│   ├── VkObjectsTypes.js         # VK object types (post)
│   └── VkParams.js               # VK query parameter names
├── framework/
│   └── elements/                 # typed element wrappers
│       ├── BaseElement.js        # locator + name + parent scope, isDisplayed(alias)
│       ├── Button.js             # click()
│       ├── Form.js               # pure container element
│       ├── Label.js              # getText(alias)
│       └── Textbox.js            # sendKeys(text)
├── pages/
│   ├── base/
│   │   ├── BaseForm.js           # BasePage whose root element is a Form
│   │   └── BasePage.js           # isOpened(alias), scrollToBottom()
│   ├── profile_page/
│   │   ├── PostForm.js           # a wall post and its CommentForm subclass
│   │   ├── ProfilePage.js        # profile page, exposes wallForm
│   │   └── WallForm.js           # wall container, finds posts by text
│   ├── NewsPage.js               # news feed, 'My page' shortcut
│   ├── VkIdEnterPasswordPage.js  # second login step
│   └── WelcomePage.js            # first login step
├── resources/
│   ├── Config.js                 # URLs, API version, access token
│   └── TestData.js               # VK login and password
├── utils/
│   ├── AssertUtil.js             # alias-to-alias and alias-to-value assertions
│   ├── CypressUtil.js            # thin cy.* facade
│   ├── HttpUtil.js               # cy.request wrappers + query builder
│   ├── LogUtil.js                # cy.log facade
│   ├── RandomUtil.js             # random alphanumeric strings
│   └── VkApiUtil.js              # nine typed wrappers over VK methods
├── cypress.config.js             # projectId rngeqv, empty setupNodeEvents
├── launch.json                   # debugger attach config (Chrome, port 9222)
├── package.json                  # cypress + webpack toolchain, script cy:run
└── README.md
```

---

## Architecture

Five layers, each depending only on the layer below it. The spec orchestrates; it never touches a raw selector or builds a URL by hand.

```mermaid
flowchart TB
    spec["cypress/e2e/VkTest.cy.js<br/>one chained scenario"]

    subgraph pages["pages/ - page objects"]
        base["base/<br/>BasePage · BaseForm"]
        login["WelcomePage<br/>VkIdEnterPasswordPage"]
        feed["NewsPage"]
        profile["profile_page/<br/>ProfilePage · WallForm · PostForm · CommentForm"]
    end

    subgraph frame["framework/elements - element wrappers"]
        els["BaseElement<br/>Button · Label · Textbox · Form"]
    end

    subgraph utils["utils/ - helpers"]
        cui["CypressUtil"]
        au["AssertUtil"]
        hu["HttpUtil"]
        lu["LogUtil"]
        ru["RandomUtil"]
        vku["VkApiUtil"]
    end

    subgraph meta["resources/ and enums/"]
        cfg["Config.js<br/>vkUrl · vkApiUrl · apiVersion · token"]
        data["TestData.js<br/>login · password"]
        en["VkEndpoints · VkParams · VkObjectsTypes"]
    end

    cyp["Cypress runtime (command queue)"]
    api["VK API<br/>api.vk.com/method"]
    web["VK web client<br/>vk.com"]

    spec --> pages
    spec --> utils
    base --> els
    pages --> base
    els --> cui
    vku --> hu
    vku --> en
    vku --> cfg
    spec --> data
    cui --> cyp
    hu --> api
    vku --> api
    pages --> web
```

### Layer responsibilities

| Layer | Responsibility | Key rule |
| --- | --- | --- |
| `cypress/e2e` | Scenario, ordering, business-level assertions | No selectors, no URL strings, no `cy.*` primitives |
| `pages` | Intent-level actions and composite UI objects | One class per screen or form; selectors are private |
| `framework/elements` | One class per control type, scoped and named | Every element has a human-readable `name` used in logs |
| `utils` | Cross-cutting helpers | Stateless static classes only |
| `resources` / `enums` | Configuration and vocabulary | Single place to change URLs, API version, endpoints |

### Composite scoping: a post inside a wall

`BaseElement` optionally holds a `parentElement`. When it does, resolution becomes `parent._findElement().find(locator)` instead of a global `cy.get(locator)`:

```js
// framework/elements/BaseElement.js
_findElement() {
    if (this._parentElement === undefined) {
        return CypressUtil.get(this._locator);
    } else {
        return this._parentElement._findElement().find(this._locator);
    }
}
```

That is why `PostForm` can declare `new Label('.wall_post_text', 'Post text', this._baseElement)`: the label is resolved as `cy.get('#post<id>').find('.wall_post_text')`, so the same page object always refers to *that* post. `BaseForm` is simply a `BasePage` whose root element is a `Form`, which lets a form be used as a page (it has `isOpened`) **and** as a scope for nested elements.

### Alias choreography

Cypress commands are queued and cannot be `await`ed inside a spec, so values are passed between steps through **aliases** rather than return values. Every API helper takes an alias name as its first argument, registers the response with `.as()`, and the spec re-reads it later:

```js
const responseWallPostAlias = 'responseWallPost';
const newPostIdAlias = 'newPostId';

VkApiUtil.wallPost(responseWallPostAlias, Config.token, Config.apiVersion, randomMessage);
CypressUtil.get_alias(responseWallPostAlias).then(response => {
  CypressUtil.wrap_alias(response.body.response.post_id, newPostIdAlias);
});
```

Later, the same `@newPostId` feeds `wall.edit`, `wall.createComment`, `likes.getList` and `wall.delete` — four different calls read one published value. The same trick is used for DOM objects: `@post` holds a live `PostForm` instance that is re-used by four separate UI checks.

Because aliases are registered in Cypress' shared context, `AssertUtil.assertEqualsBothAlias('authorPost', 'fullName', ...)` can compare two values produced minutes apart in the command queue without the spec ever holding a JavaScript variable.

---

## The end-to-end scenario

```mermaid
sequenceDiagram
    autonumber
    participant T as Spec
    participant A as VK API
    participant B as VK web client

    T->>A: users.get
    A-->>T: id + first_name last_name
    T->>B: login (welcome page → password step)
    T->>B: open My Page
    T->>A: wall.post(random text)
    A-->>T: post_id
    B-->>T: post already on the wall (no reload)
    T->>A: photos.getWallUploadServer
    T->>A: multipart POST picture.png to upload_url
    T->>A: photos.saveWallPhoto(photo, server, hash)
    A-->>T: owner_id + id
    T->>A: wall.edit(post_id, new text, photo{owner}_{id})
    B-->>T: new text and attachment appear
    T->>A: wall.createComment(post_id, random text)
    B-->>T: comment by the expected author
    T->>B: click Like
    T->>A: likes.getList(type=post, item_id=post_id)
    A-->>T: liker id == owner id
    T->>A: wall.delete(post_id)
    B-->>T: post is gone
```

### Step by step

| # | Channel | Action | Artefacts | Verified by |
| --- | --- | --- | --- | --- |
| 0 | UI | `beforeEach`: open `https://vk.com/` | — | — |
| 1 | API | `users.get` for the current account | `@ownerId`, `@fullName` | Baseline for every later author check |
| 2 | UI | Type the login into the welcome page, submit; type the password on the VK ID step, submit | — | Implicit — step 5 needs an authenticated session |
| 3 | UI | Click **My page** in the left menu and land on the profile | — | — |
| 4 | API | `wall.post` with a random 10-character message | `@newPostId` | — |
| 5 | UI | Locate the new post by its text, **without reloading** | `@post` (`PostForm`) | Post text equals the generated message; author equals `@fullName` |
| 6 | API | `photos.getWallUploadServer` → multipart `POST` of `picture.png` → `photos.saveWallPhoto` | `@serverUpload`, `@responsePhotosSaveWallPhoto` | — |
| 7 | API | `wall.edit` with a second random text and attachment `photo{owner_id}_{id}` | `@responseWallEdit` | — |
| 8 | UI | Re-read the same `@post` object, no reload | `@attachmentImage`, `@textPost` | Attachment `href` equals `/photo{owner_id}_{id}`; text equals the new message |
| 9 | API | `wall.createComment` with a third random text | `@responseWallCreateComment` | — |
| 10 | UI | Expand hidden comments if the *show next comment* button is visible, take the first comment | `@allComments[0]` | Comment text equals the generated text; author equals `@fullName` |
| 11 | UI | Click the like button | — | Unlike button appears (see [limitations](#known-limitations-and-gotchas)) |
| 12 | API | `likes.getList` for `type=post`, `item_id=@newPostId` | `@responseGetLikes` | First liker id equals `@ownerId` |
| 13 | API | `wall.delete` | `@responseWallDelete` | — |
| 14 | UI | Re-check `@post` | `@isDisplayedPostAlias` | Post is no longer displayed |

### What a green run proves

1. The VK integration token is valid and carries the `wall` and `photos` permissions.
2. Wall posts created server-side reach the browser **through VK's live-update channel**, not through a navigation.
3. A photo uploaded as raw multipart data can be attached to an existing post and is rendered with the same `photo<owner>_<id>` identifier the API returned.
4. A comment created through the API appears under the right post with the right author, and a reaction added with a UI click is visible to `likes.getList`.
5. Deletions propagate to the open page the same way creations do.
6. The account identity returned by `users.get` matches the identity the web client displays — the UI and the API agree on *who* is acting.

> [!NOTE]
> The suite is one `it` block on purpose: it is a chain where every step consumes artefacts of the previous one. The trade-off is discussed in [Known limitations and gotchas](#known-limitations-and-gotchas).

---

## Getting started

### Prerequisites

| Requirement | Details |
| --- | --- |
| Node.js | Cypress 12.9.0 declares `node: ^14.0.0 \|\| ^16.0.0 \|\| >=18.0.0`; this checkout was installed with Node v22.16.0 and npm 10.9.2 |
| A browser | Bundled Electron works out of the box; Chrome is optional (`--browser chrome`) |
| A VK account | An account with an **open wall** and no mandatory 2FA/captcha on every login |
| A VK access token | User token of *the same account* the test logs in with, carrying the `wall` and `photos` scopes (see [Credentials](#credentials)) |
| Network | Outbound access to `https://vk.com` and `https://api.vk.com` |

### Install

```bash
git clone https://github.com/machnov-andrey/Vk-cypress.git
cd Vk-cypress
npm install
```

> [!NOTE]
> The initial commit also tracks `node_modules/` (13,552 files) even though `.gitignore` lists it, so a fresh clone may already contain the dependencies. `npm install` is still the right way to make sure the tree matches `package-lock.json`.

### Credentials

Two files must be edited before the first run. Both are exported as plain objects and both are committed with empty values.

**1. `resources/Config.js` — access token and endpoints**

```js
export default {
  "maxWaitSecond": 30000,          // reserved, currently not read by any helper
  "pollingInterval": 1000,         // fixed settle delay used before visibility checks, ms
  "vkUrl": "https://vk.com/",     // entry point opened in beforeEach
  "vkApiUrl": "https://api.vk.com/method",
  "apiVersion": "5.131",          // sent as the v= parameter of every API call
  "token": "<YOUR_USER_ACCESS_TOKEN>"
}
```

**2. `resources/TestData.js` — credentials typed into the login form**

```js
export default {
  "login": "<phone-or-email>",
  "password": "<password>"
}
```

#### Obtaining a token

The suite expects a **user access token**, because it acts as the account owner (`wall.post`, `wall.edit`, `wall.delete`, `photos.saveWallPhoto`) and because every author assertion compares the API identity with the logged-in identity.

1. Create a **standalone** application at [dev.vk.com](https://dev.vk.com/) and note its `client_id`.
2. Open the implicit-flow URL in a browser where the test account is signed in:

   ```text
   https://oauth.vk.com/authorize?client_id=<APP_ID>&display=page&redirect_uri=https://oauth.vk.com/blank.html&scope=wall,photos,offline&response_type=token&v=5.131
   ```

3. Approve the requested permissions and copy the `access_token` value from the `#access_token=...` fragment of the redirect URL.
4. Paste it into `resources/Config.js`.

| Token requirement | Why |
| --- | --- |
| Same account as `TestData.login` | Otherwise author, comment and like assertions compare a stranger to the owner |
| `wall` scope | Create, edit, comment on and delete posts |
| `photos` scope | `photos.getWallUploadServer` and `photos.saveWallPhoto` |
| `offline` scope (recommended) | Keeps the token alive for long periods |
| Non-expired | An invalid token makes every API step return `error_code: 5` |

> [!CAUTION]
> A VK user token is a full-power credential for the account. Do **not** commit it, do not paste it into an issue, and revoke it in *Settings → Security → Connected apps* when you are done experimenting.

### First run

```bash
npx cypress open
```

Pick **E2E Testing**, choose a browser, click `VkTest.cy.js` and watch the scenario drive the real site in a real window. Headless from the terminal:

```bash
npx cypress run --spec "cypress/e2e/VkTest.cy.js" --browser chrome
```

---

## Configuration reference

`resources/Config.js`

| Key | Type | Default | Used by | Meaning |
| --- | --- | --- | --- | --- |
| `maxWaitSecond` | number | `30000` | — | Reserved for a future explicit-wait helper; no code reads it today |
| `pollingInterval` | number | `1000` | `BaseElement.isDisplayed()` | Fixed delay (`cy.wait`) applied before each visibility probe so the DOM can settle after an API mutation |
| `vkUrl` | string | `https://vk.com/` | spec `beforeEach` | Site entry point |
| `vkApiUrl` | string | `https://api.vk.com/method` | `HttpUtil.build_query()` | Method API base, endpoints are appended as `/<method>` |
| `apiVersion` | string | `5.131` | every `VkApiUtil` call | Sent as `v=` |
| `token` | string | empty | every `VkApiUtil` call | Sent as `access_token=` |

`resources/TestData.js`

| Key | Type | Used by | Meaning |
| --- | --- | --- | --- |
| `login` | string | `WelcomePage.typePhoneOrEmail()` | Phone or e-mail typed into `#index_email` |
| `password` | string | `VkIdEnterPasswordPage.typePassword()` | Password typed into `input[name=password]` |

> [!TIP]
> The token and the password are duplicated credentials for the same account. If you want a single source of truth, read both from environment variables in `cypress.config.js` (`env: { token: process.env.VK_TOKEN }`) and consume them through `Cypress.env()` — that variant is sketched in [Roadmap](#roadmap).

---

## Running the test

| Goal | Command |
| --- | --- |
| Interactive runner | `npx cypress open` |
| Headless, all specs (Electron) | `npm run cy:run` |
| Headless, this spec only | `npx cypress run --spec "cypress/e2e/VkTest.cy.js"` |
| Headless in Chrome | `npm run cy:run -- --spec "cypress/e2e/VkTest.cy.js" --browser chrome` |
| Headed, watch the browser | `npx cypress run --headed --spec "cypress/e2e/VkTest.cy.js"` |
| Skip video capture | `npx cypress run --config video=false` |
| Record to Cypress Cloud | `npx cypress run --record --key <PROJECT_KEY>` |

`package.json` exposes exactly one script:

```json
{
  "scripts": {
    "cy:run": "cypress run"
  }
}
```

The `projectId` declared in `cypress.config.js` is `rngeqv`, so `--record` uploads results to that Cypress Cloud project. Without a key the flag fails; the suite does not need it to run locally.

### Expected outcome

```text
  Vk test
    ✓ check API (…s)

  1 passing
```

A full run performs eight API calls, one multipart upload and four visibility probes. VK's response time dominates the duration; the suite keeps within Cypress' default `defaultCommandTimeout` (4 s per command), `responseTimeout` (30 s per `cy.request`) and `pageLoadTimeout` (60 s), assuming a normal connection. A video of a passing run is kept at `cypress/videos/VkTest.cy.js.mp4`.

---

## Debugging

`launch.json` at the repository root is a ready-made *attach* configuration for Chrome DevTools Protocol:

```json
{
    "type": "chrome",
    "request": "attach",
    "name": "Attach to Cypress Chrome",
    "port": 9222,
    "urlFilter": "http://localhost*",
    "webRoot": "${workspaceFolder}",
    "sourceMaps": true,
    "skipFiles": ["cypress_runner.js"]
}
```

| Field | Purpose |
| --- | --- |
| `request: attach` + `port: 9222` | Connect to an already running browser instead of launching a new one |
| `webRoot` | Maps the bundled spec back to the project files |
| `sourceMaps: true` | Steps through ES modules as written, not as bundled |
| `skipFiles: cypress_runner.js` | Keeps the call stack on your code instead of Cypress internals |

Editors look for this file at `.vscode/launch.json`, so copy or move it there to make the *Run and Debug* panel pick it up.

Other useful techniques while working on the spec:

- `cy.pause()` / `cy.debug()` to stop the command queue at a specific step.
- `it.only(...)` / `describe.only(...)` to focus on a single block.
- Open DevTools in the Cypress runner and inspect the *Command Log* — every `LogUtil.log()` line is there with its `[UI]`/`[API]` prefix.
- `DEBUG=cypress:* npx cypress run` (macOS/Linux) or `$env:DEBUG='cypress:*'; npx cypress run` (PowerShell) prints Cypress' internal logs.

---

## Framework reference

### Element wrappers

Every control extends `BaseElement`, which stores a locator, a human-readable name (used in logs) and an optional parent element that scopes the lookup.

| Class | Extends | Constructor | Public API |
| --- | --- | --- | --- |
| `BaseElement` | — | `(locator, name, parentElement?)` | getters `locator`, `name`; `isDisplayed(aliasReturn)` |
| `Button` | `BaseElement` | `(locator, name, parentElement?)` | `click()` |
| `Label` | `BaseElement` | `(locator, name, parentElement?)` | `getText(aliasReturn)` — `invoke('text').as(alias)` |
| `Textbox` | `BaseElement` | `(locator, name)` | `sendKeys(text)` — `type(text)` |
| `Form` | `BaseElement` | `(locator, name)` | marker class: a container that can host nested elements |

`isDisplayed(aliasReturn)` is the only non-trivial method. It waits `Config.pollingInterval` milliseconds, probes `body.find(locator)` to avoid throwing on a missing node, resolves the element through the parent chain, reads `:visible` and publishes the boolean under `aliasReturn`:

```js
isDisplayed(aliasReturn) {
    LogUtil.log(`Проверяем видимость элемента '${this._name}'`);
    CypressUtil.wait(Config.pollingInterval);
    CypressUtil.get('body').then(body => {
        if (body.find(this._locator).length > 0) {
            this._findElement().then(element => {
                CypressUtil.wrap_alias(element.is(':visible'), aliasReturn);
            });
        } else {
            CypressUtil.wrap_alias(false, aliasReturn);
        }
    });
}
```

### Page objects

| Page object | Base | Root element | Public API |
| --- | --- | --- | --- |
| `WelcomePage` | `BasePage` | `.LoginMobilePromo__devices` | `typePhoneOrEmail(value)`, `clickSignInButton()` |
| `VkIdEnterPasswordPage` | `BasePage` | `.vkc__PromoBox__mobileBox` | `typePassword(value)`, `clickContinue()` |
| `NewsPage` | `BasePage` | `#feed_rmenu` | `clickMyPageButton()` (`#l_pr`) |
| `ProfilePage` | `BasePage` | `#owner_page_name` | `wallForm` getter |
| `WallForm` | `BaseForm` | `#profile_wall` | `getAllDisplayedPosts(alias)`, `getPostByTextContent(text, alias)`, `clickMoreWallPostButton()` |
| `PostForm` | `BaseForm` | `#<post-id>` | `getTextContent`, `getAuthorFullName`, `getAttachmentId`, `clickLike`, `isDisplayedUnlikeButton`, `isDisplayedShowNextCommentButton`, `clickShowNextCommentButton`, `getAllPostComments` |
| `CommentForm` | `PostForm` | `#<comment-id>` | Inherits everything; overrides text/author locators to `.wall_reply_text` and `.author` |

`BasePage` gives every page `isOpened(alias)` (delegates to `_baseElement.isDisplayed`) and `scrollToBottom()` (`scrollTo('bottom')`). `BaseForm` is a `BasePage` whose base element is a `Form`, which is why `WallForm` and `PostForm` can both be asserted as *opened* and used as scopes.

Notable locators, all defined once:

| Control | Selector | Where it is declared |
| --- | --- | --- |
| wall post | `div[data-post-id]` | A post root inside the wall |
| post text | `.wall_post_text` | Post body |
| author | `.PostHeaderTitle__authorName, a.author` | Author link (two historical layouts) |
| like | `div.PostButtonReactions` | Reaction button |
| unlike state | `[aria-label='Убрать реакцию «Нравится»']` | Russian aria-label of the active reaction |
| attachment | `a[aria-label='фотография']` | Photo link; its `href` is `/photo<owner>_<id>` |
| comment | `div[data-post-id]` scoped to the post | Comment root, then `#<comment-id>` |
| load more | `#wall_more_link` | Older posts |

> [!IMPORTANT]
> Several locators are Russian-language (`aria-label='фотография'`, `'Убрать реакцию «Нравится»'`). Running the suite against a UI in another language requires translating them.

### Utility classes

| Class | Members | Behaviour |
| --- | --- | --- |
| `CypressUtil` | `get(locatorOrAlias)`, `get_alias(alias)`, `visit(url)`, `wrap_alias(value, alias?)`, `return_wrap(value)`, `wait(ms)` | Thin façade over `cy.get`, `cy.visit`, `cy.wrap`, `cy.wait`; `wrap_alias` skips `.as()` when no alias is given |
| `AssertUtil` | `assertEqualsBothAlias(left, right, message)`, `assertEqualsLeftAlias(alias, value, message)` | Chai `equal` between an alias and another alias or a literal, with a human-readable message |
| `HttpUtil` | `get(query, alias)`, `post(query, body)`, `post_alias(query, body, alias)`, `build_query(baseUrl, endpoint, params)` | Raw `cy.request` wrappers plus a `Map`-based query-string builder |
| `LogUtil` | `log(message)` | `cy.log` façade used for scenario narration |
| `RandomUtil` | `getRandomString(length = 10)` | `[A-Za-z0-9]` string, used for post text, edited text and comment text |
| `VkApiUtil` | 9 static methods | Typed wrappers over VK methods — see below |

`build_query` joins base URL and endpoint, appends `?` when at least one parameter exists, then serialises the `Map` as `key=value&...` and trims the trailing ampersand. Values are **not** URL-encoded, which is safe here because all generated payloads are alphanumeric.

---

## VK API coverage

Every wrapper has the same shape: `(aliasReturn, accessToken, apiVersion, ...methodParams)`, prepends `access_token` and `v`, builds the URL through `HttpUtil.build_query`, and issues a **GET** `cy.request` whose response is published under `aliasReturn`.

| VK method | Wrapper | Parameters | Used in step | What it establishes |
| --- | --- | --- | --- | --- |
| `users.get` | `usersGet` | optional `user_ids`, `fields`, `name_case` | 1 | Owner id and display name used as the reference identity |
| `wall.post` | `wallPost` | `message`, `attachments` (at least one required) | 4 | Creates the post to observe |
| `photos.getWallUploadServer` | `photosGetWallUploadServer` | — | 6 | Returns `upload_url` for the wall photo |
| *(raw multipart upload)* | `HttpUtil.post` | form field `photo` with `picture.png` | 6 | Delivers the binary to VK storage, returns `photo`, `server`, `hash` |
| `photos.saveWallPhoto` | `photosSaveWallPhoto` | `photo`, `server`, `hash` | 6 | Turns the upload into a photo object with `owner_id` and `id` |
| `wall.edit` | `wallEdit` | `post_id`, `message`, `attachments` | 7 | Replaces the text and attaches `photo<owner_id>_<id>` to the existing post |
| `wall.createComment` | `wallCreateComment` | `post_id`, `message` | 9 | Adds the comment under test |
| `likes.getList` | `likesGetList` | `type` (`VkObjectsTypes.POST`), `item_id` | 12 | Proves the reaction registered for the owner |
| `wall.delete` | `wallDelete` | `post_id` | 13 | Removes the post and, with it, the comment and the reaction |
| `photos.createAlbum` | `photosCreateAlbum` | `title` | *(unused)* | Wrapper exists but no step calls it |

Request shape produced for every call:

```text
GET https://api.vk.com/method/wall.post?access_token=<TOKEN>&v=5.131&message=<RANDOM_TEXT>
```

Vocabulary is centralised in `enums/`, so a method rename or a new parameter touch exactly one file:

| Enum | Contents |
| --- | --- |
| `VkEndpoints` | `users.get`, `wall.post`, `wall.edit`, `photos.createAlbum`, `photos.getWallUploadServer`, `photos.saveWallPhoto`, `wall.createComment`, `likes.getList`, `wall.delete` |
| `VkParams` | `access_token`, `v`, `user_ids`, `fields`, `name_case`, `attachments`, `message`, `post_id`, `title`, `photo`, `server`, `hash`, `type`, `item_id` |
| `VkObjectsTypes` | `post` |

---

## Test data and fixtures

| Asset | Path | Role |
| --- | --- | --- |
| Upload picture | `cypress/fixtures/picture.png` | 3136x2352 image read as a binary fixture, converted with `Cypress.Blob.binaryStringToBlob`, wrapped into `FormData` and posted to the upload URL |
| Credentials | `resources/TestData.js` | Login and password typed into the UI |
| Endpoints | `resources/Config.js` | Site URL, API URL, version, token, polling interval |
| Reference run | `cypress/videos/VkTest.cy.js.mp4` | Recorded passing run, useful for reviewers who cannot execute the suite |

The upload chain is worth reading once, because it is the most intricate part of the spec:

```js
cy.fixture(PICTURE_NAME, 'binary').then(file => {
  const blob = Cypress.Blob.binaryStringToBlob(file);
  const formdata = new FormData();
  formdata.set('photo', blob, PICTURE_NAME);

  CypressUtil.get_alias(responseApiUploadServerAlias).then(response => {
    HttpUtil.post(response.body.response.upload_url, formdata).then(response => {
      CypressUtil.wrap_alias(JSON.parse(new TextDecoder().decode(response.body)), serverUploadAlias);
    });
  });
});
```

The upload server answers with `photo`, `server` and `hash`; those three values are the required input of `photos.saveWallPhoto`, and the resulting `photo<owner_id>_<id>` string becomes the `attachments` parameter of `wall.edit`.

---

## Coding conventions

| Convention | Where | Rationale |
| --- | --- | --- |
| Results are published as aliases, not returned | `utils/*` | Cypress commands are queued; aliases are the only durable cross-step channel |
| Every helper takes `aliasReturn` early | `VkApiUtil`, `BaseElement` | Makes the data flow visible at the call site |
| Selectors are private fields | `pages/**` | Nothing outside a page object knows the DOM |
| `#privateFields` for internal state | pages, `NewsPage`/`WelcomePage` | Signals non-public API on class level |
| Element names are human-readable | `framework/elements` | They appear in the Cypress command log and in failure messages |
| Runtime logs and assertion messages in Russian, identifiers and JSDoc in English | everywhere | The suite was written for a Russian-speaking team; logs read like test steps |
| Logs prefixed `[UI]` / `[API]` | spec | Instantly shows which side of the app a step exercises |
| Relative imports | all | `resources/Config` for utilities, explicit `.js` in the spec for enums |
| `static`-only utility classes | `utils/**` | Stateless helpers, no instantiation ceremony |

---

## Known limitations and gotchas

An honest inventory of everything a reviewer should know before running or extending the suite.

**Configuration and portability**

1. **Credentials are placeholders.** `token`, `login` and `password` are empty strings; nothing runs until they are filled. There is no environment-variable fallback yet.
2. **Case-sensitive import of test data.** The spec imports `../../resources/testData.js` while the file is `resources/TestData.js`. It resolves on Windows and macOS because their filesystems are case-insensitive; on Linux it fails with *Cannot find module*. Renaming the import (or the file) makes the suite portable.
3. **`node_modules/` is tracked.** The initial commit contains 13,552 dependency files although `.gitignore` lists the directory. `git rm -r --cached node_modules` plus a follow-up commit would restore the intended behaviour.
4. **Recorded artefacts are tracked.** `cypress/videos/VkTest.cy.js.mp4` (~1.1 MB) and the 840 KB fixture live in the repository. Usually `cypress/videos`, `cypress/screenshots` and `cypress/downloads` are ignored.
5. **Unused toolchain.** `@cypress/webpack-preprocessor`, `webpack`, `webpack-cli` and `webpack-dev-server` are installed but `cypress.config.js` never calls `on('file:preprocessor')`. Cypress' built-in bundler is used instead.
6. **No `baseUrl`.** The start URL is hard-coded in `Config.vkUrl` and passed to `cy.visit`, so `cy.visit('/')`-style specs are not possible.
7. **Russian-only UI strings.** `[aria-label='фотография']`, `[aria-label='Убрать реакцию «Нравится»']` and a Russian-seeded VK layout are assumed.

**Test design**

8. **One monolithic `it`.** Every check depends on the previous one, so a single failure hides all later checks and the report cannot show partial progress. Splitting into `before` hooks with aliased state, or using `cy.session()` for login, would improve diagnostics.
9. **Login happens on every run through the UI.** No `cy.session()` cache, so each execution pays the full VK ID handshake — and inherits its captcha/2FA exposure.
10. **The like check is not a real assertion.** `post.isDisplayedUnlikeButton('unlike button')` publishes an alias named `unlike button` that no later step reads, so the visibility probe looks asserted while it is not; the like is actually verified only by the API step (`likes.getList`).
11. **`isDisplayed()` is best-effort, not retried.** It waits a fixed 1000 ms and then probes once; if VK's long-poll is slow, the result is a legitimate `false` rather than a retry-until-timeout. `cy.should('be.visible')` with retry would be more robust.
12. **A fixed `cy.wait(1000)` per visibility probe.** A run performs four such probes, so four seconds are pure waiting — small here, but the pattern does not scale to a larger suite.

**Code smells found during the review**

13. **`WallForm.getAllDisplayedPosts()` would throw if used.** It passes an array of page objects to `CypressUtil.get()` → `cy.get(array)`, which is not a supported input (the right primitive is `cy.wrap`). The method is currently unused, so the defect stays latent.
14. **`usersGet()` has a tautological condition:** `if (!fields_array != null && fields_array instanceof Array)` — `!fields_array != null` is always `true`, so the guard collapses to `fields_array instanceof Array`. It behaves as intended by accident.
15. **`HttpUtil.build_query()` mishandles empty parameter maps.** It appends `?` only when `params.size != 0`, but unconditionally trims the last character, so an empty `Map` would chop the final character of the endpoint. All current callers pass at least two parameters.
16. **`Config.maxWaitSecond`, `photosCreateAlbum()`, `scrollToBottom()`, `clickMoreWallPostButton()` and `PostForm.isOpened()` are dead surface** — reserved but unreferenced by the scenario.
17. **`package.json` has no `name`, `version`, `description`, `private` or `license` fields;** the lockfile therefore records the project as `"name": "Javascript"`. Only one npm script exists (`cy:run`); there is no `cy:open` convenience alias.

**Operational risks**

18. **Captcha and 2FA.** VK may interrupt an automated login with a captcha or a confirmation code; the suite has no handling for that and will simply fail on the password step.
19. **Rate limiting.** Eight API calls plus one binary upload per run is far below VK's limits, but repeated local runs against the same account can trigger temporary restrictions.
20. **No CI, no linter, no formatter.** There is no GitHub Actions workflow, no ESLint/Prettier configuration and no retry policy (`retries` is unset).
21. **Real data is mutated.** A post is created on a real wall and deleted at the end; if the run aborts midway, the post stays behind.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Cannot find module '../../resources/testData.js'` | Case-sensitive filesystem | Change the import to `TestData.js` |
| `error_code: 5` — *User authorization failed* | Token expired, revoked or mistyped | Re-issue the token and update `Config.token` |
| `error_code: 15` — *Access denied* | Token lacks `wall`/`photos`, or the wall is closed | Regenerate the token with the required scopes; open the wall |
| `error_code: 100` — *One of the parameters is invalid* | A payload contains characters that `build_query` does not encode | Keep payloads alphanumeric (`RandomUtil` already does) |
| The post never appears without a reload | Long-poll blocked (extension, proxy, offline tab) or VK throttling | Disable blockers, retry, watch the network tab for the long-poll request |
| Assertions on the author fail | The token belongs to a different account than the logged-in one | Use one account for both |
| Login stops at the VK ID step | Captcha, 2FA or an unexpected layout change | Log in manually once in the same browser profile, or update the locators in `VkIdEnterPasswordPage` |
| `cy.get('@alias')` resolves to `undefined` | The alias is registered inside a `then()` that has not run yet | Keep the alias-first order used in the spec: create the alias, then consume it |
| Attachment assertion fails | The photo was saved to a different account, or `attachments` was passed without the `photo` prefix | Ensure the attachments string is `photo<owner_id>_<id>` |
| Cypress cannot launch Chrome | Chrome is not installed or not discoverable | Use the bundled Electron, or install Chrome |

---

## Roadmap

Ordered by value per effort, all compatible with the current design:

1. **Externalise secrets.** Read `token`, `login` and `password` from environment variables through `cypress.config.js` and `Cypress.env()`, removing them from source entirely.
2. **Cache the session.** Wrap the two login pages in `cy.session('vk', ...)` to skip the handshake on repeated runs.
3. **Split the scenario.** Turn the chain into ordered `it` blocks (create / verify, edit / verify, comment / verify, like, delete) sharing state through `before` hooks.
4. **Replace fixed waits with retrying assertions.** `cy.get('@alias').should('equal', value)` instead of `wait(1000)` + boolean probe.
5. **URL-encode query parameters** in `build_query` with `URLSearchParams`, so payloads with spaces or non-ASCII characters are safe.
6. **Fix the case-sensitive import** and add a `cy:open` script.
7. **CI.** A GitHub Actions workflow with `cypress-io/github-action`, secrets injected as env vars, and the recorded video/screenshots uploaded as artefacts.
8. **Tooling.** ESLint (`eslint-plugin-cypress`), Prettier, and a `.vscode/` folder containing `launch.json` and recommended extensions.
9. **Type safety.** JSDoc is already present on the public methods; `// @ts-check` or a migration to TypeScript would make the alias contract explicit.
10. **Negative scenarios.** Expired token, closed wall, over-long message — the `VkApiUtil` guards already throw on missing parameters and make these easy to add.

---

## Security and responsible use

- **Secrets stay out of git.** `Config.token`, `TestData.login` and `TestData.password` are committed as empty strings on purpose. If you ever filled them in locally, reset the file before committing and revoke the token.
- **Dedicated account only.** The suite posts to a real wall. Use an account you are willing to expose to automated traffic.
- **Terms of service.** Automation of `vk.com` and use of the VK API are governed by VK's own terms; automated login may be restricted. This project is an educational demonstration of a hybrid UI/API test design, not a load or scraping tool.
- **Cleanup.** The scenario deletes its own post, which also removes the comment and the reaction. A crashed run can leave residue — check the wall after an aborted execution.
- **Token scope.** Request the minimum: `wall`, `photos`, `offline`. Never grant `messages`, `friends` or `ads` to a token you do not control.

---

## Authors and license

| | |
| --- | --- |
| Author | Andrei Machnov — [@machnov-andrey](https://github.com/machnov-andrey) |
| Repository | [github.com/machnov-andrey/Vk-cypress](https://github.com/machnov-andrey/Vk-cypress) |
| Default branch | `master` |
| License | Not declared. Treat the code as an educational/portfolio artefact until a `LICENSE` file is added — all rights remain with the author. |

---

<div align="center">
<sub>Sole spec: <code>cypress/e2e/VkTest.cy.js</code> · Nine VK methods wrapped · Seven page objects · Zero page reloads</sub>
</div>
