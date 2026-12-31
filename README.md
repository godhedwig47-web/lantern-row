# Lantern Row

An original online card and board game for 2, 3, 4 or 6 players. Play a card, light its space, and be first to line up rows of five.

Open a table, send friends the link or the six-letter code, and play. Nobody needs an account. Games are saved, so players can take turns hours apart.

## How it is put together

- `index.html` is the whole game: rules, art, computer player and online play. There is no build step.
- Online tables are stored in a free Supabase project. The key in `index.html` is Supabase's publishable key, which is meant to be public. It can only call the `lr_` functions, and those need a table's code.
- Everyone at a table is trusted: the page shows you only your own cards, but a technical player could look up the others.
- Voice chat runs directly between players' browsers (WebRTC) when it can. A public STUN server from Google or Cloudflare helps browsers find each other. If a network blocks that, speech goes through Supabase Realtime instead, on a random channel name given only to seated players. Sound is never stored. People in a call can technically see each other's IP address.
- Tables nobody has touched for 60 days are deleted.

## Hosting

Any static host works. On GitHub: Settings, Pages, Deploy from a branch, `main`, `/ (root)`.

If Supabase pauses the project after a quiet week, open the Supabase dashboard and press Resume project.
