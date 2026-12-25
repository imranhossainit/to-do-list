# Daymark

A simple, polished workspace for keeping projects moving. Build flexible to-do lists, track completed work, and save the URLs of pages you finish—all in one place.

**Daymark saves automatically in your browser.** No account, database, or dependency installation is required.

## What you can do

### To-do lists

- Create as many project lists as you need.
- Add tasks one at a time and remove tasks when plans change.
- Mark tasks complete and see completed and remaining counts.
- Open **View** for a clean, read-only project page.
- Open **Edit** to change the project title and manage tasks.

### Done projects

- Keep completed pages together under a project title.
- Add page URLs one at a time; each new page is dated automatically.
- Mark saved pages complete or incomplete, or remove them in **Edit** mode.
- Use **View** for a clean, read-only project record.

Deleting a project asks for confirmation.

## Run locally

You need [Node.js](https://nodejs.org/) 18 or newer. From the project folder, run:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser. There are no packages to install.

## Save data

Project data is stored in the browser's `localStorage`. Refreshing the page keeps your lists, but data stays in that browser profile and does not sync to another device. Localhost and your GitHub Pages site have separate browser storage. Clearing browser site data removes saved projects; make a backup before clearing it.

## Publish with GitHub Pages

1. Push the project to GitHub.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then save.

The root `index.html` is the GitHub Pages entry point. The `public/` folder contains the app's JavaScript and styles. `server.js` serves the same app locally.

## Push this project to GitHub

For the repository `https://github.com/imranhossainit/to-do-list`, run these commands from the project folder:

```bash
git init
git add .
git commit -m "Build Daymark task manager"
git branch -M main
git remote add origin https://github.com/imranhossainit/to-do-list.git
git push -u origin main
```

If `origin` is already configured, update it instead of adding it again:

```bash
git remote set-url origin https://github.com/imranhossainit/to-do-list.git
```

## Project files

```text
.
├── index.html          # GitHub Pages entry point
├── package.json        # npm start command
├── server.js           # Local static web server
├── README.md           # Project guide
└── public/
    ├── index.html      # Local server app shell
    ├── worklist.css    # Responsive interface styles
    └── worklist.js     # To-do, project, and browser storage behavior
```
"# to-do-list" 
