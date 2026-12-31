# Links

My self-hosted alternative to Linktree: one page with my profiles, projects and live demos.

**Live:** https://links.krish.codes

## Features

- A card for each link, with an icon, title and short description
- One column on phones, two on larger screens
- Light and dark themes

## Run it locally

Needs [Node.js](https://nodejs.org) 18 or newer.

```sh
git clone https://github.com/Krish2005tech/Links.git
cd Links
npm install
npm run dev
```

`npm run build` creates a production build in `dist/`.

## Adding a link

Add an entry to the `links` array in `src/App.jsx`. Cards appear in the same order as the array.

```jsx
{
  id: 21,                      // any unused number
  icon: Globe,                 // a lucide-react icon, imported at the top of the file
  title: "My project",
  description: "One line about it",
  url: "https://example.com"
}
```

To use an image instead, put it in `public/assets/`, set `icon` to its path (such as `"/assets/logo.png"`) and add `iconType: "img"`. Use `iconType: "svg"` for a single-colour SVG that should match the theme.

To make the page your own, also change the name and introduction in `src/App.jsx` and the photo at `public/me.jpg`.

Built with React, Vite, Tailwind CSS and Lucide icons.
