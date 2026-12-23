# mo-badawi.github.io

Root site for [Sarman](https://mo-badawi.github.io/sarman/) (repo: `sarman`).

- `index.html` sends visitors to `/sarman/`.
- `__/auth/` and `__/firebase/init.json`: Firebase's Google sign-in helper for the `sarman-app` project, served
  from this site so the sign-in runs on the app's own site. iPhone home-screen apps block the helper when it
  lives on another site. The files come from `https://sarman-app.firebaseapp.com/__/auth/`; `handler` and
  `iframe` are folders with `index.html` because GitHub Pages can't serve extensionless pages.
- `.nojekyll` makes GitHub Pages publish the `__` folder (Jekyll skips folders starting with `_`).
