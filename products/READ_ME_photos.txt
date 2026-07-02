HOW TO ADD YOUR PRODUCT PHOTOS
==============================

Each product has its own folder here. Drop a photo named  main.jpg  into the
matching folder and it appears on the site automatically — no code changes
needed. Until then, a clean "PHOTO COMING SOON" placeholder shows in its place.

Folder  ->  Product
-------------------------------------------
7-pin-rack            ->  7-Pin Rack            (main.jpg)
wall-mount-cup-holder ->  Wall Mount Cup Holder (main.jpg)
e-breakaway-mount     ->  E-Breakaway Mount     (main.jpg)
battery-vent-cap      ->  Battery Vent Cap      (main.jpg)
fresh-water-cap       ->  Fresh Water Cap       (main.jpg)
bw-pin-rod            ->  B&W Pin Rod           (main.jpg)
screw-covers          ->  Screw Covers          (main.jpg)
corner-covers         ->  Corner Covers         (main.jpg)
jbl-charge-5-wall-mount -> JBL Charge 5 Wall Mount (main.jpg)

WANT MULTIPLE PHOTOS ON A PRODUCT PAGE?
- Add more files to the folder, e.g.  main.jpg, 2.jpg, 3.jpg
- Then open index.html, find that product in the PRODUCTS list near the bottom,
  and list every file in its "images" array, for example:
      images:["products/7-pin-rack/main.jpg","products/7-pin-rack/2.jpg"]
- The first image is the one shown in the catalog grid and card. Click it on the
  product page to open a full-screen viewer — use the arrows, the keyboard's
  left/right keys, or swipe (on phone) to scroll through every photo you listed.

HOW TO ADD A 3D MODEL (MakerWorld-style viewer)
- Each product folder also expects a file named  model.glb  (a 3D format that
  works directly in the browser — no plugin, no app). Drop it in and a "3D Model"
  tab appears on that product's page with a fully interactive viewer: drag to
  rotate, scroll to zoom, same as MakerWorld's model preview.
- Until you add the file, that tab shows a "3D MODEL COMING SOON" placeholder —
  the site never looks broken.
- Most slicers (PrusaSlicer, Bambu Studio, Cura) can export/convert an STL to
  GLB, or use a free converter like https://products.aspose.app/3d/conversion/stl-to-glb
  (upload your .stl, download the .glb, rename it to  model.glb, drop it in the
  matching folder below).
- Keep the file reasonably small (under ~10-15 MB) so it loads quickly on phones.

Folder  ->  Product                 ->  files expected
-------------------------------------------------------------
7-pin-rack            ->  7-Pin Rack             ->  main.jpg, model.glb
wall-mount-cup-holder ->  Wall Mount Cup Holder  ->  main.jpg, model.glb
e-breakaway-mount     ->  E-Breakaway Mount      ->  main.jpg, model.glb
battery-vent-cap      ->  Battery Vent Cap       ->  main.jpg, model.glb
fresh-water-cap       ->  Fresh Water Cap        ->  main.jpg, model.glb
bw-pin-rod            ->  B&W Pin Rod            ->  main.jpg, model.glb
screw-covers          ->  Screw Covers           ->  main.jpg, model.glb
corner-covers         ->  Corner Covers          ->  main.jpg, model.glb
jbl-charge-5-wall-mount -> JBL Charge 5 Wall Mount -> main.jpg, model.glb

TIPS
- .jpg or .png both work for photos (keep the .jpg names above, or change the
  paths in index.html's PRODUCTS list to match).
- Roughly square-ish / landscape photos look best in the cards (they're cropped to 4:3).
- Keep image files reasonably small (under ~500 KB each) so the site loads fast.
