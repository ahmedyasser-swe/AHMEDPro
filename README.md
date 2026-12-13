# AHMEDPro

My personal portfolio, live at **https://ahmedprotofolio.vercel.app**.

One page, no framework and no build step: plain HTML, CSS and JavaScript in a single `index.html`. It reads my repositories from the GitHub API and shows each project's README on the page, in English and Arabic with a right-to-left layout, with a dark and a light theme.

![The portfolio page](screenshot.png)

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Editing the content

The `C` object near the top of the script in `index.html` holds the GitHub handle, the contact links, the repositories pinned first and each project's status. The `T` object below it holds the English and Arabic text.

---

Built by Ahmed Yasser.
