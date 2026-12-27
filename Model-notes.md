# Kost Bu Yayuk  ·  Malang

The building is a metric reconstruction of the supplied plan and phone video. Dimensions on the plan take priority over the drawing proportions. Verify on site before relying on clearances or quantities for construction.

## Mulai dari sini

- Buka **POV.html** untuk melihat sekeliling dari sepuluh posisi. Seret gambar, lalu pilih panah di ruangan atau tekan **Pilih lokasi**. Tombol penanda bisa menyembunyikan semua panah. Gunakan roda tetikus atau dua jari untuk memperbesar.
- Buka **Lihat.html** untuk memilih kamar dari denah. Empat kamar memiliki tombol **Lihat 360°**. Penempatan perabot di balik pintu tertutup adalah perkiraan.
- Untuk bergerak bebas di Blender, pilih tab **Jalan**. Arahkan kursor ke tampilan rumah, tekan **F3**, ketik **Walk Navigation**, lalu tekan **Enter**. Gerakkan tetikus untuk melihat sekeliling. Gunakan **W A S D** untuk berjalan dan **E Q** untuk naik atau turun. Klik kiri untuk menetapkan posisi atau tekan **Esc** untuk kembali.
- Buka **Tur.mp4** untuk menonton rute selama 58 detik. Penanda oranye di denah menunjukkan letak dan arah kamera.

## Quick preview

Open POV.html locally in a browser and drag to look around. The arrows, map and location list switch between ten fixed viewpoints, including A, C, 1 and 10. The gallery includes other rooms. Arrow keys turn the view. Page Up and Page Down step through viewpoints. Home resets the heading. Use the pins button to hide navigation arrows.

Open Lihat.html locally to select any of the 18 rooms on the plan. This viewer reads the PNGs in the Renders folder. Denah.png shows both floors and the building exterior. Keep the folder structure intact if you move the gallery.

## Open the model

Open Kost-Yayuk-Detail.blend in Blender 5.3. Allow the saved interface to load to see the workspace tabs. The file contains no startup scripts and needs no plug-ins. Blender's solid viewport is intended for navigation. The PNGs in Renders show the lighting, tile joints, grain and fabrics rendered with Cycles.

| Workspace | Scene | How to use it |
|---|---|---|
| Jalan | 03   Rumah lengkap | Free view inside the front hall. Hover over the model, press F3, search for Walk Navigation, then press Enter. Move the mouse to look. W, A, S and D move. E goes up and Q goes down. Left click to finish or Esc to return. |
| Tur | 04   Tur | Click the timeline Play triangle. The 58-second tour has 13 camera shots and plays at 24 fps. Drag the playhead to inspect a frame. |
| Kamar | 05   Kamar | Click along the timeline or enter a frame from the table below to jump between rooms. Each camera holds for 40 frames. |
| Denah 1 | 01   Denah lantai 1 | Ground floor with the street at the bottom. A–F in front and 1–6 at the back. The extra Kamar next to E has no label in the source. |
| Denah 2 | 02   Denah lantai 2 | Upper floor above the rear block. The back row reads 12, 10, 8 from left to right. |

If the tabs are missing, select the corresponding scene in the top right. Use View → Cameras → Active Camera in the 3D viewport for the plans or the tour. Numpad 0 toggles camera view. Use a free perspective view in Jalan to walk. Avoid walking while looking through a camera because this can change its position. If the frame fills too much of the screen, use the scroll wheel to zoom out.

The route uses separate camera moves joined by cuts. It does not try to recover the person’s speed from the time-lapse. All 1,392 camera positions were checked against the model geometry, with extra checks below the eye and along the view direction. The checks do not certify real-world walking clearance. Manual walk mode permits moving through walls and closed doors. Use the Kamar tab to look inside without moving any doors.

## Bedroom index

| Room | First frame | Room | First frame | Room | First frame |
|---|---:|---|---:|---|---:|
| A | 1 | 1 | 241 | 7 | 481 |
| B | 41 | 2 | 281 | 8 | 521 |
| C | 81 | 3 | 321 | 9 | 561 |
| D | 121 | 4 | 361 | 10 | 601 |
| E | 161 | 5 | 401 | 11 | 641 |
| F | 201 | 6 | 441 | 12 | 681 |

