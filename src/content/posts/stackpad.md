## Why I built this

When I switch projects, opening the editor is the easy part. Then I have to start the frontend in one folder, the API in another, and remember what else that project needs before I can see it running. Do that for two projects and suddenly half the terminals on my screen exist to answer one question: *which app is this?*

I built **StackPad** so I could save a project once and bring its whole local stack up with one click. If I want my portfolio and my webring open side by side, I can launch each from the same window and leave both running. I can jump between their logs, open the URL each dev server printed, and see at a glance what actually came up.

The one-click part starts after setup. StackPad saves the commands and working folders so I can skip the terminal setup next time. The services still take their usual time to start, and they run on my machine.

<figure class="img-frame">
  <img src="https://raw.githubusercontent.com/SayanNnd/StackPad/0.1.0/docs/screenshots/projects.png" alt="StackPad Projects screen with saved projects, live runs, and an Add project button" loading="lazy">
  <figcaption>Fig 1. Saved projects and live runs in StackPad. I can switch what I'm looking at without stopping what I'm running.</figcaption>
</figure>

## A project is a folder. An instance is a command.

The project is the thing I want to come back to tomorrow. The instances are the things I might want to restart in the next five minutes. A monorepo might look like this:

```text
my-project/
└── apps/
    ├── web/   → npm run dev
    └── api/   → npm run start
```

I save `my-project` once. The web instance still starts in `apps/web`; the API starts in `apps/api`. Each has its own executable, arguments, working directory, and environment settings. Two instances can even share a folder. The folder tells StackPad *where* to start a command; the instance says *which run* the logs and controls belong to.

That distinction shows up everywhere. **Run** on the Projects screen starts the group. **Restart** on the API row only restarts the API. Click the frontend row and the log viewer follows the frontend. If I go back to Projects and open something else, the first project's processes keep running. The detail screen is a view of the run; it doesn't own the run.

## Putting it through a real project

During testing I used scratch copies of this site and my webring. StackPad detected this site's Vite command, showed the live run in the sidebar, and picked up the URL Vite printed. I could open the site from that link without checking the terminal for a port.

The webring was a better test because it had a frontend and a backend. The frontend responded with HTTP 200. The backend's `npm run start` expected a compiled `dist/src/server.js` that wasn't in the scratch copy, so it exited with code `1`. StackPad showed the API failure on its own row while the frontend kept serving. That's what I wanted out of a shared workspace for my dev projects: I can see the entire setup at once and still deal with one problem at a time.

## How StackPad guesses what to run

The detector walks the root and up to two levels of subfolders, skipping places like `node_modules` and `.git`. It reads manifests and looks at scripts, dependencies, and lockfiles. A Vite project gets a `dev` suggestion when that script exists. For a plain Node project, `start` is usually the first pick, with `dev` as a fallback. It builds an editable draft: the folder, package-manager executable, and arguments to run the script.

The webring test shows exactly where that approach runs out of information. The detector correctly found a `start` script. It couldn't establish that someone had built the file the script needed. A command can be a reasonable suggestion and still fail on the first run. Keeping it editable lets me fix the recipe without treating every build tool or project convention as another special case.

I can add a folder I already have or clone a GitHub repository by URL. Either way, I get to review the suggested commands before anything runs. If StackPad proposes an install, it shows the command and the folder first. It can group instances that share a package workspace, so a frontend and API using the same workspace don't get two copies of the same install step. I can save the project without installing anything, which is handy if I already set it up myself.

My favorite edge case here is a failed install that leaves behind a lockfile. The next attempt may now call for a different command. The old confirmation was for the command that failed, so StackPad asks again before using the new one. A retry button sounds simple until the first attempt changes the thing you're retrying.

## How concurrent runs stay independent

Imagine StackPad starts `npm run dev`. The process it directly launches can be a wrapper; a descendant might be the one holding the port. If I stop the wrapper and declare victory, the dev server can keep answering. Then the next run either hits `EADDRINUSE` or starts on a different port, leaving me with two servers and a very misleading Stop button.

The key was to make **the process tree** the unit of ownership. Each instance gets a Windows **Job Object**. Here's the launch sequence, simplified:

```text
Create the Job Object with kill-on-close enabled
        ↓
Create the command's process suspended
        ↓
Assign the process to the job
        ↓
Resume the process
```

That order is the important bit. If the process gets to run before assignment, it has a chance to spawn a child before StackPad owns the tree. Starting suspended closes that gap. The frontend and API get different jobs, so forcing the API to stop doesn't take down the frontend with it.

On shutdown, StackPad tries a targeted `Ctrl+Break` when it can verify the console and process group. It then gives the whole tree up to **500 ms** to exit. If it can't verify the console or a process stays alive past that deadline, it terminates only that instance's job. There's also a test that forcibly exits the app's test host and checks that its child *and grandchild* release the files they were holding. With kill-on-close, the app doesn't need a final turn to clean up.

## A scary log line isn't a dead process

The first time you give an app an “errors only” filter, it's tempting to reuse that decision for the status badge. But a server can print `Error` on a bad request and keep serving the next one. It can also exit with code `1` and say almost nothing.

