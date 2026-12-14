# Making your own DDrovr recipes

A recipe is what DDrovr follows when you choose **New project → From a recipe**.
It says how to set up DDEV, what to ask you, and which commands to run. You can
make one for a CMS DDrovr doesn't include, for your company's starter site, or
for anything else you set up more than once.

You need DDrovr 1.5 or later. You don't need to write any code or JSON, but you do
need to know the commands that install your site.

- [Copy one or start blank?](#copy-one-or-start-blank)
- [Example: a recipe for Bolt](#example-a-recipe-for-bolt)
- [Questions and answers](#questions-and-answers)
- [Common patterns](#common-patterns)
- [When a step fails](#when-a-step-fails)
- [Sharing recipes](#sharing-recipes)
- [Editing the file yourself](#editing-the-file-yourself)

## Copy one or start blank?

**Copy** when a built-in recipe is close to what you want, such as WordPress with
your usual plugins. In **New project**, choose the recipe, open the **⋯** menu
beside it and choose **Duplicate…**. Built-in recipes can't be edited, only
duplicated. The copy keeps settings the form has no field for, such as the DDEV
project type.

**Start blank** for anything else: click **New recipe…** at the top of New
project. A blank recipe uses DDEV's plain `php` type.

## Example: a recipe for Bolt

[Bolt](https://boltcms.io) is a CMS that isn't built into DDrovr. This is how its
recipe was made, including the parts that went wrong.

### 1. Try the commands in Terminal

Work out the commands before you open the form. In a new, empty folder:

```sh
ddev config --project-type=php --docroot=public --omit-containers=db
ddev start
ddev composer create-project bolt/project --no-interaction
ddev php bin/console doctrine:schema:create --no-interaction
ddev php bin/console bolt:add-user --developer --no-interaction -- admin 'example-Pass-1' me@example.com admin
```

- `--docroot=public` is the folder the website is served from. Look for the one
  that holds `index.php`.
- `--omit-containers=db` means no database server. Bolt keeps its data in an SQLite
  file, so it doesn't need one.
- Bolt's own setup command, `bolt:setup`, stops to ask for a username even with
  `--no-interaction`. Nobody can answer inside a recipe, so the last two commands do
  its work instead.

Check that the site opens and that you can sign in. Then remove the test project
with `ddev delete`, and delete the folder.

### 2. Fill in the form

Click **New recipe…** and enter:

| Field | Value |
|---|---|
| Name | `Bolt` |
| Start from | Blank |
| Description | `Bolt with an admin user and a SQLite database. No sample content.` |
| PHP | DDEV's default |
| Database | None |
| Web root | `public` |

Those settings replace `ddev config`, and DDrovr runs `ddev start` itself, so
neither is a step.

Under **Questions**, add three:

| Label | Kind | Default answer |
|---|---|---|
| Admin username | Text | `admin` |
| Admin email | Email | |
| Admin password | Password | |

Under **Steps**, use **Add command** for each of these. You can paste a command with
or without `ddev` in front:

```text
composer create-project bolt/project --no-interaction
php bin/console doctrine:schema:create --no-interaction
php bin/console bolt:add-user --developer --no-interaction -- {{param.adminUsername}} {{param.adminPassword}} {{param.adminEmail}}
```

The parts in `{{…}}` are replaced with the answers. The form shows which one to use
under each question.

Then use **Add page to open** and enter `/bolt`, so the admin opens when the site is
ready. In **Notes**, enter `Sign in at {{primaryUrl}}/bolt as
{{param.adminUsername}}.`

Click **Save recipe**. It's now under **Your recipes**.

### 3. Run it

Choose the recipe, answer the questions, give the project a name such as
`bolt-test`, and click **Create project**. Each step gets a tick as it finishes.

This one fails at `bolt:add-user`. The output ends with a message that the display
name must be text, "null given". Bolt needs a fourth value that its help calls
optional.

### 4. Fix it and run it again

1. Click **Remove what was created**. DDrovr deletes the DDEV project and moves the
   new folder to the Trash.
2. Open New project, choose Bolt, then **⋯ → Edit…**.
3. Add a display name to the end of the step. The username will do:
   `… {{param.adminEmail}} {{param.adminUsername}}`
4. Save, and create the project again.

It now finishes in under a minute and opens the admin, where you can sign in. The
home page says "Content not found" until you add some content.

## Questions and answers

Add a question for anything that changes from one project to the next. Each has a
kind:

| Kind | Use it for |
|---|---|
| Text | Something that must be filled in |
| Text (optional) | Something that can be left empty |
| Email | An email address; anything else is refused |
| Password | At least 8 characters. DDrovr suggests a strong one, and hides it in the steps, the output and its log |
| Hidden text | A token or licence key. Hidden in the same way, but not suggested |

To use an answer, put its `{{param.…}}` in a command, a page to open, or the notes.
These are always available too:

| Write | You get |
|---|---|
| `{{project}}` | The project's name |
| `{{primaryUrl}}` | Its address, such as `https://bolt-test.ddev.site` |
| `{{approot}}` | Its folder on your Mac |
| `{{timestamp}}` | The time as a number, such as `1765700000`. Handy for names that must differ each time |

An answer always stays in one piece, even with spaces or quotes in it, so you don't
need quotes around `{{param.siteName}}`.

Commands that start with `exec` are different. DDEV passes those to a shell, which
changes characters such as `$`. When one uses an answer, write
`exec --raw -- your-command {{param.siteName}}`.

Try your recipe once with an awkward password, such as `A b$1"c'=9Zx-`, and sign in
with it. Some installers change or cut passwords without saying so.

## Common patterns

### Your own starter from Git

If the repository already has a `.ddev` folder, you don't need a recipe: use **New
project → Clone from Git**. Otherwise:

```text
exec git clone --depth=1 https://github.com/your-company/starter.git .starter
exec rm -rf .starter/.git .starter/.ddev
exec cp -R .starter/. .
exec rm -rf .starter
composer install --no-interaction
```

It goes through a `.starter` folder because the project folder already holds DDEV's
settings, and Git only clones into an empty one. For a private repository, use its
`git@…` address and run `ddev auth ssh` in Terminal first, so DDEV can use your key.
Don't put a token in the address: it would be saved in the recipe.

### Import a database

If your starter includes a dump:

```text
import-db --file=seed.sql.gz
```

The path starts from the project folder.

### Build the front end

```text
npm install
npm run build
```

Don't use a command that keeps running, such as `npm run dev`. The recipe would
never finish.

### A site without a database

Set **Database** to **None**. DDEV then runs no database server,
and DDrovr hides snapshots for the project.

### A CMS that installs in the browser

Download the files with steps, then use **Add page to open** for the installer, such
as `/install`. Put what to type in the notes. With DDEV's database, the host, name,
user and password are all `db`.

## When a step fails

Read the end of the **Output**. **Keep it** leaves the project in place so you can
try the command in Terminal. **Remove what was created** clears it away so you can
run the recipe again.

**It stopped to ask something.** Steps run with nobody at the keyboard. Look in the
command's help for `--no-interaction`, `--yes` or `-y`, and for options that answer
its questions.

**It uses `&&` or `|`.** Those only work in a terminal. Make each command its own
step. If they must run together, put them in quotes after `exec`:
`exec "first-command && second-command"`.

**Every step worked, but the site shows 403 or 404.** The web root is probably wrong.
It's the folder inside the project that holds `index.php`, often `public` or `web`.
Some systems also show 404 until you add a page.

**The step has a tick, but nothing was installed.** DDrovr goes by whether the
command reports an error, and some installers don't. Add a step that fails when the
result is missing, such as `exec test -f config/settings.php`.

**It worked in Terminal but not here.** Commands copied from a web page can carry
curly quotes or long dashes. Retype them. The form warns you when it sees any.

## Sharing recipes

Choose the recipe, then **⋯ → Export…**, and send the file. The other person
clicks **Import recipe…** in New project.

A recipe can run commands on their computer, so DDrovr first shows everything in the
file: the commands, the files it creates, the pages it opens and the questions it
asks. It points out anything unusual, such as a file that would also change projects you
already have. Nothing is saved until they click **Import
recipe**. Do the same with files you receive, and only import recipes from people you
trust.

Before you export, look for things others shouldn't see:

- passwords, tokens and licence keys typed into a step or a default answer (ask for
  them with a Password or Hidden text question instead)
- private server and repository addresses
- names and email addresses

**Show file** in the form shows exactly what the file contains. The answers you give
when you create a project are never saved in the recipe.

## Editing the file yourself

You never have to, but a few things can only be done in the file. Recipes are saved
as `.json` files in `~/Library/Application Support/DDrovr/Packs/`. To get there,
choose **⋯ → Show in Finder**, or **Settings → Reveal user packs folder**. After
changing a file, click **Settings → Reload packs**. If there's a mistake, it's
explained there.

This is the finished Bolt recipe:

```json
{
  "ddrovrPack": 0,
  "id": "user.bolt",
  "name": "Bolt",
  "version": "1.0.0",
  "recipes": [
    {
      "id": "new-bolt",
      "title": "Bolt",
      "description": "Bolt with an admin user and a SQLite database. No sample content.",
      "config": { "projectType": "php", "docroot": "public", "omitDatabase": true },
      "params": [
        { "id": "adminUsername", "label": "Admin username", "pattern": "^.+$", "default": "admin" },
        { "id": "adminEmail", "label": "Admin email", "pattern": "^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$" },
        { "id": "adminPassword", "label": "Admin password", "pattern": "^.{8,}$", "secret": true, "generate": "password" }
      ],
      "steps": [
        { "ddev": ["composer", "create-project", "bolt/project", "--no-interaction"] },
        { "ddev": ["php", "bin/console", "doctrine:schema:create", "--no-interaction"] },
        { "ddev": ["php", "bin/console", "bolt:add-user", "--developer", "--no-interaction", "--",
                   "{{param.adminUsername}}", "{{param.adminPassword}}", "{{param.adminEmail}}", "{{param.adminUsername}}"] },
        { "open": "/bolt" }
      ],
      "notes": "Sign in at {{primaryUrl}}/bolt as {{param.adminUsername}}."
    }
  ]
}
```

### The file

| Field | Meaning |
|---|---|
| `ddrovrPack` | Always `0` |
| `id` | Must be different in every file. Letters, digits, dots, dashes and underscores. A file with a built-in recipe's id replaces the built-in |
| `name`, `version` | Shown in Settings |
| `recipes` | One or more recipes |

### A recipe

| Field | Meaning |
|---|---|
| `id` | Must be different from other recipes in the file |
| `title`, `description` | Shown in New project |
| `config` | DDEV's settings, below |
| `params` | The questions, below |
| `steps` | What to run, below |
| `notes` | Shown when the project is ready |

### `config`

| Field | Meaning |
|---|---|
| `projectType` | A [DDEV project type](https://ddev.readthedocs.io/en/stable/users/quickstart/), such as `wordpress` or `laravel`. Use `php` if none fits |
| `docroot` | The web root |
| `phpVersion` | Such as `"8.3"` |
| `database` | Such as `"mysql:8.0"`, `"mariadb:10.11"` or `"postgres:16"` |
| `omitDatabase` | `true` for no database. Don't use it with `database` |
| `webserverType` | `nginx-fpm`, `apache-fpm`, or `generic` when your steps set up their own server |
| `nodejsVersion` | Such as `"22"` |

### `params`

| Field | Meaning |
|---|---|
| `id` | Used as `{{param.id}}` |
| `label` | The question |
| `pattern` | A regular expression the answer must match |
| `default`, `placeholder` | The answer to start with, and an example shown while it's empty |
| `secret` | `true` hides the answer in the steps, the output and the log |
| `generate` | `"password"` suggests a random one |

### `steps`

Each step does one of these:

| Step | What it does |
|---|---|
| `{ "ddev": ["composer", "install"] }` | Runs a DDEV command. Each word is its own item in the list |
| `{ "open": "/admin" }` | Opens a page of the new site |
| `{ "write": { "path": "web/robots.txt", "content": "User-agent: *\n" } }` | Creates a file in the project. It never replaces one |
| `{ "snapshot": "installed-{{timestamp}}" }` | Takes a database snapshot |

`write`, `snapshot`, `placeholder`, `pattern` rules of your own, `projectType`,
`webserverType` and `nodejsVersion` have no field in the form. If you open the
recipe in the form later, they're kept.
