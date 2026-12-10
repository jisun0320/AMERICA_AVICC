# AEIVCC — America–Europe International Violin Concerto Competition

Official website of the America–Europe International Violin Concerto Competition.

## Files

```
index.html          The whole site (all pages, styles and scripts)
img/                Photos and logos
```

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `aeivcc`).
2. Upload every file in this folder, keeping the `img` folder as it is.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute the site is live at `https://<your-account>.github.io/<repository>/`.

To use your own domain (for example `www.aeivcc.com`), enter it under **Settings → Pages → Custom domain** and add the DNS records GitHub shows.

## Links to fill in

Open `index.html`, search for `const LINKS` and add the addresses between the quotes:

```js
const LINKS={apply:"",email:"america.aeivcc@gmail.com",instagram:"",youtube:"",facebook:""};
```

- `apply` — the Jotform application form URL (all “Apply Online” buttons)
- `instagram`, `youtube`, `facebook` — the social media pages (Contact page icons)
