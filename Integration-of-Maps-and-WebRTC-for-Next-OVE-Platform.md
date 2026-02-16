## 1. Native Maps Integration

- Currently, maps can be rendered via the Maps app, but:
  - There is no direct option in the project creation workflow to “add a map”.
- Future improvement:
  - Add a selectable “Map” option when creating or configuring a project.
  - Allow direct insertion of the Maps app into a project.
- Additional requirements:
  - Advanced configuration menu for:
    - Viewport positioning
    - Zoom levels
    - Map layer selection

## 2. WebRTC Integration Improvements

- Similar to Maps:
  - WebRTC should be selectable directly within project configuration.

## 3. Advanced Asset Configuration Menu

- Add a richer configuration interface for assets.
- Allow per-asset configuration such as:
  - Viewport settings (maps/images)
  - Zoom levels
  - Autoplay for videos
  - Loop settings
- Provide more granular control at project setup time.

## 4. Unified Video Controller

- Currently:
  - Individual video app supports play, pause, reset.
  - No autoplay.
  - Loop exists but does not autoplay.
- Future addition:
  - Unified video controller that:
    - Detects if videos exist in a project.
    - Appears as an additional sidebar option.
    - Controls all videos at once.
    - Supports:
      - Play
      - Pause
      - Reset
      - Loop
- Goal:
  - Avoid controlling videos individually.
  - Provide centralised video playback control.

## 5. Controller Template Enhancements

- Add automatic detection of videos in a project configuration.
- Conditionally display relevant control options (e.g., unified video controls).
- Improve overall UX for multi-asset management.