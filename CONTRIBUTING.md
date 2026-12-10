# Contributing to the ISMOS Help Center

This guide is for anyone who writes or fixes the help pages at **https://docs.ismos.xyz**: correcting a typo, updating a guide when the platform changes, or adding a new one. You don't need to install anything; everything can be done from the GitHub website.

## Who can do what

| You are… | You can… | How |
|---|---|---|
| **A member of the repo** (write access) | Create branches, open pull requests and merge them | The steps below |
| **Anyone else** | Propose changes, but not merge them | Open a pull request from your own copy of the repo (GitHub makes the copy for you when you click **Edit page** on the site), or [open an issue](https://github.com/ismos-xyz/help-docs/issues/new) describing what's wrong |

The repo is public, so nobody needs permission to *propose* a change. Write access is only for people who publish regularly: ask an admin of the repo for it.

## The flow, in short

Every change goes through a **pull request** (PR), even small ones. `main` is what the live site shows, and Netlify publishes it automatically a minute or two after each merge.

1. Make your change on a new branch.
2. Open a pull request.
3. Check the **preview** of the site that Netlify builds for your PR.
4. Wait for the checks to pass, then merge.

## Fix or update an existing page

1. On the live site, open the page and click **Edita esta página** (**Edit page** in English, **Editar página** in Portuguese) at the bottom. It opens the file on GitHub.
2. Click the pencil icon if the editor isn't open yet, and make your changes.
3. Click **Commit changes…**. Write a short message saying what you changed (for example *Fix the attendance steps in the live classes guide*), choose **Create a new branch for this commit and start a pull request**, and confirm.
4. On the next screen click **Create pull request**.
5. **Change the other languages too.** Every page exists in Spanish, English and Portuguese, and they must say the same thing. In your PR, click **Files changed**, then use the branch to edit the other two files (see [Where the files live](#where-the-files-live)). If you can't translate one of them, say so in the PR and someone will.

## Add a new page

1. On GitHub, go to the folder of the section, for example [`src/content/docs/teachers/`](https://github.com/ismos-xyz/help-docs/tree/main/src/content/docs/teachers), and click **Add file → Create new file**.
2. Name the file **in English**, lowercase, words separated by hyphens, ending in `.mdoc`: `live-classes.mdoc`, `reset-password.mdoc`. The name becomes the page address (`docs.ismos.xyz/teachers/live-classes/`), so keep it short and don't change it later.
3. Start the file with this header (the *frontmatter*), then write the page below it:

   ```yaml
   ---
   title: Dar tu clase en vivo
   description: One sentence that says what the page solves. It shows up in search results.
   sidebar:
     order: 7
   ---
   ```

   `order` sets the position in the sidebar: lower numbers go first. Look at the other pages of the section to pick a number. Decimals are fine (`5.5`) to fit a page between two others.
4. Commit it on a new branch, as above, and open the PR.
5. In the same branch, create the **English** file at `src/content/docs/en/<section>/<same-name>.mdoc` and the **Portuguese** one at `src/content/docs/pt/<section>/<same-name>.mdoc`. **Same file name in the three languages**: that is how the site knows they are translations of each other.
6. If the page should appear on the home page, add a card in the three `index.mdoc` files (see [Home page cards](#home-page-cards)).

## Where the files live

```
src/content/docs/
├── index.mdoc            ← home page, Spanish
├── access/               ← Spanish pages (Spanish is the main language)
├── account/
├── teachers/
├── en/                   ← English: same folders, same file names
│   ├── index.mdoc
│   ├── access/ …
└── pt/                   ← Portuguese (Brazil): same folders, same file names
    ├── index.mdoc
    ├── access/ …
```

Folder and file names are always in English, in every language. Only what's inside the file is translated.

| Spanish | English | Portuguese |
|---|---|---|
| `teachers/live-classes.mdoc` | `en/teachers/live-classes.mdoc` | `pt/teachers/live-classes.mdoc` |
| `docs.ismos.xyz/teachers/live-classes/` | `docs.ismos.xyz/en/teachers/live-classes/` | `docs.ismos.xyz/pt/teachers/live-classes/` |

A new **section** (a new folder) also needs a line in `astro.config.mjs` with its name in the three languages. Ask for help with that one.

## Writing the page

Pages are written in [Markdoc](https://markdoc.dev), which is Markdown plus a few `{% … %}` tags.

### Basic formatting

```markdown
## Section heading
### Sub-heading

Normal paragraph. **Bold** for the names of buttons and menus, exactly as they appear on screen: click **Join session**.

- A bullet list
- Another item

[Link text](/teachers/sign-up/)
```

Use `##` for the sections of the page. The page title comes from the frontmatter, so don't add a `#` heading.

### Links between pages

Use the full path from the root, starting and ending with `/`, and with the language prefix in the English and Portuguese pages:

- Spanish: `[Crear una cuenta](/access/create-account/)`
- English: `[Create an account](/en/access/create-account/)`
- Portuguese: `[Criar uma conta](/pt/access/create-account/)`

### Numbered steps

Wrap step-by-step instructions in `steps`, with blank lines around the tags:

```markdown
{% steps %}

1. Open your course on the campus.
2. Click **Join session**.

{% /steps %}
```

### Notes and warnings

```markdown
{% aside type="tip" title="Optional title" %}
A useful tip.
{% /aside %}
```

`type` can be `note` (default), `tip`, `caution` (something people get wrong) or `danger` (something that can't be undone).

### Images and screenshots

1. Upload the image to `src/assets/screenshots/<section>/` with **Add file → Upload files**. Use a descriptive English name: `live-classes-waiting-users.png`.
2. Insert it with a path *relative to the page*. From a Spanish page in `teachers/` that is three levels up:

   ```markdown
   ![The Waiting Users panel with the Allow everyone button](../../../assets/screenshots/teachers/live-classes-waiting-users.png)
   ```

   From an English or Portuguese page (`en/teachers/`, `pt/teachers/`) it is four levels: `../../../../assets/screenshots/…`.
3. Write the text in brackets: it describes the image to people who can't see it.

**Before uploading a screenshot, crop out anything personal.** The repo and the site are public. Check for email addresses, inboxes, other browser tabs, the bookmarks bar, names of students, attendance passwords and QR codes. Crop to the part of the screen the step is about. If the interface is in one language, use that screenshot only on the page in that language.

### Home page cards

The home page (`index.mdoc` in each language) has cards that link to the main guides, split between students and teachers. To add one, copy an existing `linkcard` line in the right block and change it:

```markdown
{% linkcard title="Dar tu clase en vivo" description="Abrir la sala, admitir alumnos, diapositivas y asistencia." href="/teachers/live-classes/" /%}
```

Do the same in `en/index.mdoc` and `pt/index.mdoc`, with the translated text and the `/en/` or `/pt/` link.

### Style

- Talk to the reader directly and informally: *tú* in Spanish, *you* in English, *você* in Portuguese.
- One action per step. Say where things are on screen (*bottom left*, *in the left menu*).
- Button and menu names in **bold**, exactly as they appear on screen.
- Say *why* when it isn't obvious: *Do this a few days ahead, so there's time to fix it if something fails.*

## Renaming or moving a page

Avoid it: other sites and the campus link to these addresses. If you really need to, add a line to `public/_redirects` for each language so the old address keeps working:

```
/teachers/old-name/       /teachers/new-name/       301
/en/teachers/old-name/    /en/teachers/new-name/    301
/pt/teachers/old-name/    /pt/teachers/new-name/    301
```

Also update the links that point to the old address (search for it in the repo).

## Checking your change before merging

Open your pull request and look at the checks at the bottom:

- **Netlify** builds a preview of the whole site with your change at `https://deploy-preview-<PR number>--libreriadocumentation.netlify.app`. For PR 12, that's `https://deploy-preview-12--libreriadocumentation.netlify.app`. Open it and read your page in the three languages. If a page is broken or the build fails, the Netlify check fails.
- **gitleaks** looks for passwords, keys or tokens in the change. If it fails, don't merge, and ask for help: anything pasted in a commit stays in the history even after it's deleted.

When the preview looks right and the checks are green:

- **Small fixes** (typos, an updated step, a better sentence): merge it yourself with **Merge pull request**.
- **New pages, new sections, renamed pages or changes to the configuration**: ask an admin of the repo to review it first, in the PR comments.

After merging, click **Delete branch**. The live site updates in a minute or two.

## Working on your computer (optional)

If you'd rather edit in your own editor and see the site as you type:

```sh
git clone https://github.com/ismos-xyz/help-docs.git
cd help-docs
npm install
npm run dev        # the site at http://localhost:4321, reloads on every save
npm run build      # the same check Netlify runs; it must finish without errors
```

You need Node 22 or newer. Then create a branch, commit, push and open the PR as usual. The [README](README.md) has the technical details.
