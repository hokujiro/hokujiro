## Pilar Orozco del Moral

**Mobile Engineer — Kotlin, Jetpack Compose, cross-platform.** Madrid, Spain.
I design, build and release my own apps. A few of them:

---

### Stackers — a focus app that holds you to the session

You dial a session, put the phone down, and a tower grows out of the time you did not touch
it. Leave early and it collapses into a grave on that month's field. Android will not let an
app lock the device, so the session is enforced by inference: a foreground service owns the
timer, elapsed time is recomputed from the wall clock so doze and process death cannot make it
drift, and leaving is *detected*, not prevented — turning the screen off explicitly does not
count. Offline-first on Room, synced to Supabase, and fully playable signed out.

`Kotlin` `Jetpack Compose` `Room` `Hilt` `Supabase` — **live on Google Play**, iOS in
development.

---

### Moku — four daily puzzles that measure how you think

Queens (logic), Tango (parity), Zip (planning) and Patches (semantic memory). Boards are
generated deterministically from the date, so everyone plays the same puzzle, and a training
mode replays the archive. Underneath, a session recorder logs the whole solve — placements,
pauses, corrections — and each game emits a stable vector of cognitive metrics; the app hands
it back as a four-axis strength radar and your rank against everyone who played that board.

`React Native` `Expo` `TypeScript` `Supabase` — **live on Google Play**, iOS in development.

---

### Gender bias in psychiatric diagnosis — an interactive data story

A scrollytelling visualisation of how psychiatric diagnosis differs systematically by sex,
built on the Global Burden of Disease Study 2021. Six chapters, from the diagnosis-versus-
prevalence gap by disorder to borderline personality disorder (75% women), under-diagnosed
ADHD by age group, thirty years of trends on a slider, and a scatter correlating each
country's Gender Inequality Index with its diagnostic gap. No framework — D3 charts wired to
ScrollMagic and GSAP by hand.

`D3.js v7` `ScrollMagic` `GSAP` `HTML/CSS` ·
[Repo](https://github.com/hokujiro/gender-bias-mental-health) ·
[Live](https://pilar-orozco.github.io/gender-bias-mental-health/)

---

I also do game jams whenever one comes up — 48 hours, a small team, and something playable by
Sunday night.
