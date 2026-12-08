# Pac-Man for Android

A Pac-Man game for Android, written in Java for a mobile development course in the second year of my computer science degree (IUT de Bordeaux).

| Main menu | In game | High scores |
|---|---|---|
| <img src="docs/main-menu.png" alt="Main menu" width="220"> | <img src="docs/in-game.png" alt="In game" width="220"> | <img src="docs/high-scores.png" alt="High scores" width="220"> |

**Blog article:** [An android app to play Pac-Man](https://spoogetti.github.io/spageti-hugo-blog/posts/2021/5-may/an-android-app-to-play-pac-man/): the context of the project and how it was built.

## Features

- Levels stored as text files and rendered in a GridView through a custom adapter
- Buffered turns: a direction pressed too early is applied as soon as the path is free
- Each ghost runs in its own thread (Handler and Runnable), with its own behavior:
  - blue: wanders randomly
  - yellow: goes straight and turns right at every wall
  - red: chases Pac-Man along the shortest path, computed with the A* algorithm
- Level selection, win and lose screens, high scores

## Run it

Open the project in Android Studio and run it on an emulator or an Android device.
