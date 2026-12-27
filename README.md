# Someday · Daisy — Two Knocks

An interactive 3D scene by Shalala Studio. A girl sits under a blanket fort while a man floats across a lattice of memories. Tap either character to send two pulses along the golden thread. Watch the other character light up as they arrive.

## Open the scene

1. Open [world2.html](world2.html) on GitHub and choose **Download raw file**.
2. Open the downloaded file in a browser with WebGL 2 enabled.
3. Tap the girl, then tap the man to send a reply.

The HTML includes Three.js, OrbitControls, the scene code and one embedded Daisy illustration. It runs offline without a build step or server. The scene is silent.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Send light | Click either character | Tap either character |
| Move the background | Scroll on either trackpad axis or use arrow keys | Swipe with one finger |
| Scroll horizontally with a mouse | Hold Shift and turn the wheel | Swipe left or right |
| Orbit the camera | Drag with the left mouse button | Enable **หมุนด้วยนิ้ว** and drag |
| Zoom | Ctrl + wheel | Pinch with two fingers |

**ส่งแสง 2 ครั้ง** repeats the last signal. **Parallax** toggles automatic camera movement. **มุมกลับ** shows the reverse view. **มุมเริ่มต้น** resets the camera, scrolling and touch mode.

## วิธีเล่น

แตะเด็กหญิงหรือผู้ชายเพื่อส่งแสงสองครั้งไปหาอีกฝ่าย ปัดขึ้น ลง ซ้าย ขวา หรือแนวทแยงเพื่อเลื่อนฉากหลังได้ต่อเนื่อง หากใช้เมาส์ให้กด Shift ค้างแล้วหมุนล้อเพื่อเลื่อนในแนวนอน บนจอสัมผัสให้กด **หมุนด้วยนิ้ว** เพื่อสลับระหว่างหมุนกล้องกับเลื่อนฉาก

## Inside world2.html

The readable scene module follows the bundled library and the embedded image. Search for these functions to explore the implementation.

- `scrollWorld` maps screen input onto the tilted lattice. `advance` smooths the movement and wraps a 3 × 3 grid of repeated sections around the central scene.
- `pick` raycasts against character meshes. `send` selects the direction and resets the pulse timer.
- `render` animates two lights along a curved thread and warms the receiving character. A reply to the girl also lights up the bed.

To host it, serve the file as static HTML. Rename it to `index.html` if the scene should open at the directory root. If you see a blank screen, check that WebGL 2 and hardware acceleration are enabled.

## Credits

Scene and artwork by Shalala Studio. The bundled [Three.js](https://threejs.org/) r170 and OrbitControls are distributed under the MIT license. Their license notice is included in the HTML. No separate reuse license is granted here for the artwork or scene.