## Tour index

| Shot | Frames | Start |
|---|---:|---:|
| 01 · Teras | 1–96 | 0 s |
| 02 · Rumah depan | 97–240 | 4 s |
| 03 · Jam dan kisi | 241–312 | 10 s |
| 04 · KM depan | 313–384 | 13 s |
| 05 · Selasar | 385–480 | 16 s |
| 06 · Jemuran | 481–600 | 20 s |
| 07 · Rumah belakang | 601–720 | 25 s |
| 08 · Cuci | 721–816 | 30 s |
| 09 · Tangga utama | 817–912 | 34 s |
| 10 · Lantai dua | 913–1080 | 38 s |
| 11 · Kamar C | 1081–1176 | 45 s |
| 12 · Meja belajar | 1177–1272 | 49 s |
| 13 · Kamar A | 1273–1392 | 53 s |

## Model organization

- One Blender unit equals one metre. +Y points from the street to the rear block. Compass orientation is unknown.
- The house, tour and room views share the actual architecture. The two plan scenes show the same lower walls and furnishings with a cut height of 1.06 m, plus diagram labels and opening arcs. Door leaves in the house pivot at the hinge on local Z.
- Expand each Lantai collection in the Outliner. Atap holds roof geometry. Lampu dan plafon holds lights and ceilings. Perabot perkiraan contains the bedroom furniture, organized by room. The window treatments and high-mounted items are in the upper wall collections.
- Select an object and see its Custom Properties for evidence and basis. Object-register.md lists the mesh, curve and light classifications. The word measured is reserved for the few locally fitted features. Estimated covers visible details and plan-based geometry. Guessed covers unobserved features.
- KM means bathroom, cuci means wash area, tangga means stairs, jemuran means drying area and garasi means garage.

## Panorama cameras

The collection **08   Panorama 360** in scene 03 contains the ten equirectangular cameras. For another panorama, make one the active camera in scene 03, set the resolution to 3328 × 1664 at 100%, choose Cycles, and set Color Management exposure from its custom property. The saved initial viewing angle is clockwise from local +Y. A negative pitch points down. These are chosen eye positions in the reconstruction. They are separate from the twenty video matches.

## Geometry and scale

| Reference | Dimension used in Blender | Basis |
|---|---|---|
| A | 4.00 × 3.50 m | Plan label |
| B and F | 2.00 × 3.00 m, rotated to match the drawing | Plan labels |
| C and E | 3.00 × 3.00 m | Plan labels |
| D | 3.50 × 3.00 m | Plan label |
| 1 | 1.80 × 3.00 m | Plan label |
| 2–12 | 3.00 × 3.00 m | Plan labels |
| Main wall thickness | 0.12 m | Assumed. Room labels are interpreted as clear internal spans. |
| Rear hall | 1.80 m clear on both levels | Local camera fit upstairs suggests roughly 1.79 m. The diagram scales to about 1.30 m here. |
| Main front hall | 2.56 m between the D and C wall faces | Layout constrained by room sizes. Local video estimate about 2.7 m. |
| Rear floor to floor | 3.48 m | Estimated from hall and ceiling heights plus 0.16 m for the slab |
| Model extent | 11.66 × 25.79 m | Outer wall to outer wall and front paving edge to rear wall, excluding eaves and presentation ground. Includes the forecourt. |
| Rear upper block | 11.66 × 8.28 m | Excludes drying balcony and roof overhang |

The 18 labeled rooms were checked between plaster faces using horizontal rays through the saved wall meshes. Applied trim, skirting and furniture are excluded. The geometry matches the nominal labels to within 1 mm. That tolerance applies only to the digital model. No tape or laser measurements are available for the actual building.

The original drawing uses roughly 42 pixels per metre in the repeated 3 m rooms. At that scale its outline is about 11.0 × 23.5 m. A is drawn about 3 m deep despite its 3.5 m label. The model gives the printed room sizes priority, adds wall thickness, widens the rear corridor according to the footage, and allows for the recessed porch. The difference between the two outlines illustrates the uncertainty in the overall dimensions. There is no reliable statistical error bound on the property size.

## How the footage was used

