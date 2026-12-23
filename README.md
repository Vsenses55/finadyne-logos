# Finadyne logo animation

A code-based logo animation, built with AI: inline SVG and JavaScript (GSAP), with no video files.

- `index.html` is the whole thing: three logo options, each centred on `#fbf7ef`.
  - **Option 1 · Mark build:** a dot builds the mark, then the letters draw in.
  - **Option 2 · Write-on:** the mark and letters draw on as trim paths; each piece rises from below and falls into place.
  - **Option 3 · Drafting:** construction lines draft the mark, then its own guides draw the letters.
- Scroll, swipe or use the arrow keys to flip between the options (or click the dots on the right). Each option plays when it comes into view.
- Click the logo or the **Replay** button to play the current option again.
- Link straight to an option with `#option-1`, `#option-2` or `#option-3` at the end of the address.
- People with "reduce motion" turned on see the finished logos without the animation.

## Publish with GitHub Desktop + GitHub Pages

1. **Create the repository.** In GitHub Desktop, choose **File → New Repository…** Name it (for example `finadyne-logo`), pick a local folder and click **Create Repository**.
2. **Add the files.** Copy `index.html` and this `README.md` into that repository folder.
3. **Commit.** Back in GitHub Desktop, the two files appear under **Changes**. Write a summary (for example "Finadyne logo animation"), then click **Commit to main**.
4. **Publish.** Click **Publish repository**. Untick "Keep this code private" if you want a free public Pages site, then click **Publish Repository**.
5. **Turn on Pages.** Choose **Repository → View on GitHub**. On GitHub, open **Settings → Pages**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
6. **Open it.** After a minute or two the site is live at `https://<your-username>.github.io/finadyne-logo/`.

To update it later, replace `index.html` in the folder, commit in GitHub Desktop and click **Push origin**. Pages refreshes on its own.

## Changing the background
Edit `--bg: #fbf7ef;` near the top of `index.html`.
