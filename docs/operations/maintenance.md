# Runbook: maintaining inkboard

- **Status:** draft
- **Last verified:** never
- **Runs on:** a clone on a Windows PC, and the repository on GitHub
- **See:** [how a change reaches `main`](../../AGENTS.md#commands), [the image export](../page-and-link.md#image-export), and [device-setup.md](device-setup.md) for the tablet

What is done again and again with inkboard itself: proving that an exported picture has not changed, taking screenshots, and making a release. The one thing to know first: everything here ends in a public repository, so nothing personal may be
drawn, shown or written.

## Roles

| Role | Does |
|---|---|
| Owner | says yes to each push, tag and release. Keeps this runbook true |
| Contributor or operator, a person or an agent | runs the checks of the export and takes screenshots without asking. Prepares a release on a branch |

## Start here

| You see, or want to | It means | Do this |
|---|---|---|
| `test_the_painted_test_card_matches_the_page_export` fails | the pixels of `inkboard snapshot` or of the test card have changed. That is a fault, unless it was the purpose. The test does not see a change in the page | find the change first. If it was intended, [take the hash of the Screen export again](#check-or-renew-the-hash-of-the-screen-export). When it was the painting in the command that changed, make the same change in the page before that |
| Change the page's script, style or drawing | an exported picture can change in ways that no unit test sees | [Prove that the Sketch export is unchanged](#prove-that-the-sketch-export-is-unchanged), and [check the hash of the Screen export](#check-or-renew-the-hash-of-the-screen-export) |
| Replace a picture in the README | | [Take a new screenshot](#take-a-new-screenshot) |
| Release a version | | [Make a release](#make-a-release) |
| A released version has a fault | | [Make a release](#make-a-release) with the correction, and the next number. A tag that is out is not moved |

## Prove that the Sketch export is unchanged

- **Severity:** planned. Before a change to the page is merged
- **Duration:** a few minutes
- **Needs:** a clone, and Chrome or Edge
- **Last run:** 28-12-2026, passed. A script did the steps in an Edge without a window

### When to use it

- You have changed `src/inkboard/static/`, and the exported picture shall stay the same.

### Before you start

- Take the baseline **before** the change, or from `main`, and in the same browser. It is kept in that browser's storage for the address `http://127.0.0.1:8010`.

### Steps

1. Start a replay in the repository folder:

   ```powershell
   uv run inkboard serve --source replay --replay tests\fixtures\rm2-sample.bin --speed 0 --port 8010
   ```

2. Open <http://127.0.0.1:8010>, load it again with Ctrl+Shift+R, choose **Sketch**, and wait until it says `11 strokes`. Do not go on before the replay has finished: a page that connects while it runs can get a few points twice.
3. Run this in the console of the browser, once in Vertical and once in Horizontal:

   ```js
   (async () => {
     let blob = null;
     const oc0 = URL.createObjectURL, ck0 = HTMLAnchorElement.prototype.click;
     URL.createObjectURL = (b) => { blob = b; return oc0.call(URL, b); };
     HTMLAnchorElement.prototype.click = function () {};
     try {
       document.getElementById("save").click();
       for (let i = 0; i < 60 && !blob; i++) await new Promise(r => setTimeout(r, 50));
       const bmp = await createImageBitmap(blob);
       const oc = new OffscreenCanvas(bmp.width, bmp.height);
       const x = oc.getContext("2d"); x.drawImage(bmp, 0, 0);
       const d = x.getImageData(0, 0, bmp.width, bmp.height).data;
       const h = [...new Uint8Array(await crypto.subtle.digest("SHA-256", d))].map(b => b.toString(16).padStart(2, "0")).join("");
       const key = "export." + document.getElementById("sheet").dataset.view;
       const base = localStorage.getItem(key);
       if (!base) localStorage.setItem(key, h);
       return { w: bmp.width, h: bmp.height, prefix: h.slice(0, 8), same: base ? base === h : "baseline" };
     } finally { URL.createObjectURL = oc0; HTMLAnchorElement.prototype.click = ck0; }
   })()
   ```

   **Check:** the first run in each view reports `same: "baseline"`.
4. Make the change, start the server again, and repeat steps 2 and 3.

### Verify

- It reports `same: true` in both views.

### The way back

none. It changes nothing in the repository. To take a new baseline, remove the keys `export.vertical` and `export.horizontal` from the browser's local storage.

## Check or renew the hash of the Screen export

- **Severity:** planned. Before a change to the page is merged
- **Duration:** a few minutes
- **Needs:** a clone, and Chrome or Edge
- **Last run:** 28-12-2026, passed as a check. A script did steps 1 to 3 in an Edge without a window and with an empty profile

### When to use it

- **To check:** you have changed anything in `src/inkboard/static/`, and the Screen export shall stay the same.
- **To renew:** you have changed the test card, the painting of the menu or the page's Screen export on purpose.

`PAGE_TEST_CARD_RGBA_SHA256` in `tests/test_pull.py` is the SHA-256 of the pixels in the page's own Save PNG of the test card. It ties `inkboard snapshot` to the page. It covers Vertical only, so look at a picture in Horizontal
afterwards.

### Steps

1. Close every page that shows inkboard, and every private window. The test card changes with each picture that is fetched, and the hash belongs to the first. Then start a new replay without `--loop`:

   ```powershell
   uv run inkboard serve --source replay --replay tests\fixtures\rm2-sample.bin --speed 0 --port 8010
   ```

2. Open <http://127.0.0.1:8010> in a new private window, which has no old script and no remembered choices. It opens in **Sketch** and **Vertical**, with **Copy menu** off. Wait until it says `11 strokes`. Open the console, and have the script of step 3 ready on
   the clipboard. Then choose **Screen** once. Until the hash is taken, do not press Refresh, change the view, load the page again, go to another tab, or minimise or cover the window: a page that is hidden and shown again
   fetches a new picture. If it happened, start again from step 1.
3. Run the script from [Prove that the Sketch export is unchanged](#prove-that-the-sketch-export-is-unchanged) in the console, without its three lines that name `key` or `localStorage`, and with the last line of the `try` block replaced by
   `return { w: bmp.width, h: bmp.height, hash: h };`.
   **Check:** it reports `w: 1404, h: 1872`.
4. Only to renew it: put the hash in `PAGE_TEST_CARD_RGBA_SHA256`, and say in the commit or the pull request why it changed. When the page's export was changed, make the same change in `src/inkboard/services/pull.py`, which writes the
   picture for the command.

### Verify

- **After a check:** the hash is the one in `PAGE_TEST_CARD_RGBA_SHA256`. If it is not, do it once more from step 1. If it still is not, the page's export has changed: correct the page, and leave the constant. The tests do not tell you, because they never run the page.
- **After a renewal:** `uv run pytest -q tests/test_pull.py` passes. That also shows that the command writes the same pixels as the page.

### The way back

`git restore tests/test_pull.py`, before it is committed. If you changed `src/inkboard/services/pull.py` in step 4, undo that change too.

## Take a new screenshot

- **Severity:** planned
- **Duration:** not known
- **Needs:** a tablet that is set up, and the USB cable
- **Last run:** never run as written. Last done 29-10-2026

### When to use it

- The page looks different from `docs/images/inkboard.png`, which the README shows, or from `docs/images/social-preview.png`, the preview of the repository on GitHub, 1280 × 640.

### Steps

1. Connect over the USB cable, so that the chip shows no network address.
2. Draw something that is not personal, and take the picture of the page.
3. Save it with the same name in `docs/images/`. Git ignores a PNG anywhere else in the repository.
4. When the preview has changed, the owner uploads it in the settings of the repository on GitHub.

### Verify

- Open the file and look: no address, no name, nothing else from the screen. The text for it in the README still describes what it shows.

### The way back

`git restore docs/images/`, before it is committed. After a push, the picture stays in Git.

## Make a release

- **Severity:** planned
- **Duration:** not known
- **Needs:** the owner's yes, the right to push to the repository, `gh`, and what the checks need
- **Last run:** never run as written. Last done 26-11-2026

### When to use it

- The owner wants what stands under Unreleased in [CHANGELOG.md](../../CHANGELOG.md) to have a version. Which number it gets follows [Semantic Versioning](https://semver.org/).

### Before you start

- `main` is green on GitHub, and the clone has no changes that are not committed.
- Stop `serve` if it runs from this clone. It holds `inkboard.exe` open, and `uv sync` in step 2 then fails.
- `<VERSION>` below is the new number, such as `1.4.0`, without a `v`.

### Steps

1. Make a branch from the newest `main`:

   ```powershell
   git switch main
   git pull --ff-only
   git switch -c release/<VERSION>
   ```

2. Change `version` in `pyproject.toml`, and let uv bring the lock along:

   ```powershell
   uv lock
   git diff uv.lock
   uv sync --locked
   ```

   **Check:** the difference is the one line with inkboard's version.
3. In `CHANGELOG.md`, give Unreleased the version and the date, put a new, empty Unreleased above it, and correct the links at the end of the file. Then look in the other documents for what they say about versions.
4. Run [every check](../../AGENTS.md#commands), and commit. Add each other document that you corrected in step 3 to the first command:

   ```powershell
   git add pyproject.toml uv.lock CHANGELOG.md
   git commit -m "chore(release): <VERSION>"
   ```

5. Read every changed file since the last tag once more for private values, and see who the author of each commit is:

   ```powershell
   git diff --stat v<LAST VERSION>..HEAD
   git log --format="%h %an <%ae> %s" v<LAST VERSION>..HEAD
   ```

   **Check:** no address, path, name or picture that belongs to a person, and no author with a private e-mail address.
6. **Stop:** what follows is public, and stays in clones when it is taken back. The owner says yes to the push of the branch, the merge, the tag and the release. Push the branch first, and wait for its CI:

   ```powershell
   git push -u origin release/<VERSION>
   gh run list --branch release/<VERSION>
   ```

   When it is green, merge:

   ```powershell
   git switch main
   git merge --ff-only release/<VERSION>
   git push origin main
   gh run list --branch main --limit 4
   ```

   **Check:** both CI and CodeQL are `completed` and `success` for the new commit on `main`. Repeat the last command until they are.
7. Write the notes in a file outside the repository, `<NOTES>`, from the changelog, and read them for private values. Then set the tag and make the release:

   ```powershell
   git tag -a v<VERSION> -m "inkboard <VERSION>"
   git push origin v<VERSION>
   gh release create v<VERSION> --repo xanthar/ReMarkable-InkBoard --title "inkboard <VERSION>" --notes-file <NOTES>
   ```

8. Delete the branch with `git branch -d release/<VERSION>` and `git push origin --delete release/<VERSION>`, and start `serve` again where inkboard is used.

### Verify

- `gh release list --repo xanthar/ReMarkable-InkBoard` shows the version as `Latest`.
- In a new clone, `git switch --detach v<VERSION>` and `uv sync --locked` succeed, and `uv run python -c "import inkboard; print(inkboard.__version__)"` prints the number.

### If it fails

| You see | Do this |
|---|---|
| `uv.lock` changes in more than one line | stop, and release the changed packages on their own first |
| CI is red on `main` after step 6 | set no tag. Correct it on a branch, and go on when `main` is green |
| anything else | the owner decides |

### The way back

Before the commit in step 4, first undo the changes with `git restore --staged --worktree pyproject.toml uv.lock CHANGELOG.md`, and each other document that you corrected. Until the merge in step 6, go back with `git switch main`, and delete the branch with `git branch -D release/<VERSION>`, and on GitHub too when it was pushed. After it, `main` is corrected with a new commit. After step 7, the version stays out: correct it in the next one, and mark the old one `[YANKED]` in the changelog when nobody should use it.
