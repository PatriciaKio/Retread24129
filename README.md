# ReTread 24 - Healthy Habits demo (web version)

A 2-minute, browser-based version of the Healthy Habits training demo from **ReTread 24**, an educational virtual reality game set in a fictional tyre-recycling facility. It is an academic project by P. Kio at the University of Florida.

**Play it:** https://patriciakio.github.io/Retread24129/

Two workers do the same 8 jobs side by side. Sam works the healthy way, and Alex works the unhealthy way. Their health meters (lungs, hearing, back, heat stress, injury risk, skin and asthma) fill up on the scoreboard as the shift goes on.

| Step | Topic |
|---|---|
| 1 | Suit up (PPE) |
| 2 | Receiving: moving tyres (manual handling) |
| 3 | Sorting: respecting the robot cell |
| 4 | Shredding: dust and the exhaust hood |
| 5 | Shredding: noise above 85 dBA |
| 6 | Clearing a jam (lockout/tagout) |
| 7 | Mixing the isocyanate (MDI) binder |
| 8 | Curing: heat stress (WBGT) |

## How to use it
- **Computer, tablet or phone:** open the link and press **Start**. Drag to look around, and scroll or pinch to zoom. Use **Step** to jump between steps and the view buttons (**Overview**, **Board**, **Sam**, **Alex**) to move the camera.
- **Meta Quest:** open the link in the Quest browser and press **Enter VR**. You stand at the start pedestal; pull the trigger to start or restart the demo.

## About the code
- Everything is in one file, `index.html`.
- It uses [three.js](https://threejs.org) (MIT licence), loaded from the jsDelivr CDN, and WebXR for VR.
- There is no build step and no data collection.

The meters are illustrative and simplified. This demo is not occupational-safety guidance.

More about ReTread 24: https://patriciakio.github.io/ReTread-24/
