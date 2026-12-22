# Nathan SkyGen Hub

A responsive, dark purple community portal for Nathan SkyGen, Minecraft Bedrock Edition. Built with plain HTML, CSS and JavaScript so it works on GitHub Pages without any install or build process.

## Publish to GitHub Pages

1. Create a new **public** repository named `nathan-skygen-hub` in your GitHub account.
2. Upload the extracted `index.html`, `README.md`, and optional `.nojekyll` to the repository root. Commit the files to `main`.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, and save.
6. GitHub will show the actual published URL in Pages after deployment. If your username is `nyvex-developer`, the expected URL is `https://nyvex-developer.github.io/nathan-skygen-hub/`, subject to the account and repository name matching.

## Configure the portal

Edit the `CONFIG` object at the beginning of the JavaScript in `index.html`.

| Field | What to enter |
|---|---|
| serverAddress, serverPort | Real Bedrock address and port, if applicable |
| discordInvite | Public Discord invite URL |
| staffApplicationUrl | Existing public staff application URL |
| statusEndpoint | HTTPS JSON endpoint returning `{online: boolean, players: {online: number, max: number}}` |
| leaderboardEndpoint | HTTPS JSON endpoint returning an array of players with `name`, `money`, `blocks`, `kills`, `playtime` (hours) |
| suggestionEndpoint, reportEndpoint | HTTPS API accepting POST JSON with the matching form fields |
| updates | Array of objects with version, date, title, body |

The portal ships without fabricated server data. The Wiki has general SkyGen guidance, not confirmed Nathan SkyGen mechanics. Suggestions and votes are stored only in the visitor's browser until a shared service is implemented. Reports can be downloaded as text drafts. Staff tools are locked until secure authentication and a server-side backend are implemented.

Do not put Discord webhook URLs, passwords, access tokens, or API keys in this public repository. For Discord submissions use a backend with server-side secrets, spam prevention, verification, rate limiting, and CORS restricted to the actual GitHub Pages domain. A real staff panel must enforce permissions on that backend; hiding a section or requiring a password in JavaScript is not secure.

## Local testing

Open index.html in a browser, or serve the root using `python -m http.server 8000` and visit `http://localhost:8000`. No dependencies are required.
