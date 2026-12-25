# Parcel Shift — Roblox Studio playtest checklist

Run each scenario with a local server and at least two clients.

- [ ] A player cannot pick up a second parcel while already carrying one.
- [ ] A player cannot pick up a parcel outside the kiosk prompt distance.
- [ ] A player cannot deliver without owning an active parcel.
- [ ] A player cannot deliver from outside the depot prompt distance.
- [ ] Touching the same gate multiple times increments the gate count only once.
- [ ] A player cannot mutate another player's parcel by touching their character.
- [ ] A helper cannot assist themselves or assist while carrying their own parcel.
- [ ] Assist cooldown is applied per helper and cannot grant more than the capped assist bonus.
- [ ] Leaving or respawning while carrying a parcel clears the job and restores movement properties.
- [ ] Shift end clears all jobs and prevents delivery during break.
- [ ] Client remotes cannot modify score, cooldown, parcel ownership or leaderstats.
- [ ] Verify latency, mobile touch, keyboard and gamepad behaviour.

Current stats are session-only; persistence and multi-server tests are out of scope until DataStore support is implemented.
