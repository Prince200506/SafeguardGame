# To Be the Best Guard

**▶ Showcase page: https://prince200506.github.io/SafeguardGame/**

> Branches: `main` holds this README and the course presentation; [`release`](https://github.com/Prince200506/SafeguardGame/tree/release) holds the playable Windows build ([download ZIP](https://github.com/Prince200506/SafeguardGame/archive/refs/heads/release.zip), then run `To Be The Best Guard.exe`); `gh-pages` holds the showcase page.

A first-person shooter built in Unity for **ECE3200 Video Game Design** at CUHK-Shenzhen (Dec 2024), made by Lin Shan and Zihan Wang.

A candidate is giving a campaign speech, and assassins are hiding in the crowd. You are the guard who has to get the speaker to the final stage alive.

- **World**: we built the town in Minecraft, exported it as meshes, and rebuilt it in Unity with mesh colliders.
- **Combat**: raycast shooting with weapon prefabs, bullet holes, and tracers.
- **Enemy AI**: enemies use Unity's AI navigation (baked NavMesh) and pick the guard or the speaker as their target by distance.
- **Replayability**: crowd outfits, spawn points, paths, and animations, plus enemy aim offsets, are all randomized each round.

**Controls:** `WASD` move · `Ctrl` sprint · `Space` jump · `1`/`0` equip or holster · left click to shoot · right click to aim

The course presentation is in `Show(ECE3200).pptx`.
