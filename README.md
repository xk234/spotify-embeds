# n3xn Music Player

A personal music library/player built around Spotify embeds. Deployed as a static site at https://spotify-embeds.pages.dev.

## Add music

Edit `playlist.json` and add an item to `items`:

```json
{
  "id": "unique-id",
  "title": "Album or playlist title",
  "artist": "Artist",
  "type": "album",
  "uri": "spotify:album:SPOTIFY_ID",
  "url": "https://open.spotify.com/embed/album/SPOTIFY_ID",
  "description": "Optional description",
  "emoji": "♫"
}
```

Supported embed types in the library: `album`, `track`, `playlist`, `episode`, and `show`. The player reads the manifest at runtime, so adding entries does not require editing the player UI.

## Playback controls

Spotify's embed itself is the playback surface and always retains its built-in controls. The custom previous/next buttons navigate the local library.

Spotify's official iFrame API documents programmatic playback controls for podcast episodes. This player only enables its custom play/pause button for `episode` entries; albums, tracks, playlists, and shows keep Spotify's own built-in playback controls rather than pretending undocumented methods are supported. Spotify may change availability or behavior.

## Frame-access diagnostics and Dexx

The diagnostics panel attempts to read the embed iframe's document and reports whether same-origin DOM access is available. A cross-origin access exception is expected on an ordinary deployment. When the site is opened through a proxy that genuinely rewrites the embedded origin into the same origin, the check may succeed.

A readable iframe document does not by itself grant access to Spotify's internal playback state or authorize arbitrary control. The official Embed API remains the supported control channel for podcast episodes. The app also detects the public n3xn Dexx bridge when one is exposed in the current window or its parent.

No second service worker is registered. The n3xn VFS root service worker remains the only worker owner when integrated into the VFS environment.

## Static hosting

No build step or dependencies are required. Publish the repository root on Cloudflare Pages. Keep `playlist.json` beside `index.html`.

## Reference

- [Spotify iFrame API guide](https://developer.spotify.com/business/documentation/embeds/tutorials/using-the-iframe-api)
- [Spotify iFrame API reference](https://developer.spotify.com/personal/documentation/embeds/references/iframe-api)