StackPad uses different signals for those two jobs:

| What happened | What StackPad does |
| --- | --- |
| A line looks like an error | Highlights it and includes it in the error filter |
| A command exits with code `0` | Marks it **Exited** |
| A command exits with a nonzero code | Marks it **Failed**, unless the exit came from a requested stop |
| StackPad requested the stop | Marks it **Stopped** |

The Windows backend captures stdout and stderr separately. In the Rust session, each completed line is tagged with its instance, checked for configured environment values to redact, and passed through log saving, error classification, and URL detection. Saved log files cap at **20 MB each**. When one hits the cap, it gets a truncation marker, while the live viewer keeps receiving new output. A noisy server can be exactly the one I want to watch.

### The URL is in there somewhere

Here's the kind of output a human has no trouble reading:

```text
➜  Local:   http://localhost:5173/
➜  Network: http://192.168.1.20:5173/
```

The scanner strips terminal color escapes before looking for addresses. For HTTP links it looks for loopback URLs with a valid port, gives `Local:` priority over a qualifying `Network:` candidate, and honors a manually configured browser URL. Expo's `exp://` address is tracked separately so it can feed the QR action.

I like this feature because it drops a small but constant chore. If the dev server picked a different port this time, the link can come from what the process actually printed. That link records an observation from the log; it doesn't mean the app has verified that every route is ready.

<figure class="img-frame">
  <img src="https://raw.githubusercontent.com/SayanNnd/StackPad/0.1.0/docs/screenshots/project-detail.png" alt="StackPad Project Detail with per-instance run controls and a log pane for the selected instance" loading="lazy">
  <figcaption>Fig 2. Project Detail keeps the instance controls and the selected instance's output on the same screen.</figcaption>
</figure>

## What happens to my `.env`?

There are two things I wanted here: keep using the project's existing `.env` as the default, and sometimes run an instance with a different configuration without editing that file every time.

The **Default** environment uses the working folder's `.env` if present. An alternate profile can overlay selected values at launch. If the file sets `PORT` and `API_BASE_URL`, a profile that only changes `API_BASE_URL` leaves `PORT` alone. Profiles are selected per instance, and a running process keeps the environment it started with. To use a new selection, restart the instance.

Alternate values are stored in the local encrypted vault. The ordinary project metadata is still readable, and an instance using only its default file doesn't need a vault unlock. On first setup, `.env.example` can supply field names and placeholders, but those examples don't become runtime values. Import is explicit, and creating a new `.env` won't overwrite an existing one.

The deceptively hard part was editing an existing file. An editor that rewrites `.env` as a fresh list of `KEY=value` pairs can bulldoze comments, change formatting, or clobber changes made in another editor while the form was open. StackPad checks the file revision before saving and preserves existing syntax, comments, and Windows line endings. There's still a small race if something changes the file between the final check and commit; the revision check catches a stale form, but it isn't a lock on other editors.

## What's under the window

The Rust core has no desktop UI dependency. It handles detection, launches, logs, storage, and run state. The Windows-specific process code stays behind `ProcessBackend`. The desktop controller owns live sessions and exposes commands and events to a TypeScript UI in Tauri. The CLI drives the same core:

```text
Desktop UI ──→ desktop controller ──┐
                                    ├──→ Rust core ──→ Windows process backend
CLI ────────────────────────────────┘
```

That split gave me two ways to test the same feature. With a fake backend, a test can make one instance fail at an exact moment and see how the session reports it. With real child processes, a Windows integration test can check that a stubborn descendant stops and an unrelated sibling survives. The fake is useful for proving the state transitions. It can't prove that Windows gave the port back.

I used coding agents for much of the implementation and test writing, while I set direction and reviewed the decisions. One thing the project taught me was to test the interaction between features. A test can prove two commands start, and another can prove a log line reaches the UI. The webring run answered the question I actually had: when one command fails, can I tell which one it was and keep using the rest of the stack?

## What I'd like to build next

The missing piece I keep coming back to is **readiness**. Starting the API and the frontend together is enough for a lot of dev setups. It's less useful when the API needs to finish migrations first, or when another process must wait for a health check. “The process is running,” “a port is listening,” and “the service is ready” can all happen at different times. I'd like that distinction to be visible in the app rather than hiding a sleep in somebody's launch script.

I'd also like to make setups shareable. Right now, saving a recipe saves *my* setup. Putting a recipe in the repository could make a fresh clone much easier to run. The interesting question is what a teammate should inherit: commands and working folders are useful; my environment values shouldn't come along for the ride.

The workflow I wanted is finally there: open StackPad, click **Run** on the project I want, and get straight to working on it. When I need another project, I can start that too without tearing down the first.

## Try it

The [first Windows x64 release](https://github.com/SayanNnd/StackPad/releases/tag/0.1.0) has an installer and a portable ZIP. The [source and setup instructions](https://github.com/SayanNnd/StackPad) are on GitHub. If you like poking around from a terminal, the repo's sample monorepo is a quick way to see what StackPad detects without launching anything:

```powershell
cargo run --locked -p stackpad-cli -- detect tests/fixtures/monorepo-front-back
```
