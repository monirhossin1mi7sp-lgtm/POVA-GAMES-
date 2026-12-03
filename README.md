n# POVA GAMES

A responsive website for publishing and playing original browser games created by POVA GAMES.

## Publish a game

1. Create a folder inside `games/`, for example `games/my-first-game/`.
2. Put your HTML5 game files in that folder. The entry file must be named `index.html`.
3. Edit `games.json` and add an item to the `games` array:

```json
{
  "games": [
    {
      "title": "My First Game",
      "description": "A short description of the game.",
      "icon": "🎮",
      "url": "./games/my-first-game/index.html"
    }
  ]
}
```

4. Commit the changes to the `main` branch. GitHub Actions will publish the website.

Only publish games you created or have permission to distribute. Do not upload private information or unsafe code.

## GitHub Pages setup

In the repository, open **Settings → Pages** and choose **GitHub Actions** under Build and deployment. The included workflow deploys the site whenever you push to `main`.

## Important

This is a static website. It does not currently have a private login, server-side game uploader, database, or owner-only admin dashboard. New games are published by adding their files to this GitHub repository.
