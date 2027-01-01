# Frame Builder 1.0

A browser-based Warframe mod inventory tracker.

## Deploy with GitHub Pages

1. Create a public GitHub repository named `frame-builder`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. GitHub will publish the site at `https://YOUR-USERNAME.github.io/frame-builder/`.

The app stores each user's inventory in that user's browser using local storage. It does not connect to a Warframe account.

## Data

The catalogue is loaded from the community-maintained WFCD `warframe-items` dataset at runtime. An internet connection is required to load it.
