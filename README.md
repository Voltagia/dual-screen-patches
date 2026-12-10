# Dual Screen Patches

A Morphe patch for YouTube on dual-screen handhelds such as the AYN Thor.

- The video plays full screen on the **bigger screen** (the top screen on the AYN Thor).
- The YouTube app stays on the **smaller screen**: player controls, description, comments
  and recommended videos.

### How to use these patches

Add this repo as a patch source in Morphe Manager, next to the Morphe patches,
then patch YouTube with both.

<a href="https://morphe.software/add-source?github=Voltagia/dual-screen-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

Or add this URL manually: https://github.com/Voltagia/dual-screen-patches

## How it works

- When YouTube opens on the bigger screen, it opens again on the smaller screen. Turn this off
  with the patch option **Open YouTube on the small screen**.
- When a video plays, the video part of the player moves to a full screen window on the other
  screen. A black area with the player controls stays in the app, so you can still pause and seek.
- The video moves back when you close the player, open picture-in-picture, leave the app,
  or turn off the other screen.

## Status

Experimental, not yet tested on a device. If something goes wrong, the logs use the tag `DualScreen`:

```
adb logcat -s DualScreen
```

## 🩹 Patches list

<!-- PATCHES_START -->

<!-- Do not modify this section by hand. The patch list is generated when release.yml creates a new release. -->

<!-- PATCHES_END -->

## 📜 Licence

These patches are licensed under the [GNU General Public License v3.0](LICENSE), with additional conditions
under GPLv3 Section 7 – see [NOTICE](NOTICE).

Built from the [Morphe patches template](https://github.com/MorpheApp/morphe-patches-template).
Not affiliated with the Morphe project.
