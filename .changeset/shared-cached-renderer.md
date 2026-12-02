---
livekit_client: patch
---

A `cachedRenderer` shared by two `VideoTrackRenderer`s keeps its stream until the last of them unmounts. Before, the first one to unmount detached it, so a view handing over to another (a mini-player replaced by a full-screen view) left the remaining view without video
