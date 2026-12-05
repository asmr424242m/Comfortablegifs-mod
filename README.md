# ComfortableGifs

ComfortableGifs is a client-side Fabric mod for **Minecraft Java Edition 1.21.11 and 26.3**. It plays local GIFs on the in-game HUD, on loading screens, and in the title menu. The catalog and placement editor are available in English and Russian.

## Install

Use the JAR and Fabric API that match your game version. Put both in the instance's `mods` folder. Replace an older ComfortableGifs JAR when upgrading.

| Minecraft | Mod JAR | Fabric Loader | Fabric API |
| --- | --- | --- | --- |
| 1.21.11 | `comfortablegifs-fabric-1.21.11.jar` | 0.19.5+ | 0.141.6+ for 1.21.11 |
| 26.3 | `comfortablegifs-fabric-26.3.jar` | 0.20.1+ | 0.166.2+ for 26.3 |

In a world, press **F8**. From the pause or title menu, go to **Options → Controls → Key Binds** and click **GIFs**. The **ComfortableGifs** category lets you rebind the menu key and assign a key to toggle the HUD GIF.

## Add and place a GIF

1. Click **Open Folder** and copy a `.gif` file into `comfortablegifs/gifs/` in your Minecraft instance. The catalog refreshes while it is open. Use **Refresh** after replacing a GIF under the same name.
2. Select the GIF to preview it. Pick **HUD**, **Loading**, or **Title** in the **Screen** button, then click **Assign**. Each screen keeps its own selection. **Clear** removes the assignment for the selected screen.
3. Click **Size and Position…** for the selected screen. Drag the GIF to move it and pull any corner to resize it. Turn **Aspect** off to set width and height independently. Click **Done** to save or **Reset** to restore the starting layout. The HUD GIF follows the vanilla F1 visibility setting and has its own toggle.

GIFs play on a loop. File limits are 24 MiB, 2048 × 2048 pixels, and 600 frames. Larger animations within those limits may be downsampled during decoding to limit memory use. Settings are saved to `config/comfortablegifs/settings.properties`.

## Build

Run `gradlew.bat build` on Windows or `./gradlew build` on macOS or Linux to build both release JARs into `build/libs/`. Set JDK 25 for Gradle and install a JDK 21 toolchain for the 1.21.11 build. Run `:runClient` or `:mc26.3:runClient` with the Gradle wrapper to launch the respective test client.
