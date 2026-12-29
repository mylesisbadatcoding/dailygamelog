# Removed UI (kept for reference)

## GAMES button (header) + drawer

Removed because every supported game is listed on the main page. The link directory data is in `CATCHALL/game-links.js` (`window.GAME_LINKS`).

Button markup:

```html
<button class="btn small gold" id="btn-games">GAMES</button>
```

Gold button style (still in `css/style.css` as `.btn.gold`):

```css
.btn.gold {
  background: var(--yellow);
  border-color: #f9dc72;
  box-shadow: 0 4px 0 #85763f, 0 4px 0 3px #f9dc72;
}
```

Use `.btn.small` (font-size .5rem, padding 7px 9px) for header buttons.

## CRT scanlines (button + overlay)

Removed. Overlay was a fixed `#scan` div with
`repeating-linear-gradient(0deg, rgba(0,0,0,.10) 0 1px, transparent 1px 3px)`.

## SHARED ONLINE pill

Removed. Sync is assumed. Failed writes still show a toast.
