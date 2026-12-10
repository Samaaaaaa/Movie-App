# Movie App

A movie browser built on The Movie Database (TMDB) API. It loads trending titles and lets you search by name, showing results as poster cards.

Live: https://samaaaaaa.github.io/Movie-App/

## Stack

- HTML5, CSS3 and Bootstrap 5
- Vanilla JavaScript in `js/main.js`
- TMDB API v3 for the movie data

## What works

- Trending, now playing, popular and top rated rows
- Search: type in the search box and press Enter
- A contact form section with live field validation

## Run it locally

Open `index.html`, or serve the folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Status

The API key is a single constant at the top of `js/main.js`:

```js
const TMDB_API_KEY = "...";
```

The key in the repo is her own TMDB key, restricted to the `samaaaaaaa.github.io` host. If the key is revoked or the restriction is changed, the page loads but every movie row stays empty and the console shows 401 responses from `api.themoviedb.org`. Replace the constant with a new key from https://www.themoviedb.org/settings/api to bring it back.

Nothing else is missing: there is no backend, and the contact form is validation only, it does not send anywhere.
