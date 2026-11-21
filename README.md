# Introduction to Augmented Reality – Assignment 5

**Author:** Jinzhou Cheng (JHED: jcheng77)
**Course:** Introduction to Augmented Reality (EN.601.454 / EN.601.654), Johns Hopkins University, Fall 2026

This assignment models, shades, and animates a bipedal character in Blender (Q2), then controls its three actions with XR controller buttons in a Babylon.js AR scene (Q3).

## Repository structure

```
.
├── README.md
├── Q2/
│   ├── character.blend          # final Blender file (model + materials + shape keys + armature + 3 actions)
│   ├── Q2a/model.obj            # plain model
│   ├── Q2b/model_colored.obj    # colored model (+ model_colored.mtl)
│   ├── Q2c/model_faces.glb      # model with 2 facial actions (+ Q2c_surprise.mp4, Q2c_angry.mp4)
│   └── Q2d/model_final.glb      # rigged model with 3 actions (+ Q2d_walk.mp4)
└── Q3/
    ├── index.html               # Babylon.js WebXR AR scene
    ├── model.glb                # copy of Q2/Q2d/model_final.glb
    └── Q3_recording.mp4         # AR demo recorded on the headset
```

## Q2: Modeling assets in Blender (Blender 5.2 LTS)

| Part | Content |
|---|---|
| **Q2.a** | A bipedal character built from primitives (UV spheres, cylinders, cubes): body, head, arms, legs, shoes, eyes with pupils, eyebrows, and mouth. |
| **Q2.b** | Materials: `Skin`, `EyeWhite`, `Black` (pupils and brows), `Mouth`, and `Shoes`. |
| **Q2.c** | Shape keys on the joined `Character` mesh: `Basis`, `Surprise` (mouth opens into an O, brows rise, eyes widen), and `Angry` (brows slant down, eyes squint, mouth frowns). Each expression has its own action, stored as an NLA track. |
| **Q2.d** | Armature `Rig` with bones `root`, `hips`, `spine`, `head`, `upperarm.L/R`, `thigh.L/R`, `shin.L/R`, and `foot.L/R`, plus `IK_foot.L/R` control bones. An **IK constraint** on each shin (chain length 2) bends the knee automatically. The `Walk` action is a 48-frame stride cycle repeated twice. Each foot stays planted during stance and lifts during swing, the hips bob, the arms swing opposite to the legs, and the root carries the character forward. |

The final model has **3 actions**: `Surprise`, `Angry`, and `Walk`. In `character.blend`, each action is an NLA track: `Walk` on the rig (plays by default), and `Surprise` / `Angry` on the shape keys (muted; unmute or solo one in the NLA editor to preview it). The GLB files were exported with *Animation mode: NLA Tracks*, so each track becomes a separate glTF animation. IK is baked into bone keyframes on export.

## Q3: AR scene in Babylon.js

`Q3/index.html` loads `model.glb`, places the character on the floor 1.5 m in front of the user (facing them), and starts an `immersive-ar` WebXR session.

| Controller input | Action |
|---|---|
| **A** (right) / **X** (left) | Surprise |
| **B** (right) / **Y** (left) | Angry |
| **Trigger** (either hand) | Walk |
| **Grip** (either hand) | Stop and return to the rest pose |

On a desktop browser (for testing), use the keys **1 / 2 / 3** to play the actions, **Space** for the next action, and **0** to stop.

### How to run
WebXR needs the page to be served over HTTP(S); opening the file directly with `file://` won't load the GLB.

```bash
cd Q3
npx http-server          # or: python -m http.server 8080
```

- **Desktop test:** open the printed `http://localhost:...` URL.
- **Meta Quest (AR):** serve the folder over **HTTPS** (for example GitHub Pages, or `npx http-server -S` with a certificate). Open the page in the Quest Browser and tap the AR goggles button.
