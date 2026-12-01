# Dance Team Battle: photo gallery

This folder contains the third Dance Team Battle page. It is a standalone page, not a collection of routed subpages.

## Files

- `index.html` contains the photo gallery, team matchup cards, responsive styles, and Alpine.js bindings.
- `index.js` defines the `danceBattle` component, loads the page data, selects gallery slides, animates subscriptions, and manages image loading.
- `dummy.json` supplies three teams and four gallery slides, including Unsplash photo URLs and alternative text.
- `assets/` contains the decorative grayscale background artwork and the subscription icon. Team covers, portraits, gallery photos, and thumbnails use the Unsplash URLs in the JSON.

## Gallery

The featured photo appears beside a thumbnail strip. Select a thumbnail or use the Previous and Next buttons to change the featured image. Left and right arrow keys work while the gallery is focused. Slide selection wraps around at either end, and the thumbnail strip scrolls to keep the selected slide visible.

The image frames show a skeleton while a photo is loading. The `x-image` directive preloads and decodes each URL before revealing it, ignores older loads after a rapid slide change, and leaves failed images blank.

## Team cards and subscriptions

Each card shows the team photo, creative index, creator portrait, title, description, subscriber count, and member count. The Subscribe button toggles that team's local state and plays a short bounce and gold pulse. A checkmark indicates the subscribed state. The animation respects reduced-motion preferences. The state resets on page reload and is not saved to a service.

## Data and preview

On startup, `index.js` fetches `dummy.json` and fills the `teams` and `slides` arrays. Keep each slide's `id`, `image`, `thumbnail`, and `alt` fields when editing the gallery data. Keep team fields such as `image`, `avatar`, `creator`, and `memberCount` aligned with the bindings in `index.html`. A failed JSON request displays an error and a retry button.

Serve this folder over HTTP so the JSON request works. Tailwind CSS and Alpine.js are loaded from jsDelivr; Manrope is loaded from Google Fonts. Page data and subscription state are local demo state and are not persisted to a backend.

## API integration points

No API routes are defined yet. These are the current hooks for connecting live data and actions:

| Feature | Current location | Integration point |
| --- | --- | --- |
| Load teams and gallery | `index.js` → `loadBattle()` (`fetch("dummy.json")`) | Replace the local fetch with the battle endpoint. Keep its response compatible with `teams` and `slides`. |
| Save gallery selection | `index.js` → `selectSlide(index)` | If slide selection should persist or be tracked, send the active slide ID here. Selection is currently local presentation state. |
| Subscribe | `index.js` → `toggleSubscription(team, button)` | Send the team ID and desired subscription state, then apply the confirmed response. Current state resets on reload. |
| Load photos | `dummy.json` → team `image` / `avatar` and slide `image` / `thumbnail` URLs | Return authorized image URLs in the API response. The existing `x-image` directive preloads and decodes them. |

Add request loading and error states to API-backed actions while preserving the current image-loading skeletons.
