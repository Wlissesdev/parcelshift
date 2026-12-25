# Parcel Shift — security and integrity baseline

## Server-authoritative controls present
- The server creates and owns the shift/job records, pickup and delivery prompts, gates, score, combo, assist cooldowns and leaderstats.
- Pickup, assist and delivery validate the active shift, player state, character health, distance and whether the player already owns a parcel.
- Gate touches are mapped to a real Player character, require an active job and in-range server-observed position, and each gate can only mutate a job once.
- Delivery points are computed on the server. The client receives status via FireClient; the current server code does not accept client FireServer messages for score or reward updates.
- PlayerRemoving and CharacterRemoving clear jobs; shift end clears active jobs.

## Known limits
- Position and physics still depend on Roblox character replication/network ownership. These checks are not a complete anti-cheat system against teleport or movement exploits.
- Current leaderstats and mutation journal are session-only; no DataStore persistence is implemented in this code path.
- Before persistent progression or trading is added, validate all writes server-side, use DataStore UpdateAsync, add idempotency and rate limits, and test cross-server race conditions.
- Do not move score/reward calculation into LocalScripts or trust client-supplied distance, gate count, parcel owner or cooldown values.
- No purchases, Robux transactions, player-to-player transfers or real-money payments are implemented in the inspected server code.

## Release gate
- Test with one server and multiple real clients in Roblox Studio.
- Attempt duplicate pickup, out-of-range prompt activation, repeated gate touch, gate skipping, assist spam, own-parcel assist, delivery twice and disconnect during a job.
- Test mobile, keyboard, gamepad, high latency and respawn/shift-end transitions.
- Confirm the actual published place and scripts match this repository before describing the game as live.

This is a code-level baseline, not a penetration test or anti-cheat guarantee.