The 360 × 640 source was decoded into all 1,167 frames at its native rate of 28 frames per second. The full sequence was reviewed in contact sheets with enlarged inspections of informative frames. Native frame numbers below start at 1. Fast turns, compression and occlusions limit identification.

| Native frames | Observed detail used |
|---|---|
| 8–58 | Gate, interlocking pavers, clay hip roof, stepped porch capitals, mint trim, chairs, motorcycles and diamond vent |
| 129–205 | Dark panels, slatted windows, clock, small notices, storage, footwear, towel stand and wash supplies |
| 255 | Green glazed tiles, raised floor by the toilet, tiled water reservoir, dipper and wall tap |
| 289–333 | Helmet table, hanging rain gear, patterned iron grille, curtain and laundry |
| 462–524 | Utility stair, overlapping canopy, ladder, bucket group, raised landing and folded gate |
| 579–621 | Stickers, cream doors, tinted sidelights and shared bathroom finishes |
| 713–809 | Wall-mounted electronics, cable coil, tiled counter, stainless sink, dishes, pails and decorative tile strip |
| 843–884 | Dark stair tile, skirting, handrail, diagonal treads and slim opening |
| 989–1167 | Skylight, racks, basin stack, switch plates, bathroom door and ribbed tub with hose |

The panorama images are rendered entirely from the model. A separate 6 fps sequence was used to fit 20 registered cameras. Cam_video_005, for instance, is sample 5 in that sequence at about 0.67 s. Only the numbered Cam_video cameras use that numbering. The original plan, phone footage and the comparison sheet with video stills are kept outside version control. Differences in handheld tilt, relative depths, colour and exposure remain.

Four independent camera fits used 20 views. The camera poses were then aligned to the plan, with adjustments in the front hall to account for the room layout. Pixel errors below describe the local landmark fits before alignment. They do not measure the final mesh or the real building. The solution does not provide a continuous camera path.

| Zone | Sample frames | Scale assumptions and evidence | Median local miss |
|---|---|---|---|
| Facade | 1, 3, 5, 6, 7 | Approx. 2.40 m garage door, porch post, wall recess and hip roof | 0.7 px |
| Front hall | 22, 24, 26, 27, 29 | Approx. 3 m spacing of room doors and 2.15 m door head, F wall corner, clock, louvers | 1.2 px |
| Wash counter | 151, 152, 153, 155, 157 | Approx. 0.50 m vent width, two tile rows around 0.50 m, typical 0.87 m counter | 0.5 px |
| Upper hall | 225, 226, 233, 236, 239 | Approx. 3 m door spacing and 2.08 m bathroom doorway, adjacent sidelights and ceiling opening | 1.0 px |

Conditional solver estimates include a porch post height of 2.66 ± 0.05 m above its local base, a front hall corner height of 3.18 ± 0.02 m, a counter height of 0.86 ± 0.02 m and a skylight edge height of 3.25 ± 0.05 m. These are internal standard errors with the assumed local scale. They exclude systematic error from the reference sizes, weak depth, camera changes and alignment. The roof peak is particularly uncertain. The diagram and video cannot establish the exact plot boundaries.

## Interpretation and remaining uncertainty

- The camera never enters a bedroom. The plan lists the bed, mattress, pillow, wardrobe, mirror, desk and hangers. The specific layout, light fixtures, curtains, books, bedding, rugs and personal items are proposals. Room A has a double bed based on the two-person allowance. Room 1 uses a narrower wardrobe. The unnumbered room remains unfurnished.
- The seven bathrooms include private ones for A and D. The private fixtures and finishes are interpretations. The openings and door swings follow the plan where possible. There are no verified dimensions for door jambs, thresholds or windows.
- The main stair has an estimated 19 rises and three tapered treads. Riser count, steel stair slope, headroom and connection to the drying balcony should be checked on site.
- The rear roof, outer elevations, unseen windows, front-to-rear junctions and canopy supports are approximate. The still renders are art-directed daylight views. People and neighbouring buildings are omitted. Papers, tags, vehicle plates and printed marks are generic.
- Tur.mp4 is a silent navigation preview at 1920 × 1080 and 24 fps. It uses solid viewport shading and an animated floor marker. The stills and spherical views use Cycles. The full viewport tour was checked for frame-to-frame changes. Adjacent Cycles frames were sampled. The full 58 seconds have not been path-traced.
