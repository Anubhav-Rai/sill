**Full Screen remembered between sessions (2026-12-03, branch `remember-full-screen` from main at 16a7d44; issue #416).**

What: Full Screen lasted one session, so the bar came back at every connection. Now the device remembers it:
hiding the controls from Settings › Full Screen sets `Sill.fullScreenRemembered` on this device, and bringing
them back by hand (the swipe in, a shake, VoiceOver, the pointer at the edge) clears it. The next session
hides the controls once, as soon as a hide may start (`FullScreenPolicy.hideAllowed`: a picture has come, the
window covers the screen, nothing open, no tour, pairing, link line or Mac cover).

Rules (FullScreenPolicy, pure, in Tests/checks/full-screen): `remembered(_:afterHide:byPerson:)`: only the
person's own hide or show moves it; the controls coming back by themselves (`mustShow`) and the harness leave
it. `restores(remembered:done:_:)`: once a session (`fullScreenRestored`), so after the controls come back, by
hand or by themselves, they stay for the rest of it.

Glue (StreamScreen): `hideChrome` and `showChrome` take `person`; a restored hide is not the person's (no
`noteAction`). The hint shows the first few times as for any hide.

Decision: remembering the last state, not a separate "Start in Full Screen" switch (the issue offered either):
no new row in Settings, and the way out is the one the person already used.

Verified: `Tests/checks/full-screen/run.sh` (the new cases) and `mutants.py` (78 of 78, M1 to M6 new); the iOS
app builds for the simulator (`xcodebuild … -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO`).
Untested for Noah: on a device, hide from Settings, disconnect, connect again: the controls go once the picture comes.
