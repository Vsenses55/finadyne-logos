# Finadyne logo animation

A code-based logo animation, built with AI: inline SVG and JavaScript (GSAP), with no video files.

- `index.html` is the whole thing: it plays once on load, centred on `#fbf7ef`.
- Click the logo or the **Replay** button to play it again.
- Add `#short` to the address for the short cut (about 2.8 s instead of 4.6 s), e.g. `…/finadyne-logo/#short`. Reload the page after changing it.
- People with "reduce motion" turned on see the finished logo without the animation.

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
