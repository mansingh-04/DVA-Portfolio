# GitHub-Style Portfolio (Static)

This folder is meant for **GitHub Pages** hosting.

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. In the repo: **Settings → Pages**
3. **Source**: `Deploy from a branch`
4. **Branch**: `main` (or `master`)
5. **Folder**: `/docs`

Your site will publish from `docs/index.html`.

## Customize

Open `docs/index.html` and edit the `CONFIG` object near the bottom:

- Profile details (name/handle/location/email)
- Links (GitHub/LinkedIn/Resume)
- Skills (chips)
- Pinned projects (repo + live links)

## Add your avatar

Put an image at `docs/assets/avatar.jpg` and set:

```js
avatarUrl: "assets/avatar.jpg"
```

