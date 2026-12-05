# Branch & Bound Lab

An interactive, single-page Branch-and-Bound solver for the extra-credit integer programming problem.

## Run locally
Open `index.html` in a web browser.

## Deploy with GitHub Pages
1. Create a new **public** GitHub repository (for example, `branch-and-bound-lab`).
2. Upload `index.html` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish. Your public URL will look like:
   `https://YOUR-USERNAME.github.io/branch-and-bound-lab/`

The solver implements its own branch-and-bound procedure. Each LP relaxation is solved by enumerating intersections of pairs of constraint boundaries in two dimensions. The search tree is created dynamically from the queue of subproblems.
