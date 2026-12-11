# scene_composite — Compositing a character into a background illustration

Place a generated character cutout into a background illustration so the result
reads as one 3D scene: correct scale, correct front/back (occlusion) order,
and real physical contact. Built from a long failure session on 2026-12-10
(Museのお部屋 poses) where every one of these steps was skipped and the user
had to teach them one by one. Follow the steps in order; do not start from
pixel placement.

Environment: `~/workspace/custom-skills/scene-composite/.venv` (torch CPU +
transformers) for depth; system python3 (PIL/numpy/scipy) for cutout/composite.

## Step 0 — Read the scene before touching anything

- List the objects in the background and their structure （造形）: for each piece
  of furniture, note its faces, edges, legs, and which parts are in front of
  which. Patch/occlusion boundaries must follow the object's own edges and the
  depth discontinuities — never arbitrary rectangles over "an area".
- Generated illustrations have loose dimensions, but they are usually within
  common sense. Treat the furniture as sane and the character as the variable.

## Step 1 — Fix the scale from standard sizes (the anchor chain)

Never size the character by eyeballing, and never re-derive her size from each
piece of furniture in turn (that whipsaws: sofa says smaller, desk says bigger).

1. Start from an architectural standard in the scene: entrance door =
   200–240 cm; for an ordinary house use 220 cm.
2. Objects at the same depth as the door inherit its scale (in the room:
   shelf ≈ 210 cm, wardrobe ≈ 210 cm).
3. The character's height is a PREMISE, not a measurement: the anime Muse is
   an adult woman, 159 cm. Furniture is judged against her, not the reverse.
4. Carry the scale across depths with the depth map / floor line: the same
   159 cm is fewer pixels at the back wall, more in the foreground.
5. Cross-check with body-relative props: a notebook is ~25 cm, not torso-size.
   If a prop reads as large as her torso, she is too small, full stop.

## Step 2 — Place by body geometry, not by bounding box

Use her body's own dimensions (159 cm woman): sitting height ≈ 84 cm,
popliteal (floor-to-knee-back) ≈ 40 cm, seated total (crown to sole) ≈ 124 cm.

- Anchor seated poses by the HIP contact point, standing poses by the soles.
- Cushions sink: hips sit BELOW the cushion's top line (a few % of pose
  height), skirt/thighs overlap the cushion's front face. Placing her exactly
  on the top line is what makes her float; do not compensate with shadows.
- Feet must reach the floor line AT THAT DEPTH (floor rises in the image as
  it recedes). If feet dangle, she is too small — do not invent furniture
  features (e.g. calling a chair's stretcher bar a "footrest") to excuse it.
- A pose whose drawn proportions cannot satisfy both contacts (hip on seat,
  feet on floor) is the wrong pose: regenerate the pose (e.g. legs bent for a
  narrow sofa — a ~100 cm sofa cannot fit a straight adult body), do not
  shrink the person to fit the furniture.

## Step 3 — Occlusion from the depth map (scripts/composite_auto.py)

1. Generate the scene depth map once:
   `.venv/bin/python scripts/depth_gen.py BG OUT_PREFIX`
   (Depth Anything V2 Small; larger value = nearer.)
2. Composite with automatic foreground restoration:
   `.venv/bin/python scripts/composite_auto.py --bg BG --depth DEPTH.npy
    --sprite SPRITE.png --out OUT.jpg --cx X --hip-y Y --hip-frac F --height H`
   Background pixels inside her silhouette that are nearer than her ground-
   contact depth (+ margin 0.03) are pasted back over her — the desk's front
   leg in front of her shoes is decided by numbers, not by eye.
3. Depth discontinuities = object edges. If a hand patch is still needed,
   trace it along those edges and the object's drawn structure (Step 0).

Layering facts for seated-at-desk (learned the hard way):
- Desk front face and desk legs: IN FRONT of her legs/feet (feet tuck into
  the desk's knee space, behind its front plane).
- Chair legs are PER-LEG, not a blanket rule. For this chair/pose the user
  ruled (2026-12-10): her feet go BEHIND the chair's left front leg (the
  front corner post on the side she sits toward crosses in front of her
  shoe), while the far front leg stays behind her. Restoring the WRONG leg
  over her shoe was tried and rejected. Judge each leg against her feet
  individually, with the depth numbers and the leg's floor contact.
- If she sits forward on the seat (not using the backrest), her body must not
  cover the backrest — solve by position, justified as "not using the
  backrest".
- The drawn sofa's seat is HIGH (≈74 cm at the anchor scale): a premise-true
  159 cm sitter's feet dangle ~15 cm there, and scaling her up to reach the
  floor overflows the armrests. Flag it to the user; do not distort her.

## Step 4 — The full checklist gate (before showing the user)

Verify EVERY relation, not only the one just fixed. A fix that breaks a
previously confirmed relation is a failure (this happened repeatedly:
feet-tuck moved her and broke the backrest relation).

1. Scale: consistent with the anchor chain at her depth? Props sane vs her body?
2. Every contact: hips sunk into cushion / soles on the floor at that depth /
   body parts resting on surfaces actually touching them.
3. Every occlusion: for each object she overlaps, is the front/back order the
   physically right one (use the depth numbers)?
4. Cutout integrity: interior fully opaque (pale clothes must not go
   translucent), no white fringe — check on a solid magenta background too.
5. Viewer-eye pass: does she read as a person IN the room, not a sticker on it?

## Step 5 — Approval discipline

Show the composite to the user as a PROPOSAL. Never send sprite/placement
values into a Space build or call anything "final" before the user has seen
it and said OK. (On 2026-12-10 unapproved "final" values were sent to the
builder three times; the build had to be cancelled.)

## Sprite prep

`python3 scripts/cutout.py IN.webp OUT.png` — solid-interior cutout
(largest component, holes filled, interior forced opaque) + white-fringe
fade near dark hair. Source poses must be generated on a plain background
with NO ground shadow and NO white fluff shapes, or the cutout inherits them.

---

## 制作者

- 制作者：鮫歯画エミン
- GitHub：https://github.com/samehagaemin （Museのお部屋：https://github.com/samehagaemin/muse-room ）
- X：https://x.com/papavtu （@papavtu）
- YouTube：鮫歯画エミンの小さな海（https://www.youtube.com/@鮫歯画エミン）
