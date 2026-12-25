# 🧊 Learn 3D Modeling

![Level: Beginner to intermediate](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-2ea44f)
![Blender 5.2 LTS](https://img.shields.io/badge/Blender-5.2%20LTS-E87D0D?logo=blender&logoColor=white)
![Covers: games, film, 3D printing, CAD](https://img.shields.io/badge/Covers-Games%20%7C%20Film%20%7C%203D%20Printing%20%7C%20CAD-5c2d91)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Learn-3D-Modeling?label=updated)](https://github.com/ImmuneMoon/Learn-3D-Modeling/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Learn-3D-Modeling.pdf)**

## 📖 Overview
**Learn 3D Modeling** takes you from "what is a vertex?" to building, texturing, animating and exporting your own models, using **Blender**, which is free. It covers:
- what 3D modeling is used for, and the main ways of doing it: polygons, sculpting, CAD, and splines and patches, with a look back at Animation:Master and retro CGI;
- choosing software, with an honest comparison of free and paid tools;
- installing Blender, finding your way around, and a hands-on first hour where you model a mug;
- modeling fundamentals: topology, normals, scale and the everyday modifiers;
- sculpting, retopology, UV unwrapping, materials, texturing and baking;
- rigging, animation, physics and secondary motion;
- rendering on modest hardware, and exporting for games and for 3D printing;
- free courses, free assets and what their licenses allow;
- a practice project ladder and a table of common beginner mistakes.

## ⚠️ Important Notes
* **Software changes fast.** Blender gets a new version roughly every four months, and prices and licenses for paid tools change too. Menu names here match Blender 5.2 LTS. If something looks different, check the [Blender Manual](https://docs.blender.org/manual/en/latest/) for your version.
* **Prices are left out on purpose.** Where a tool costs money, this guide says how it's sold (free, one-time purchase or subscription) rather than quoting a figure that may be out of date. Check each official site before you buy.
* **Respect licenses.** Free models, textures and add-ons each come with terms. Read **Section 16** before you use someone else's work in something you share or sell.
* **Only install add-ons you trust.** Blender add-ons and extensions run with full access to your PC. The official [Blender Extensions](https://extensions.blender.org/) site is the safest place to start.
* **The videos are their creators' work.** They're credited and linked so you can watch them on their own channels.

## 🚀 How to Use
Download the PDF above, or read on below. Brand new? Read **Sections 1 to 3** for the big picture, install Blender with **Section 4**, then follow **Sections 5 and 6** with Blender open. After that, dip into whichever topic you need, and use **Section 18** to pick your next project.

This guide works alongside these others:
* [3D Printing: Getting Started](https://github.com/ImmuneMoon/3D-Printing-Getting-Started) - Printers, slicers, safety and calibration, for printing what you model here.
* [Learn Game Development](https://github.com/ImmuneMoon/Learn-Game-Development) - Engines, scope and shipping, for turning your models into game assets.
* [Batch Image and 3D Tools: GIMP, Blender and Pillow](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow) - Running Blender from scripts, rendering from the command line, and installing add-ons.
* [Learning How to Learn Programming](https://github.com/ImmuneMoon/Learning-How-to-Learn-Programming) - Study habits that apply just as well to 3D: plan, learn, build, review.
* [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing) - Building a portfolio site and finding freelance work, which applies to 3D artists too.

---

<!-- guide:start -->

## Contents

1. [What 3D Modeling Is Used For](#1-what-3d-modeling-is-used-for)
2. [The Main Approaches](#2-the-main-approaches)
3. [Choosing Software](#3-choosing-software)
4. [Installing Blender](#4-installing-blender)
5. [Interface, Navigation and Shortcuts](#5-interface-navigation-and-shortcuts)
6. [Your First Hour: Model a Mug](#6-your-first-hour-model-a-mug)
7. [Modeling Fundamentals](#7-modeling-fundamentals)
8. [Sculpting](#8-sculpting)
9. [UV Unwrapping, Materials and Texturing](#9-uv-unwrapping-materials-and-texturing)
10. [Rigging and Animation Basics](#10-rigging-and-animation-basics)
11. [Physics and Secondary Motion](#11-physics-and-secondary-motion)
12. [Rendering](#12-rendering)
13. [Exporting for Games](#13-exporting-for-games)
14. [Exporting for 3D Printing](#14-exporting-for-3d-printing)
15. [Free Learning Resources](#15-free-learning-resources)
16. [Assets and Licenses](#16-assets-and-licenses)
17. [Hardware](#17-hardware)
18. [A Practice Project Ladder](#18-a-practice-project-ladder)
19. [Common Beginner Mistakes](#19-common-beginner-mistakes)
20. [Sources](#20-sources)

---

## 1. What 3D Modeling Is Used For

A 3D model is a description of a shape that a computer can display, animate, render into a picture, or send to a machine. The same basic skills lead to very different jobs and hobbies:

| Field | What the models are for | What matters most |
|---|---|---|
| **Games** | Characters, props and environments that run in real time in an engine such as Godot, Unity or Unreal | Low enough polygon counts to run smoothly, clean UVs, baked textures |
| **Film, TV and animation** | Characters, sets and effects that are rendered frame by frame | Detail, deformation for animation, realistic materials and lighting |
| **3D printing** | Physical objects: replacement parts, figures, cosplay props, gadgets | A solid, watertight mesh, real-world size, printable wall thickness |
| **Product design and CAD** | Parts and products that must fit together and be manufactured | Exact measurements and tolerances, editable design history |
| **Visualization** | Architecture, interiors, product shots, advertising | Accurate scale, convincing lighting and materials |
| **XR and the web** | Models for AR and VR apps and 3D on web pages | Small file sizes, the glTF format |

You don't have to pick one now. Blender covers most of these, and the fundamentals in Sections 5 to 7 apply everywhere.

---

## 2. The Main Approaches

There are four main ways to make a 3D shape. Most real projects mix them.

### 2.1 Polygon (box) modeling
You start from a simple shape such as a cube or cylinder and push, pull, cut and extrude its points, edges and faces until it becomes your object. It gives you precise control over the mesh, which is what games and animation need. This is where most beginners start, and it's what **Section 6** teaches.

### 2.2 Digital sculpting
You shape a dense mesh with brushes, as if it were clay. It's the fastest way to make organic forms: faces, creatures, rocks, fabric folds. Sculpts usually have far too many polygons for games or animation, so they're often **retopologized** (rebuilt as a lighter mesh) and their detail is **baked** into textures (Sections 8 and 9).

### 2.3 CAD and parametric modeling
CAD tools build exact solids from sketches and features ("extrude this 20 mm", "fillet that edge 2 mm"). **Parametric** CAD keeps a history, so you can change one dimension and the whole model updates. It's the right tool for functional parts, enclosures and anything that must fit together. Fusion and FreeCAD work this way; Plasticity is a related, more artist-friendly tool for precise solid and surface modeling.

### 2.4 Splines and patches
Instead of flat polygons, the surface is defined by smooth curves. **NURBS** surfaces are used widely in industrial design. A different idea, **spline patch modeling**, builds a character from a cage of curves, with each patch between curves forming a smooth surface.

### 2.5 History aside: Animation:Master and retro CGI
Yopachi's 17-minute video essay [The 90s CGI software that fell through the cracks.](https://www.youtube.com/watch?v=7IH484CC-DQ) is about **Animation:Master** (A:M, often just called "Hash"), a low-cost character animation package that builds everything from splines. It's a good look at a road the industry didn't take. The main points:

- **Retro CGI isn't the same as low-poly** ([jump to 3:17](https://youtu.be/7IH484CC-DQ?t=197)). The essay argues that much early CGI was built from smooth curves, and the blocky look came later with 1990s game consoles. The famous Utah teapot, for example, was modeled in 1975 with Bézier curves. In A:M, the surfaces between splines are called **patches**.
- **Start simple with a lathe** ([jump to 4:13](https://youtu.be/7IH484CC-DQ?t=253)). Spin a single profile curve around an axis and you get bottles, vases, lamps and bombs. The essay's advice to keep original models simple, so you don't get overwhelmed, applies to any software. In Blender, the same idea is the **Spin** tool in Edit Mode or the **Screw** modifier.
- **Quick rigging, particles and hair** ([jump to 5:26](https://youtu.be/7IH484CC-DQ?t=326)). Bones can be added and weighted with one click. The essay warns that particles and hair can multiply render times, so use them sparingly.
- **Lighting then and now** ([jump to 6:14](https://youtu.be/7IH484CC-DQ?t=374)). A:M uses the classic **Phong** shading model from the 1970s, while modern tools use physically based rendering (PBR, Section 9.2). That difference is a big part of the "old CGI" look.
- **Tricks for a retro style** ([jump to 6:54](https://youtu.be/7IH484CC-DQ?t=414)): turn off anti-aliasing and ambient occlusion, lower the frame rate, work within GIF limits and restricted color palettes (with dithering or posterization), and use hard shadows or none at all. Section 12.4 translates these into Blender settings.
- **The history** ([jump to 8:37](https://youtu.be/7IH484CC-DQ?t=517)). Martin Hash worked at Hewlett-Packard before founding Hash, Inc. in the Pacific Northwest. Animation:Apprentice came out in 1987, followed by Animation:Journeyman. In 1992, version 1 of what became A:M was sold with the Will Vinton claymation studio as "Will Vinton's Playmation" (the video remembers the name as "Claymation"; Wikipedia gives Playmation), and the Animation:Master name arrived with version 2 in 1993.
- **A launchpad for artists** ([jump to 10:38](https://youtu.be/7IH484CC-DQ?t=638)). Victor Navone's viral short *Alien Song* was animated with A:M's help, and Pixar hired him in 2000. The essay notes a pattern: artists found their voice in A:M, then moved to Maya when studios hired them, which may be why it never scaled into a studio standard.
- **The Tin Woodman of Oz** ([jump to 12:43](https://youtu.be/7IH484CC-DQ?t=763)): a feature-length film led by Martin Hash and made by a volunteer community entirely in A:M, released around 2009.
- **Is it still available?** ([jump to 16:31](https://youtu.be/7IH484CC-DQ?t=991)) Yes. It isn't free, but Hash, Inc. still sells it in 2026 as a low-cost subscription from [hash.com](https://www.hash.com/), with version 19.5 listed as its latest stable release (December 2024). The creator warns that each version only runs on the operating system it was made for.

The essay's closing advice, passed on from the creator's old design teacher, is simply "Know your tool." Whatever software you pick, learning it deeply matters more than having the most features.

### 2.6 Procedural modeling (a bonus)
Some models are generated by rules rather than shaped by hand: a fence that adds posts as you stretch it, or a city built from a few parameters. Blender's **Geometry Nodes** and SideFX **Houdini** work this way. It's an intermediate-to-advanced topic, but worth knowing it exists. For a practical 3D printing example, see [section 14.6](#146-threads-fits-and-geometry-nodes-tools).

---

## 3. Choosing Software

**If you're not sure, start with Blender.** It's free for any purpose, including commercial work, runs on Windows, macOS and Linux, and covers modeling, sculpting, texturing, rigging, animation, simulation, rendering and video editing. Skills you learn in it transfer to every other tool on this list.

| Software | Best at | How it's sold (November 2026) | Platforms |
|---|---|---|---|
| **[Blender](https://www.blender.org/)** | Almost everything: modeling, sculpting, animation, rendering | Free and open source (GNU GPL), for any purpose | Windows, macOS (Apple Silicon), Linux |
| **[ZBrush](https://www.maxon.net/en/zbrush)** (Maxon) | High-detail sculpting, the industry standard for characters and creatures | Subscription (alone or in Maxon One), with a 14-day trial. **ZBrush for iPad** has a free version with a limited brush set | Windows, macOS, iPad |
| **[Maya](https://www.autodesk.com/products/maya/overview)** (Autodesk) | Animation and rigging in film, TV and games studios | Subscription. **Maya Indie** costs less for people earning under $100,000 a year from creative work, in many countries. Free one-year education licenses, renewable while you're eligible | Windows, macOS, Linux |
| **[3ds Max](https://www.autodesk.com/products/3ds-max/overview)** (Autodesk) | Modeling for games and architectural visualization | Subscription, with a 30-day trial. **3ds Max Indie** and education licenses on the same terms as Maya | Windows 11 only |
| **[Houdini](https://www.sidefx.com/products/houdini-apprentice/)** (SideFX) | Procedural modeling and simulations: smoke, fire, destruction, water | **Houdini Apprentice** is free for non-commercial learning, limited to 1920 x 1080 renders with a watermark on most formats. **Indie** is a low-cost commercial license for those earning under $100,000 a year | Windows, macOS, Linux |
| **[Plasticity](https://www.plasticity.xyz/)** | Precise hard-surface and product shapes, with an artist-friendly CAD approach | One-time purchase (Indie and Studio tiers, each with 12 months of updates), no subscription. 30-day free trial | Windows, macOS, Linux |
| **[Fusion](https://www.autodesk.com/products/fusion-360/personal)** for personal use (Autodesk) | Parametric CAD for functional parts and 3D printing | Free for personal, non-commercial projects, for individuals earning under $1,000 a year from it, with limited features. Full Fusion is a subscription | Windows, macOS (cloud-based) |
| **[FreeCAD](https://www.freecad.org/)** | Parametric CAD with no strings attached | Free and open source. Version 1.1 was released in March 2026 | Windows, macOS, Linux |
| **[Tinkercad](https://www.tinkercad.com/)** (Autodesk) | Absolute beginners and kids, simple printable designs from basic shapes | Free, in a web browser. Exports STL, OBJ and glTF | Any modern browser |
| **[Nomad Sculpt](https://nomadsculpt.com/)** | Sculpting on a tablet or phone with a stylus | One-time purchase per store (mobile and desktop licenses are separate). Free desktop trial and a web demo | iPad, iPhone, Android, Windows, macOS |

A few practical pointers:
- **For 3D printing functional parts** (brackets, enclosures, anything with measurements), a CAD tool such as Fusion or FreeCAD is often easier than Blender. For figures, sculptures and decorative prints, Blender or a sculpting app is better.
- **For game art,** Blender is enough to ship real games. Studios often use Maya or 3ds Max, but they hire on portfolio and fundamentals.
- **For sculpting on the sofa,** Nomad Sculpt or ZBrush for iPad on a tablet with a stylus is a lovely way to practice, and both export to Blender.
- **Watch the license terms.** Free or cheap tiers of paid tools (Houdini Apprentice, Fusion for personal use, education licenses) don't allow commercial work. Blender, FreeCAD and Tinkercad have no such limit.

---

## 4. Installing Blender

### 4.1 Which version
- **The current release is Blender 5.2 LTS**, updated to 5.2.3 on October 22, 2026. Blender 5.3 is in release-candidate testing and due in mid-November 2026.
- **LTS (Long-Term Support)** versions get bug fixes for two years without new features. Blender 5.2 LTS is supported until July 2028, and Blender 4.5 LTS is also still maintained.
- **Regular releases** (such as 5.3) arrive roughly every four months with new features, and stop getting fixes once the next one is out.

**Which should you pick?** For learning, either is fine. Pick the **LTS** if you want stability and fewer surprises, or the **latest** if a tutorial you're following needs a new feature. Tutorials made for Blender 4.x and 5.x look very similar; tutorials made before Blender 2.80 (2019) use a very different interface, so skip those.

### 4.2 Where to get it
Only download Blender from these official sources. Search ads and "free download" sites sometimes bundle malware.

To get to the official download page: open your web browser, click in the address bar at the top, type `blender.org/download`, and press **Enter**. For the Microsoft Store option, press the **Windows key**, type `Microsoft Store`, press **Enter**, then search the store for `Blender`. For Steam, open the Steam app and search its **Store** for `Blender`.

| Option | Good for | Notes |
|---|---|---|
| **[blender.org/download](https://www.blender.org/download/)** installer | Most people | Adds a Start menu entry and opens `.blend` files with Blender. Needs administrator rights. |
| **blender.org portable `.zip`** | Keeping several versions side by side, or no admin rights | Extract to a folder and run `blender.exe`. No Start menu entry or file association. |
| **[Microsoft Store](https://apps.microsoft.com/detail/9PP3C07GTVRH)** | Automatic updates on Windows | Updates install by themselves. |
| **[Steam](https://store.steampowered.com/app/365670/Blender/)** | People who already use Steam | Free. Steam updates it automatically. On Windows and Linux, Steam installs don't open `.blend` files by double-click. |

Pick the **x64** build for most PCs, or **ARM64** for Windows on Arm laptops. On macOS, Blender 5 needs an Apple Silicon Mac and macOS 13 (Ventura) or newer. On Linux, the official `.tar.xz` works on most recent distributions, and many distributions also package it.

**Running the installer:** open File Explorer (press **Windows key + E**), click **Downloads** on the left, and double-click the Blender file you downloaded. The setup wizard asks, in order (unsure of the exact wording): a welcome screen (click **Next**), the license agreement (tick the box to accept it, then **Next**), which parts to install (leave the defaults, click **Next**), and a ready-to-install screen (click **Install**). Windows then asks whether to allow the app to make changes to your device: click **Yes**, since installing needs administrator rights. Click **Finish** on the last screen.

**Using the portable `.zip`:** in **Downloads**, right-click the `.zip`, choose **Extract All**, pick a folder, and click **Extract**. Open the new folder and double-click `blender.exe`.

> **Tip:** auto-updating stores can move you to a new version in the middle of a project. If that worries you, use the installer or the portable `.zip`, and update when you're ready.

### 4.3 GPU notes
Blender runs on most graphics cards from the last several years, but rendering with **Cycles** is much faster on a supported GPU:

| GPU | Cycles backend | Needs |
|---|---|---|
| NVIDIA | **OptiX** (best, uses RTX ray-tracing cores) or **CUDA** | GeForce 900 series or newer (compute capability 5.0+). OptiX needs driver 575 or newer. |
| AMD | **HIP** | RDNA (Radeon RX 5000 series) or newer, including some APUs |
| Intel | **oneAPI** | Intel Arc A-series or B-series |
| Apple | **Metal** | Apple Silicon, macOS 13 or newer |

To turn it on, with Blender open (Section 4.4 shows how to start it):
1. Go to **Edit** > **Preferences** > **System**. (**Edit** is in the menu bar along the very top of the Blender window.)
2. Under **Cycles Render Devices**, pick your backend and check the box for your graphics card.
3. In **Render Properties**, set **Device** to **GPU Compute**. **Render Properties** is one of the tabs down the side of the **Properties** editor, at the bottom right of the window (unsure of its exact icon: hover over each tab until its name appears).

Keep your graphics driver up to date from NVIDIA, AMD or Intel directly. Most crashes and display glitches on Windows are driver problems. To get there, open your web browser, type the maker's site (`nvidia.com`, `amd.com` or `intel.com`) in the address bar, press **Enter**, and look for its **Drivers** page (unsure of the exact link name on each site).

### 4.4 First launch
1. Open Blender. If you used the installer or the Microsoft Store, press the **Windows key**, type `blender`, and press **Enter**. For the portable `.zip`, double-click `blender.exe` in its folder; for Steam, click Blender in your Steam **Library**, then its big start button (unsure whether it reads **Play** or **Launch**). A splash screen appears.
2. Under **New File**, click **General**.
3. If you have a laptop with no middle mouse button or no number pad, open **Edit** > **Preferences** > **Input** and turn on **Emulate 3 Button Mouse** (then **Alt** + left-drag orbits) and **Emulate Numpad** (then the top-row number keys act as the number pad). A cheap mouse with a clickable scroll wheel is still much nicer (see **Section 17**).

---

## 5. Interface, Navigation and Shortcuts

### 5.1 The main areas
When you open a **General** file you'll see:
- **3D Viewport** (the big middle area): your scene, with the default cube, a camera and a light.
- **Toolbar** on the left of the viewport (press **T** to show or hide) and **Sidebar** on the right (press **N**).
- **Outliner** (top right): a list of everything in the scene. Click the eye to hide something; click the camera icon to hide it from renders.
- **Properties editor** (bottom right): a column of tabs for render settings, the selected object, its **Modifiers** (the wrench icon), its **Material** and more.
- **Timeline** (bottom): frames and playback for animation.
- **Workspaces** (tabs along the top, such as **Layout**, **Modeling**, **Sculpting**, **UV Editing**, **Shading**): ready-made layouts for each kind of task.

Two ideas make Blender click:
- **Modes.** In **Object Mode** you move whole objects. In **Edit Mode** (press **Tab**) you edit an object's vertices, edges and faces. Sculpt, paint and pose modes are chosen from the drop-down at the top left of the viewport.
- **Shortcuts work where the mouse is.** Pressing a key does something in whichever area your pointer is over. If a shortcut "doesn't work", check where the mouse is.

### 5.2 Moving around the viewport

| Action | Mouse or key |
|---|---|
| Orbit (rotate the view) | Drag with the **middle mouse button** |
| Pan | **Shift** + middle-drag |
| Zoom | **Scroll wheel**, or **Ctrl** + middle-drag |
| Frame the selected object | **Numpad .** (or **View** > **Frame Selected**) |
| Frame everything | **Home** |
| Front, right and top views | **Numpad 1**, **3** and **7** (add **Ctrl** for back, left and bottom) |
| Toggle perspective and orthographic | **Numpad 5** |
| Look through the camera | **Numpad 0** |
| View pie menu (no number pad needed) | **`** (the key left of **1**) |

You can also click and drag the colored axis gizmo at the top right of the viewport to orbit, and the hand and magnifier icons beside it to pan and zoom.

### 5.3 The shortcuts you'll use every day

| Key | Does |
|---|---|
| **G**, **R**, **S** | Grab (move), rotate, scale. Then type **X**, **Y** or **Z** to lock to an axis, type a number, and press **Enter** (or right-click or **Esc** to cancel). |
| **Tab** | Switch between Object Mode and Edit Mode |
| **1**, **2**, **3** (in Edit Mode) | Vertex, edge or face selection |
| **A** / **Alt+A** | Select all / deselect all |
| **Shift+A** | Add menu (meshes, lights, cameras and more) |
| **X** or **Delete** | Delete |
| **Shift+D** | Duplicate |
| **E** | Extrude |
| **I** (in Edit Mode) | Inset faces |
| **Ctrl+R** | Loop cut |
| **Ctrl+B** | Bevel edges |
| **Alt+click** | Select an edge loop |
| **Ctrl+A** | Apply menu (location, rotation, scale) |
| **H** / **Alt+H** | Hide / unhide |
| **F3** | Search for any command by name |
| **F9** | Reopen the **Adjust Last Operation** panel |
| **Ctrl+Z** / **Ctrl+Shift+Z** | Undo / redo |
| **F12** | Render an image |
| **Ctrl+S** | Save |

> **Lost?** Press **F3** and type what you want, such as "subdivide" or "apply scale". The search shows the menu path and shortcut too, which is a great way to learn.

---

## 6. Your First Hour: Model a Mug

This short project uses the most common tools: adding shapes, Edit Mode, deleting faces, modifiers, loop cuts, materials and rendering. Take your time and use **Ctrl+Z** freely.

### 6.1 Make the body
1. Start Blender and choose **General**.
2. Hover over the viewport. The default cube is already selected, so press **X** and choose **Delete**.
3. Press **Shift+A** and choose **Mesh** > **Cylinder**.
4. Make it taller: press **S**, then **Z**, type `1.2` and press **Enter**.
5. **Apply the scale** so modifiers behave: press **Ctrl+A** and choose **Scale**. (Section 7.5 explains why.)

### 6.2 Open the top
1. Press **Tab** to enter Edit Mode, then **3** for face selection.
2. Click the top face of the cylinder (orbit with the middle mouse button if you need to).
3. Press **X** and choose **Faces**. The cylinder is now an open cup with no thickness.
4. Press **Tab** to return to Object Mode.

### 6.3 Give it thickness and smoothness
1. In the **Properties** editor, click the wrench (**Modifiers**) tab.
2. Click **Add Modifier** > **Generate** > **Solidify**, and set **Thickness** to `0.1`. The cup now has walls.
3. Press **Ctrl+2**. This adds a **Subdivision Surface** modifier at level 2, which smooths the shape. Notice how the mug becomes soft and blobby.
4. Right-click the mug and choose **Shade Smooth** to hide the facets.

### 6.4 Sharpen the edges with loop cuts
A subdivided mesh is rounded wherever edges are far apart. Adding edges close to a corner keeps that corner crisp. These are called **support loops**.

1. Press **Tab** for Edit Mode.
2. Press **Ctrl+R** and hover over one of the long vertical edges of the side. A yellow ring appears around the mug.
3. Click once, then slide the mouse until the new ring sits close to the **top rim**, and click again.
4. Repeat and place a second ring close to the **bottom**.
5. Press **Tab**. The rim and base now look much tighter.

> The bottom of the cylinder is one big face with many sides, called an **n-gon**. N-gons can shade badly under subdivision, but this one is flat, so it's fine here. Section 7.2 explains when n-gons matter.

### 6.5 Add a handle
1. Press **Shift+A** and choose **Mesh** > **Torus**.
2. In the **Adjust Last Operation** panel at the bottom left of the viewport, set **Major Radius** to `0.4` and **Minor Radius** to `0.1`. (If the panel has closed, press **F9**.)
3. Stand it upright: press **R**, **X**, type `90`, and press **Enter**.
4. Move it to the side: press **G**, **X**, type `1.3`, and press **Enter**.
5. Press **Numpad 7** for the top view, and nudge it with **G**, **X** until the handle just meets the mug's wall. Right-click it and choose **Shade Smooth**.

### 6.6 Color, camera and render
1. Click the mug. In **Properties**, open the **Material** tab (the red sphere icon), click **New**, and change **Base Color**. Do the same for the handle.
2. Press **Numpad 0** to look through the camera. If the mug isn't framed well, press **Numpad 0** again to leave, orbit to a nice angle, then choose **View** > **Align View** > **Align Active Camera to View**.
3. Press **F12** to render. In the window that opens, choose **Image** > **Save As** to save the picture.
4. Press **Ctrl+S** to save your `.blend` file.

You've just used the core loop of all 3D work: block out a shape, refine it with modifiers and edges, add materials, light it and render it. Next, try the **[Blender Guru donut tutorial](#15-free-learning-resources)**, which goes much further.

---

## 7. Modeling Fundamentals

### 7.1 Vertices, edges and faces
Every mesh is built from **vertices** (points), **edges** (lines between two vertices) and **faces** (flat surfaces between three or more edges). Edit Mode lets you select and move each kind (keys **1**, **2** and **3**). A face with three sides is a **triangle** (tri), four sides a **quad**, and more than four an **n-gon**.

### 7.2 Topology, quads and edge flow
**Topology** is how the vertices are connected: the layout of the wireframe, not the shape itself.
- **Prefer quads** on anything that will be subdivided, sculpted or animated. Quads subdivide predictably, form clean **edge loops** you can select with **Alt+click**, and bend nicely.
- **Triangles are fine** on flat, rigid surfaces and are what game engines use in the end anyway (every face is turned into triangles on export).
- **N-gons are fine on flat areas** that won't be subdivided or deformed, but avoid them on curved or bending surfaces, where they cause pinches and shading artifacts.
- **Edge flow** means the loops follow the form: around eyes and mouths, around joints such as elbows and knees, and along the length of limbs. Good flow makes deformation and further editing easy.
- **Poles** are vertices where three, or five or more, edges meet. They're unavoidable, but keep them away from places that bend or need to look perfectly smooth.

### 7.3 Normals
Each face has a front and a back, and its **normal** points out of the front. Flipped normals cause dark patches in renders, odd behavior in game engines, and failed 3D prints.
- To check: open the **Viewport Overlays** drop-down (top right of the viewport) and turn on **Face Orientation**. Back faces show in **red**.
- To fix: in Edit Mode, select everything (**A**) and choose **Mesh** > **Normals** > **Recalculate Outside** (**Shift+N**).

### 7.4 Shading: smooth, flat and auto smooth
Right-click an object in Object Mode for **Shade Smooth**, **Shade Auto Smooth** and **Shade Flat**. **Shade Auto Smooth** adds a **Smooth by Angle** modifier: faces meeting at a shallow angle look smooth, and sharp corners stay sharp, which suits most hard-surface models.

### 7.5 Scale and applying transforms
When you scale an object in Object Mode, Blender stores that as a scale value on the object, while the mesh underneath stays the same size. Modifiers such as **Bevel** and **Solidify**, physics, UV tools and exporters often work on the unscaled mesh, so the results come out stretched or uneven.

**The habit:** after scaling or rotating in Object Mode, press **Ctrl+A** and choose **Scale** (or **All Transforms**). You can check the values in the Sidebar (**N**) under **Item**: a scale of `1.000` on all axes is what you want before modifiers, rigging and export.

Also model at **real size**. Blender's default unit is the meter, so a mug is about 0.1 m tall and a door about 2 m. Real size makes lighting, physics, game export and 3D printing all behave as expected.

### 7.6 The modifiers you'll use most
Modifiers change an object without destroying the original mesh, so you can tweak or remove them at any time. Add them in **Properties** > **Modifiers** > **Add Modifier**. They run from top to bottom, and order matters.

| Modifier | Does | Typical use |
|---|---|---|
| **Mirror** | Mirrors the mesh across an axis | Model half of a symmetrical object (a face, a car, a chair). Turn on **Clipping** so center vertices stay on the mirror line. |
| **Subdivision Surface** | Smooths the mesh by subdividing it (**Ctrl+1** to **Ctrl+3**) | Organic shapes and smooth hard-surface models. Add support loops to keep edges sharp. |
| **Bevel** | Rounds or chamfers edges | Catching highlights on hard edges. Real objects rarely have perfectly sharp corners. |
| **Boolean** | Cuts one object out of another, joins them, or keeps the overlap | Holes, slots and panel cuts. The **Exact** solver is the most reliable; **Manifold** is fast but needs closed meshes. |
| **Solidify** | Gives a surface thickness | Walls, cloth, cups, armor plates, and printable shells |
| **Array** | Repeats the object, in a line or (in Blender 5) around a circle or along a curve | Fences, stairs, chains, bolts around a flange |

Other useful ones: **Screw** (spin a profile around an axis, like a lathe, for bottles, vases and lamps), **Decimate** (reduce polygons), **Weld** (merge nearby vertices), **Shrinkwrap** (stick a mesh onto another surface) and **Remesh**.

> **Applying a modifier** (from its drop-down menu, or **Ctrl+A** while hovering over it) makes its result permanent. Leave modifiers live while you work, and apply them only when you need to, such as before sculpting on the result. Exporters can apply them for you on export.

### 7.7 A clean-up checklist
Before you call a model finished:
- [ ] Scale applied (Section 7.5)
- [ ] Normals facing outward (Section 7.3)
- [ ] No doubled vertices: in Edit Mode, select all, then **Mesh** > **Clean Up** > **Merge by Distance**
- [ ] Objects and materials given sensible names in the Outliner
- [ ] Origin in a sensible place: **Object** > **Set Origin**, for example at the base of a prop so it sits on the floor

---

## 8. Sculpting

### 8.1 The basics
Switch to the **Sculpting** workspace, or pick **Sculpt Mode** from the mode drop-down. Brushes are chosen from the toolbar and the asset shelf (**Shift+Space**).

| Key | Does |
|---|---|
| **F** | Change brush radius (move the mouse, then click) |
| **Shift+F** | Change brush strength |
| **Ctrl** while stroking | Invert the brush (carve instead of add, for example) |
| **S** | Switch to the **Smooth** brush |
| **Shift+Space** | Open the brush asset shelf |
| **X**, **Y**, **Z** symmetry buttons (in the header) | Mirror strokes across the model |

Start with a handful of brushes: **Draw**, **Clay Strips** (build up form), **Grab** (move big masses), **Smooth**, **Inflate**, **Crease** (sharp lines) and **Snake Hook** (pull out horns and tendrils). Work from big shapes to small: get the silhouette and proportions right before any detail.

### 8.2 Getting enough polygons: three methods

| Method | How it works | Good for |
|---|---|---|
| **Voxel Remesh** | Rebuilds the whole mesh as an even grid. Press **R** to set the voxel size, **Ctrl+R** to remesh. | Blocking out and merging shapes early on. It discards UVs and other mesh data, so don't use it on finished, textured models. |
| **Dynamic Topology (Dyntopo)** | Adds detail only where you brush. Turn it on in the **Dyntopo** panel. | Free-form sculpting, adding horns or spikes anywhere |
| **Multiresolution modifier** | Adds subdivision levels you can step up and down between | Fine detail on a model with good base topology, and for baking normal maps later |

A common workflow: block out with voxel remesh, refine with Dyntopo or more remeshing, then retopologize and add a **Multiresolution** modifier for the final detail.

### 8.3 Retopology
A sculpt can have millions of polygons, which is too heavy for games or animation. **Retopology** means building a new, lighter, quad-based mesh over the top of the sculpt.
- **By hand:** create a new mesh, turn on snapping to the sculpt's surface, and use the **Poly Build** tool and extrusions. The **Retopology** viewport overlay lets you see your new mesh clearly over the sculpt.
- **Automatically:** **Properties** > **Data** (the green triangle) > **Remesh**, then **Quad** and **QuadriFlow Remesh**, gives a quick quad mesh. It works best on simple shapes; for characters that will animate, hand-made topology is still better.
- Then **bake** the sculpt's detail onto the low-poly model as a normal map (Section 9.4).

### 8.4 Sculpting inspiration and fun
Two short clips show what sculpting looks like in practice:
- **Mark G-hamm Artist**, [Sculpting an alien spaceship](https://www.youtube.com/watch?v=_D8SwL1-DQU): a one-minute time-lapse that walks through a complete concept-art workflow in Blender:
  1. **Sculpt the overall shape** freely in Sculpt Mode, without worrying about small details.
  2. **Kitbash:** dress the sculpt with ready-made parts such as gun turrets, rocket boosters and windows. Kitbashing (reusing a library of small parts) adds a lot of believable detail quickly. You can build your own parts library, or use free assets (Section 16).
  3. **Light and pose it** in a scene, adding volumetrics (light visible in the air) and lots of small lights.
  4. **Paint over the render** in an image editor, adding jet trails, stars and a planet to finish it as an illustration. The video uses Photoshop; free editors such as GIMP or Krita work too.

  It's a good example of building big forms first, adding detail last, and not expecting the 3D render to be the final image.
- **TheBeakedRook**, [Modeling Nonsense](https://www.youtube.com/watch?v=ZMe6iDHKv5Y): a humorous, under-a-minute short of a tired artist modeling a character whose hair keeps "melting" into the wrong shape, until it finally clicks. Watch it for a laugh, and as a reminder that stylized hair is one of the hardest things to model and that every model looks silly halfway through.

### 8.5 Do you need a graphics tablet?
**No.** You can sculpt perfectly well with a mouse, especially while learning. A pen tablet (such as those from Wacom, Huion or XP-Pen) adds **pressure sensitivity**, so pressing harder makes a stronger or bigger stroke, which feels more natural for long sculpting sessions. Entry-level tablets without a screen are inexpensive. Pressure settings are in **Edit** > **Preferences** > **Input** > **Tablet**, and each brush has a pressure toggle next to its radius and strength. A tablet or phone with a stylus running Nomad Sculpt or ZBrush for iPad is another option (Section 3).

---

## 9. UV Unwrapping, Materials and Texturing

### 9.1 UV unwrapping
A **UV map** flattens a 3D surface into 2D, like peeling an orange or unfolding a cardboard box, so a flat image can be wrapped back onto it.
1. Switch to the **UV Editing** workspace.
2. In Edit Mode, select edges where the surface should be "cut" and choose **Edge** > **Mark Seam**. Hide seams where they won't be seen: under an arm, along the back of a mug's handle.
3. Select all (**A**), press **U**, and choose **Unwrap Angle Based** (or **Unwrap Conformal**). The flattened pieces, called **islands**, appear in the UV Editor on the left.
4. For quick results on hard-surface props, **U** > **Smart UV Project** cuts and unwraps automatically.

Check the result with a test pattern: in the **Shading** workspace, add an **Image Texture** node, click **New**, and set **Generated Type** to **UV Grid**. Even, square checkers mean little stretching.

### 9.2 Materials and PBR basics
Modern renderers and game engines use **physically based rendering (PBR)**: materials described by a few real-world properties rather than tricks. In Blender, the main material node is the **Principled BSDF**. Its key inputs:

| Input | What it means |
|---|---|
| **Base Color** | The surface color, with no lighting or shadow baked in |
| **Metallic** | 0 for non-metals (plastic, wood, skin), 1 for bare metal. Rarely anything in between. |
| **Roughness** | 0 is mirror-smooth, 1 is completely matte. This does most of the work in making materials look real. |
| **Normal** | Fakes small bumps and grooves using a **normal map**, without extra polygons |
| **Alpha**, **Emission**, **Transmission** | Transparency, glowing, and glass-like see-through materials |

Edit materials in the **Shading** workspace, where the node editor sits below the viewport.

### 9.3 Image textures, painting and free texture tools
- **Image textures:** a PBR texture set usually includes a base color (albedo) map, a roughness map and a normal map, and sometimes metallic, ambient occlusion and height maps. Plug each into the matching Principled BSDF input. Set non-color maps (roughness, normal, metallic) to **Non-Color** in the Image Texture node, or the material will look wrong.
- **Texture painting in Blender:** the **Texture Paint** workspace lets you paint directly on your model.
- **Free texture sources:** [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/) both offer high-quality PBR textures (and HDRI lighting) under **CC0**, so you can use them for anything, including commercial work, without credit.
- **[Material Maker](https://www.materialmaker.org/):** a free, open-source (MIT) tool for building procedural PBR materials from nodes, with an experimental 3D painting tool. It's built on the Godot engine and is name-your-own-price (including free) on itch.io.
- **[ArmorPaint](https://armorpaint.org/):** a dedicated 3D texture painting app, similar in spirit to Substance Painter. Its source code is public; ready-made builds for Windows, macOS and Linux are a low-cost one-time purchase.

### 9.4 Baking
**Baking** saves information into an image texture. It's how you:
- turn a high-poly sculpt's detail into a **normal map** for a low-poly game model;
- turn procedural (node-based) materials into ordinary images that game engines and other apps can read;
- store lighting or **ambient occlusion** in a texture.

Baking uses the **Cycles** render engine. The short version:
1. Make sure the target (low-poly) model has a UV map.
2. In its material, add an **Image Texture** node with a new blank image, and click the node so it's **active** (Blender bakes into the active Image Texture node).
3. Set the render engine to **Cycles**, open **Render Properties** > **Bake**, and choose a **Bake Type** such as **Normal**, **Diffuse** or **Ambient Occlusion**.
4. For sculpt-to-low-poly baking, check **Selected to Active**, select the high-poly model, then the low-poly model last, and adjust **Extrusion** or **Max Ray Distance** if parts are missing.
5. Click **Bake**, then save the image (**Image** > **Save As** in the Image Editor). Baked images aren't saved with the `.blend` file until you do.

---

## 10. Rigging and Animation Basics

### 10.1 Armatures and bones
To animate a character, you give it a skeleton called an **armature**, made of **bones**.
1. **Shift+A** > **Armature** adds a single bone. In Edit Mode, extrude (**E**) new bones from the end of the last one to build a spine, arms and legs.
2. Name bones clearly, with **.L** and **.R** suffixes for left and right (such as `upper_arm.L`). Blender then lets you mirror poses and weights.
3. **Rigify**, an add-on that ships with Blender, can generate a complete, animator-friendly human rig from a template. Turn it on in **Edit** > **Preferences** > **Add-ons**: type `Rigify` in the search box at the top of that page and tick the checkbox beside it.

### 10.2 Skinning and weight painting
**Skinning** links the mesh to the bones.
1. Select the mesh, then **Shift**-click the armature so it's selected last.
2. Press **Ctrl+P** and choose **With Automatic Weights**. Blender calculates how much each bone moves each vertex.
3. Test it: select the armature, switch to **Pose Mode**, and rotate bones with **R**.
4. Where the mesh deforms badly, switch the mesh to **Weight Paint** mode and paint each bone's influence: red is full influence, blue is none.

### 10.3 Keyframes
Animation in Blender is built from **keyframes**: saved values at particular frames, with Blender filling in the frames between.
1. Go to frame 1 on the **Timeline**, pose or place your object, hover over the viewport and press **I**. Blender inserts keyframes straight away, for the channels set in **Preferences** > **Animation** > **Default Key Channels**. You can also hover over any property and press **I** to key just that one.
2. Move to a later frame, change the pose, and press **I** again.
3. Press **Space** to play.

### 10.4 The Graph Editor
The in-betweens follow curves, and the **Graph Editor** (change any area's editor type to **Graph Editor**) shows them. Flat sections mean the object has stopped; steep sections mean it's moving fast.
- Select keys and press **T** to change **interpolation**: **Bezier** eases in and out, **Linear** moves at a constant speed, and **Constant** jumps from one key to the next.
- Use the **Dope Sheet** for timing (moving keys left and right), and the Graph Editor for spacing (how motion speeds up and slows down).

The [12 principles of animation](https://en.wikipedia.org/wiki/Twelve_basic_principles_of_animation) (squash and stretch, anticipation, follow-through and so on) are worth learning early. A bouncing ball, then a pendulum, then a simple walk cycle is the classic path.

---

## 11. Physics and Secondary Motion

**Secondary motion** is the movement that follows the main action: hair swinging after a head turn, a coat settling after a jump, a ponytail bouncing on a walk. It's what makes animation feel alive, and simulations can do much of the work.

### 11.1 Blender's built-in simulations
Most are added from **Properties** > **Physics**, and their results should be **baked** (saved) before final rendering so they play back the same every time:

| Simulation | Use it for |
|---|---|
| **Cloth** | Flags, curtains, capes, tablecloths. Mark the moving object as a **Collision** object so the cloth drapes over it. |
| **Soft Body** | Jelly, squishy objects, wobbly antennae |
| **Rigid Body** | Things that fall, stack and knock over: dominoes, crates, falling rocks |
| **Fluid** | Liquids, and smoke and fire |
| **Hair** | Hair, fur and grass. Blender's current hair uses curves (**Shift+A** > **Curve** > **Empty Hair**), shaped in Sculpt Mode with hair brushes. |

**Object** > **Quick Effects** sets some of these up for you, such as **Quick Smoke** and **Quick Liquid**. Blender 5.2 also adds new, node-based **Cloth Dynamics** and **Hair Dynamics** that are marked **experimental**, so expect them to change.

### 11.2 Jiggle physics for bones
For characters, a simpler trick than full simulation is to make some bones "jiggle" so they lag behind and bounce as the body moves: hair strands, ears, tails, antennae, loose clothing.

The free **[Jiggle Physics](https://extensions.blender.org/add-ons/jiggle-physics/)** extension, by naelstrof, adds this to armature bones:
- Install it from **Edit** > **Preferences** > **Get Extensions** (it needs Blender 4.2 or newer). The first time, Blender asks to allow online access, with a button such as **Allow Online Access** (unsure of the exact label): click it, or the list stays empty. Then type `Jiggle Physics` in the search box at the top and click **Install** beside it.
- Its controls are in the viewport Sidebar (**N**) under the **Animation** tab. Turn on jiggle for the scene, then check **Jiggle Bone** on individual bones in Pose Mode.
- Keyframe the bones' rest position and rotation (**I**), or the simulation can droop.
- It switches itself off during rendering by design, so **bake** the jiggle before you render.

DevilArtemis's short demo, *How I Animate Jiggle Physics in Blender* ([YouTube](https://www.youtube.com/watch?v=9gj0mPNlyME), about 2.5 minutes), shows the workflow on a character whose collar follows through after the body moves, with no hand animation. The video calls the add-on "Jiggle Bones"; the extension's official name is Jiggle Physics. The workflow it recommends:
1. **Enable the jiggle add-on** and turn on jiggle for the bones that should follow through (a collar, hair, a tail, cloth). The video sets custom values or picks a preset.
2. **Check bone directions in Edit Mode first.** The video warns that bones pointing the wrong way strongly change how gravity acts on the jiggle, and that they should usually point **down**.
3. **Bake** the jiggle into the shot.
4. **Adjust on top with animation layers.** The video pairs the extension with **[Animation Layers](https://superhivemarket.com/products/animation-layers)**, a paid add-on by Tal Hershko on Superhive (formerly Blender Market). It lets you add layers over the baked motion to tweak the look, fix mistakes, or add extra animation without touching the bake.

---

## 12. Rendering

### 12.1 EEVEE versus Cycles
Blender has two main render engines, chosen in **Render Properties** > **Render Engine**:

| | **EEVEE** | **Cycles** |
|---|---|---|
| How it works | Real-time rasterization, like a game engine, with optional ray-traced effects | Path tracing: simulates light bouncing around the scene |
| Speed | Seconds per frame | Seconds to many minutes per frame, depending on samples and hardware |
| Looks | Very good, with some limits on reflections, refraction and soft indirect light | The most realistic, with physically accurate light |
| Best for | Stylized work, previews, animation on a budget, motion graphics | Product shots, realism, baking, final stills |

There's also **Workbench**, a simple engine for clay renders and modeling previews. Many people set up lighting in EEVEE and switch to Cycles for the final render, since both use the same materials.

### 12.2 Lighting basics
- **Three-point lighting** is a reliable starting point: a strong **key light** to one side, a softer **fill light** on the other to lift the shadows, and a **rim light** behind to outline the subject.
- **HDRI lighting** lights the whole scene from a 360-degree photo. In **World Properties**, plug an **Environment Texture** into the background color and load an HDRI, such as a free CC0 one from [Poly Haven](https://polyhaven.com/hdris).
- **Area lights** with a larger **Size** give softer shadows. Small lights give hard shadows.
- Lighting is often what separates a beginner render from a good one, so it's worth practicing on its own.

### 12.3 Render settings for slow PCs
If renders take forever or your PC struggles:
1. **Use the GPU** for Cycles if you can (Section 4.3).
2. **Lower Max Samples** in **Render Properties** > **Sampling** > **Render**, and raise the **Noise Threshold** a little (for example to `0.05`). Fewer samples render faster but noisier.
3. **Keep Denoise on.** The denoiser cleans up noise, so you can get away with far fewer samples. **OpenImageDenoise** works on any hardware; **OptiX** needs an NVIDIA GPU.
4. **Render smaller while testing:** in **Output Properties**, set the resolution percentage to 50%.
5. **Cut light bounces:** **Render Properties** > **Light Paths** > **Max Bounces**. Lower values are faster; glass and water need more.
6. **Use Simplify** (in **Render Properties**) to cap subdivision levels and texture sizes for the whole scene.
7. **Use EEVEE** where it looks good enough, and turn off its ray-tracing options if they slow you down.
8. **Render a region:** in camera view, press **Ctrl+B** and drag a box to render only that area while you test.

### 12.4 A retro CGI look
Not every render has to chase realism. Yopachi's essay on Animation:Master ([jump to 6:54](https://youtu.be/7IH484CC-DQ?t=414), and Section 2.5) argues that the 1990s look came from embracing limits, and suggests some tricks. In Blender, they translate roughly like this:

| The essay's trick | In Blender |
|---|---|
| Turn off anti-aliasing for sharp, jagged edges | In Cycles, lower **Render Properties** > **Film** > **Pixel Filter** > **Width** (lower is crisper) |
| Hard shadows, or none at all | Set a light's **Radius** (or a sun's **Angle**) to `0` for hard shadows, or turn its shadow off |
| Low resolution and a low frame rate | Lower the resolution and **Frame Rate** in **Output Properties**; a lower frame rate also hides edge shimmer |
| Limited color palettes, GIFs, dithering | Render PNG frames, then reduce the colors in an image editor such as GIMP (**Image** > **Mode** > **Indexed**, which offers dithering) and save as a GIF |
| Smooth, curvy shapes | Model with curves, the **Spin** tool and **Subdivision Surface** rather than low-poly blocks |

### 12.5 Saving long renders

For animations, render to a folder of **PNG** images rather than straight to a video file. If Blender crashes on frame 400, you keep the first 399 and can carry on from there. The [Batch Image and 3D Tools guide](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow) shows how to render from the command line without opening Blender's window, which uses less memory.

---

## 13. Exporting for Games

### 13.1 glTF and FBX
| Format | Notes |
|---|---|
| **glTF 2.0** (`.glb` or `.gltf`) | An open standard from the Khronos Group, sometimes called "the JPEG of 3D". Blender's exporter is built in (**File** > **Export** > **glTF 2.0**). **glTF Binary (.glb)** packs everything into one file; **glTF Separate** writes a `.gltf`, a `.bin` and the texture images. It carries meshes, PBR materials from the Principled BSDF, image textures, armatures, animations and shape keys. Godot recommends it, and it's the standard for the web. |
| **FBX** (`.fbx`) | A proprietary Autodesk format, long the default for Unity and Unreal. Blender exports it with **File** > **Export** > **FBX**. |
| **OBJ** (`.obj`) | Old and simple: static meshes and basic materials, no animation. Handy for swapping models between programs. |

Some engines, including Godot, can import `.blend` files directly, but exporting to glTF or FBX gives you more control.

### 13.2 Scale, units and orientation
- **Model at real size in meters** (Blender's default), and **apply scale** before export (Section 7.5). Most scale problems in engines come from unapplied scale.
- Blender uses **Z** as up; many engines use **Y** as up. The glTF exporter converts this for you by default (**+Y Up**), and the FBX exporter has **Forward** and **Up** settings.
- **Test early:** export a simple 1 m cube and a human-sized box before you build a whole level, and check they come out the right size in your engine.
- **Bake procedural materials** to image textures before exporting (Section 9.4). Engines don't understand Blender's shader nodes; the glTF exporter only reads a Principled BSDF with image textures.
- Use **Apply Modifiers** in the exporter so the engine gets the final shape.

### 13.3 Polygon budgets and LOD
There's no single correct polygon count: it depends on the platform (phone, console, PC or VR), the engine and how many copies are on screen. Some guidelines:
- **Spend polygons on the silhouette** and on what the player sees up close. Use normal maps for small surface detail.
- **Remove what's never seen,** such as the bottom of a building that sits on the ground.
- **Check counts** with **Viewport Overlays** > **Statistics**, which shows the vertices, faces and triangles in the scene or selection.
- **LOD (level of detail)** means swapping in simpler versions of a model as it gets further from the camera. You can make LODs in Blender with the **Decimate** modifier, and many engines can generate them automatically on import.
- **Textures count too.** A few well-used texture sets beat dozens of huge ones, and texture memory often matters more than polygons.

For engines, scope and shipping, see [Learn Game Development](https://github.com/ImmuneMoon/Learn-Game-Development), especially its sections on [art and assets](https://github.com/ImmuneMoon/Learn-Game-Development#3-art-and-assets) and on [performance](https://github.com/ImmuneMoon/Learn-Game-Development#4-how-games-handle-performance).

---

## 14. Exporting for 3D Printing

### 14.1 STL and 3MF
| Format | Notes |
|---|---|
| **STL** (`.stl`) | The universal printing format: just triangles, with no units, color or materials. Built into Blender: **File** > **Export** > **STL (.stl)**. Check **Selection Only** to export just the selected object. |
| **3MF** (`.3mf`) | A newer format that stores units, colors, multiple parts and print settings in one file. Modern slicers prefer it. Blender doesn't export 3MF by itself; the free **[3MF Import/Export](https://extensions.blender.org/add-ons/threemf-io/)** extension adds it. |

### 14.2 Units and size
STL files store plain numbers with no units, and slicers read them as **millimeters**. Blender's default unit is the meter, so a 2 m cube in Blender can arrive in your slicer as a 2 mm speck, or a model you meant to be 20 mm tall can come out far too big or small.

The simplest fix is to make one Blender unit equal one millimeter before you start:
1. Open **Properties** > **Scene** > **Units**.
2. Set **Unit Scale** to `0.001` and **Length** to **Millimeters**.
3. Model at real size (a 50 mm part is 50 mm in Blender), and export with the default settings.

Whatever you do, **check the size in your slicer** before printing. Every slicer shows the model's dimensions.

### 14.3 Watertight (manifold) meshes
A printable mesh must be **manifold** (also called **watertight** or **solid**): a closed surface with no holes, no loose edges or vertices, no faces stuck inside other faces, and every edge shared by exactly two faces. Slicers can sometimes repair small problems, but not reliably.
- In Edit Mode, **Select** > **Select All by Trait** > **Non Manifold** highlights the problem areas.
- Overlapping separate objects (a head pushed into a body) often print fine in modern slicers, but joining them with a **Boolean** **Union** gives a cleaner single mesh.
- Apply modifiers such as **Solidify**, **Mirror** and **Boolean** before checking, or enable **Apply Modifiers** on export.

### 14.4 Wall thickness
Walls that are too thin won't print or will snap. For a typical FDM (filament) printer with a 0.4 mm nozzle, two nozzle widths (0.8 mm) is about the thinnest wall that prints reliably. For walls that need to be sturdy, Formlabs suggests at least 1 mm, and a multiple of the nozzle width, such as 1.2 mm, prints better. Resin printers can manage thinner walls, but small, thin parts are fragile on any printer. Check your printer's and slicer's guidance.

### 14.5 The 3D Print Toolbox
The free **[3D Print Toolbox](https://extensions.blender.org/add-ons/print3d-toolbox/)** extension (it was bundled with Blender before 4.2, and is now on the Extensions site, updated in October 2026) does most of these checks for you:
1. Install it from **Edit** > **Preferences** > **Get Extensions** by searching for "3D Print Toolbox" and clicking **Install** beside it (Section 11.2 covers the online-access question Blender asks the first time). (The [Batch Image and 3D Tools guide](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow) covers installing extensions in detail.)
2. In the 3D Viewport, press **N** and open the **3D Print** tab.
3. Under **Analyze**, click **Check All**, or run single checks: **Solid** (manifold), **Intersections**, **Degenerate**, **Thickness**, **Overhang** and more. Set the minimum thickness and overhang angle next to each check.
4. In Edit Mode, click a result to select the faulty geometry.
5. Use **Clean Up** to make the mesh manifold, **Hollow** to make a shell with even walls (saves material, especially for resin), and **Calculate Volume** to estimate material use.
6. Export to STL from its **Export** panel or from **File** > **Export**.

### 14.6 Threads, fits and Geometry Nodes tools
Functional prints, such as boxes with screw lids, brackets and replacement parts, need parts that fit together. A few tools help:
- **Threads:** the free **[Bolt Factory](https://extensions.blender.org/add-ons/boltfactory/)** extension (Blender 4.2 or newer, GPL) adds **Add** > **Mesh** > **Bolt**, with options for the thread, head and bit, and a nut option in the same panel. New bolts start out small, so zoom in after adding one.
- **Clearance:** printed parts that should slide or screw together need a small gap between them. Modeling a hole the exact size of its bolt gives a part that won't fit. A gap of about 0.2 to 0.3 mm is a common starting point, but it depends on your printer, so print a small test piece with a few different gaps first, as [3D Printing: Getting Started](https://github.com/ImmuneMoon/3D-Printing-Getting-Started#102-designing-for-printing) describes.
- **Finding holes in a mesh by hand:** switch to Vertex or Edge select mode, then use **Select** > **Select All by Trait** > **Non Manifold**. That entry only works in those two modes. Fix each highlighted spot (fill the hole, or merge the overlapping vertices with **Mesh** > **Clean Up** > **Merge by Distance**), then check again.

**Node Dojo's printing tools.** In a short Facebook reel, Blender creator Node Dojo shows a set of drag-and-drop utilities built with **[Geometry Nodes](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html)**, Blender's node-based procedural system:
- A **threaded bolt** that you drop into the scene and use to cut a matching threaded hole in another part. The clearance is built in (about 0.3 mm, which he says suits his printer), and the parts stay editable.
- A **mesh tester** you drop onto a model to highlight the spots that aren't watertight, such as holes and overlapping vertices. You then repair just those spots, so the model is ready to print or to use in a Boolean operation, which fails on broken meshes too.

The collection is sold as **[NO3D Tools](https://nodedojo.gumroad.com/l/jqapdv)** (paid, built for Blender 5.x). It includes bolt, nut and threaded-insert generators, mesh repair, and Gridfinity storage bins. The free tools in this guide do the same basic jobs; tools like these save time if you print functional parts often.

For printers, slicers, materials, safety and calibration, see [3D Printing: Getting Started](https://github.com/ImmuneMoon/3D-Printing-Getting-Started), especially its sections on [slicers and file formats](https://github.com/ImmuneMoon/3D-Printing-Getting-Started#6-slicers-and-file-formats) and on [designing for printing](https://github.com/ImmuneMoon/3D-Printing-Getting-Started#102-designing-for-printing).

---

## 15. Free Learning Resources

All of these were active in November 2026.

### 15.1 Official Blender resources
- **[The Blender Manual](https://docs.blender.org/manual/en/latest/)**: the official reference for every tool, menu and setting, for each version. Its [Getting Started](https://docs.blender.org/manual/en/latest/getting_started/index.html) section is a good first read. Free.
- **[Blender on YouTube](https://www.youtube.com/@BlenderOfficial)**: the official channel. The [Blender Fundamentals 2.8](https://www.youtube.com/playlist?list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6) playlist is older but still covers the interface and core ideas well; some menus have moved since. The channel also has release overviews, the **Blender Today** show and Blender Conference talks.
- **[Blender Studio](https://studio.blender.org/)**: training courses, production files from Blender's open movies, and assets, from the team that develops Blender. It's a paid membership that helps fund Blender, though some lessons are free to watch.
- **[Blender Extensions](https://extensions.blender.org/)**: the official site for free add-ons and themes, also reachable from inside Blender.

### 15.2 Courses and channels

| Resource | What you get | Cost |
|---|---|---|
| **Blender Guru** (Andrew Price): [Beginner Blender Tutorial (2026)](https://www.youtube.com/watch?v=z-Xl9tGqH14) | The famous **donut tutorial**, remade for **Blender 5.0**: released in parts from late 2025, with the full 4-hour video published in January 2026. It takes you from the interface through modeling, texturing, UV unwrapping, scattering, lighting and rendering. Resources are on the [course page](https://www.blenderguru.com/posts/blender-donut-v5-tutorial). | Free (a paid follow-up course is promoted) |
| **[Grant Abbitt](https://www.youtube.com/@grabbitt)** | Calm, beginner-friendly modeling series, low-poly and game assets, and a current step-by-step character modeling series | Free videos; also sells courses |
| **[CG Boost](https://www.youtube.com/@CGBoost)** | Short tips and full tutorials, plus a [free beginner course](https://cgboost.com/courses/free-blender-beginners-course) (15 lessons, about 5 hours, building an apple still life) | Free course and videos; paid courses too |
| **[Ryan King Art](https://www.youtube.com/@RyanKingArt)** | Beginner tutorials, stylized art, and sculpting, including character anatomy | Free videos |
| **[CG Cookie](https://cgcookie.com/)** | Structured Blender courses and learning paths, updated for Blender 5.2 LTS, with a free **Blender Basics** course and a [YouTube channel](https://www.youtube.com/@cg_cookie) | Free account for Blender Basics; paid membership for the rest |

**How to use tutorials well:** follow one beginner series to the end, then make something similar but different **without** the video. That second step is where the learning sticks. [Learning How to Learn Programming](https://github.com/ImmuneMoon/Learning-How-to-Learn-Programming) explains this in detail, including how to get out of "tutorial hell"; its advice applies to 3D just as well.

### 15.3 Communities
- **[Blender Artists](https://blenderartists.org/)**: the long-running community forum, with critique and support boards.
- **[Blender Stack Exchange](https://blender.stackexchange.com/)**: questions and answers on specific problems. Search first; most beginner questions have been answered.
- Post your work-in-progress with the **#b3d** hashtag, which Blender itself recommends for finding current tutorials on social media.

---

## 16. Assets and Licenses

### 16.1 Where to find assets

| Site | What's there | Licenses |
|---|---|---|
| **[Poly Haven](https://polyhaven.com/)** | HDRIs, PBR textures and 3D models | All **CC0**. Use them for anything, including commercial work, without credit. |
| **[ambientCG](https://ambientcg.com/)** | PBR materials, HDRIs and models | All **CC0** |
| **[BlenderKit](https://www.blenderkit.com/)** | A huge library of models, materials, HDRIs, brushes and more, inside Blender through its add-on | Free assets and a paid **Full Plan**. Assets are **Royalty Free** (commercial use allowed, but you can't resell the asset itself) or **CC0**. |
| **[Sketchfab](https://sketchfab.com/)** | A huge library of models to view in the browser, some downloadable for free. Owned by Epic Games; paid models are now sold on Epic's **Fab** marketplace. | Each downloadable model shows its license on its page, often a **Creative Commons** license. Read it every time. |

### 16.2 What the common licenses mean
The **[Creative Commons](https://creativecommons.org/share-your-work/cclicenses/)** licenses are the most common for free assets:

| License | You can | You must |
|---|---|---|
| **[CC0](https://creativecommons.org/publicdomain/zero/1.0/)** (public domain dedication) | Use, change and sell, for any purpose | Nothing. Credit is appreciated, not required. |
| **[CC BY](https://creativecommons.org/licenses/by/4.0/)** (Attribution) | Use, change and sell, for any purpose | Credit the creator, link the license, and say if you changed it |
| **CC BY-SA** (ShareAlike) | Use, change and sell | Credit the creator, and share your changed version under the same license |
| **[CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/)** (NonCommercial) | Use and change for **non-commercial** purposes only | Credit the creator. No selling, and no use in paid products or client work. |
| **ND** (NoDerivatives) | Share the original as it is | Not share changed versions |

Some practical rules:
- **"Free to download" doesn't mean "free to use however you like."** Check the license, and keep a note of where each asset came from and its license, for example in a text file in your project folder.
- **For anything you might sell,** including games, prints and client work, stick to CC0, CC BY (with credit) or assets you've bought with a commercial license.
- **Fan art and brand designs** (characters, logos) can carry trademark and copyright restrictions no matter what license the uploader picked.
- The license of a **3D model** covers the model itself. Printing and selling physical copies of someone's design needs a license that allows commercial use.

---

## 17. Hardware

You don't need a powerful PC to learn. Blender's own requirements (November 2026) are:

| | Minimum | Recommended |
|---|---|---|
| **CPU** | 4 cores, 64-bit, with SSE4.2 | 8 cores |
| **RAM** | 8 GB | 32 GB |
| **Graphics** | 2 GB of video memory, with OpenGL 4.3 or Vulkan 1.3 support | 8 GB of video memory |
| **Operating system** | Windows 8.1 (64-bit), macOS 13 on Apple Silicon, or Linux with glibc 2.28 | Windows 11, a current macOS |

Supported graphics cards include NVIDIA GeForce 900 series and newer, AMD GCN 4th generation and newer, Intel Kaby Lake (7th-generation Core) graphics and newer, and Apple Silicon. Cycles GPU rendering needs a newer card (Section 4.3).

What actually makes the biggest difference:
- **A mouse with a clickable scroll wheel.** Blender is built around the middle mouse button. A basic three-button mouse is the single best upgrade for a laptop user, and it costs very little.
- **A full keyboard with a number pad** is handy for views, but **Emulate Numpad** and the **`** pie menu work without one.
- **GPU and video memory** matter most for rendering with Cycles and for heavy scenes. An NVIDIA RTX card is the smoothest option for Cycles today; recent AMD, Intel Arc and Apple Silicon also work.
- **RAM** matters for sculpting millions of polygons, simulations and big scenes. 16 GB is comfortable for learning; 32 GB or more helps for heavy work.
- **A graphics tablet** is optional (Section 8.5).
- **Storage:** an SSD makes Blender start and load files faster. Simulation caches and rendered frames can fill a drive quickly.

---

## 18. A Practice Project Ladder

Each step adds a skill. Don't rush: finishing a simple project teaches more than abandoning an ambitious one.

| # | Project | You'll practice |
|---|---|---|
| 1 | **The mug** (Section 6) | Navigation, Edit Mode, modifiers, materials, rendering |
| 2 | **The donut** ([Blender Guru](https://www.youtube.com/watch?v=z-Xl9tGqH14)) | A full pipeline: modeling, a little sculpting, UVs, texturing, scattering, lighting |
| 3 | **A low-poly scene**: a small island, a campfire or a room | Simple shapes, color palettes, composition, EEVEE |
| 4 | **A hard-surface prop**: a sci-fi crate, a radio or a game controller | Bevels, Booleans, support loops, Shade Auto Smooth, clean topology |
| 5 | **A printable object**: a phone stand, a cable clip or a name plate | Real-world units, manifold meshes, wall thickness, the 3D Print Toolbox, STL or 3MF export |
| 6 | **A sculpted bust or creature** | Sculpting brushes, Dyntopo or remeshing, silhouette and proportion |
| 7 | **A game-ready asset**: retopologize project 6 or make a game prop | Retopology, UVs, baking normal maps, PBR textures, glTF export, LODs |
| 8 | **A bouncing ball, then a simple walk cycle** | Keyframes, the Graph Editor, timing and spacing |
| 9 | **A rigged character**: a simple robot or mascot | Armatures, weight painting, posing, jiggle bones for secondary motion |
| 10 | **A portfolio piece**: a finished, lit scene or a turntable of your best model | Lighting, rendering, presentation |

When you have a few finished pieces, put them online. [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing) covers building a [portfolio site](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#3-your-portfolio-site-and-github-profile) and [freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#7-freelancing), and most of its advice carries over to 3D artists. Show fewer, better pieces, and include wireframes and texture sheets for game art.

---

## 19. Common Beginner Mistakes

| What you see | Why | What to do |
|---|---|---|
| **A shortcut does nothing, or the wrong thing** | The mouse is over a different area, or you're in the wrong mode | Hover over the area you mean, and check the mode drop-down at the top left. Use **F3** to search for the command. |
| **Bevels, Solidify or textures look stretched or uneven** | The object was scaled in Object Mode and the scale wasn't applied | **Ctrl+A** > **Scale** (Section 7.5) |
| **Dark or black patches, or faces that vanish in a game engine** | Flipped normals | Turn on **Face Orientation**, then **Shift+N** (**Recalculate Outside**) in Edit Mode |
| **Odd pinching or lumps on a smoothed model** | N-gons or poles on a curved surface, or edges too far apart | Rebuild that area with quads, and add support loops near sharp edges |
| **Edges won't select as a loop, or the mesh tears when moved** | Doubled vertices on top of each other | **Mesh** > **Clean Up** > **Merge by Distance** |
| **Blender freezes after adding a modifier** | Subdivision level, Array count or Remesh detail set far too high | Wait, or force quit and recover (**File** > **Recover** > **Auto Save**). To force quit on Windows, press **Ctrl+Shift+Esc** to open Task Manager, click **Blender** in the list, then **End task**. Raise levels one step at a time. |
| **The render is black or empty** | No light, no camera, or the object is hidden from renders | Check the Outliner's camera icons, add a light, and set the active camera |
| **Textures are pink after moving the file** | Blender can't find the image files | **File** > **External Data** > **Find Missing Files**, or **Pack Resources** to store images inside the `.blend` |
| **The model is the wrong size in the slicer or engine** | Unit mismatch (meters versus millimeters) or unapplied scale | Section 14.2 for printing, Section 13.2 for games. Always test with a simple cube. |
| **The slicer says the mesh has errors, or the print has gaps** | Non-manifold geometry or walls that are too thin | Run the 3D Print Toolbox's **Check All** (Section 14.5) |
| **The game model has no colors or textures** | Procedural materials that the engine can't read | Bake to image textures (Section 9.4) and export with glTF |
| **The tutorial's menus don't match yours** | It was made for an older version | Look for tutorials made for Blender 4.x or 5.x, use **F3** search, and check the manual for your version |
| **Lost work** | Not saving, or overwriting a file | Save often with **Ctrl+S**, and use **File** > **Save As** with a new number (`mug_02.blend`) at milestones. Blender keeps a `.blend1` backup of the previous save. |
| **Starting with a huge dream project** | Too many new skills at once | Follow the ladder in Section 18 and finish small things first |

---

## 20. Sources

**Videos**
- Yopachi, [The 90s CGI software that fell through the cracks.](https://www.youtube.com/watch?v=7IH484CC-DQ) (YouTube, May 2026)
- Mark G-hamm Artist, [Sculpting an alien spaceship](https://www.youtube.com/watch?v=_D8SwL1-DQU) (YouTube Short, March 2026)
- TheBeakedRook, [Modeling Nonsense](https://www.youtube.com/watch?v=ZMe6iDHKv5Y) (YouTube Short, March 2026)
- DevilArtemis, [How I Animate Jiggle Physics in Blender](https://www.youtube.com/watch?v=9gj0mPNlyME) (YouTube, February 2026)
- Node Dojo, a short Facebook reel on Geometry Nodes utilities for 3D printing

**Blender: downloads, releases and requirements**
- [Blender download page](https://www.blender.org/download/), [Long-Term Support releases](https://www.blender.org/download/lts/), [Blender 5.2 LTS release](https://www.blender.org/download/releases/5-2/) and [requirements](https://www.blender.org/download/requirements/)
- [Blender 5.3 release notes (in development)](https://developer.blender.org/docs/release_notes/5.3/) and [Blender 5.2 physics release notes](https://developer.blender.org/docs/release_notes/5.2/physics/)
- [Blender on Steam](https://store.steampowered.com/app/365670/Blender/) and [Blender on the Microsoft Store](https://apps.microsoft.com/detail/9PP3C07GTVRH)

**Blender Manual (5.2 LTS)**
- [Installing on Windows](https://docs.blender.org/manual/en/latest/getting_started/installing/windows.html) and [Installing from Steam](https://docs.blender.org/manual/en/latest/getting_started/installing/steam.html)
- [GPU rendering](https://docs.blender.org/manual/en/latest/render/cycles/gpu_rendering.html), [Cycles film settings](https://docs.blender.org/manual/en/latest/render/cycles/render_settings/film.html), [Cycles sampling](https://docs.blender.org/manual/en/latest/render/cycles/render_settings/sampling.html) and [baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html)
- [Input preferences](https://docs.blender.org/manual/en/latest/editors/preferences/input.html), [viewport navigation](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html) and [viewport overlays](https://docs.blender.org/manual/en/latest/editors/3dview/display/overlays.html)
- [Normals](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/normals.html), [object shading](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/shading.html), [Boolean modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/booleans.html), [UV unwrapping](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/uv.html) and [retopology](https://docs.blender.org/manual/en/latest/modeling/meshes/retopology.html)
- [Sculpt brushes](https://docs.blender.org/manual/en/latest/sculpt_paint/sculpting/brushes/index.html), [Dyntopo](https://docs.blender.org/manual/en/latest/sculpt_paint/sculpting/tool_settings/dyntopo.html) and [Remesh](https://docs.blender.org/manual/en/latest/sculpt_paint/sculpting/tool_settings/remesh.html)
- [Inserting keyframes](https://docs.blender.org/manual/en/latest/animation/keyframes/editing.html), [armature parenting](https://docs.blender.org/manual/en/latest/animation/armatures/skinning/parenting.html) and [physics](https://docs.blender.org/manual/en/latest/physics/index.html)
- [Scene units](https://docs.blender.org/manual/en/latest/scene_layout/scene/properties.html), [STL](https://docs.blender.org/manual/en/latest/files/import_export/stl.html), [glTF 2.0](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html) and [bundled add-ons](https://docs.blender.org/manual/en/latest/addons/index.html)

**Blender extensions and add-ons**
- [3D Print Toolbox](https://extensions.blender.org/add-ons/print3d-toolbox/) and its [source code](https://projects.blender.org/extensions/print3d_toolbox)
- [3MF Import/Export](https://extensions.blender.org/add-ons/threemf-io/)
- [Jiggle Physics](https://extensions.blender.org/add-ons/jiggle-physics/)
- [Animation Layers on Superhive](https://superhivemarket.com/products/animation-layers)
- [Bolt Factory](https://extensions.blender.org/add-ons/boltfactory/)
- [NO3D Tools by Node Dojo on Gumroad](https://nodedojo.gumroad.com/l/jqapdv)
- Manual: [Geometry Nodes](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html) and [Select All by Trait](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/all_by_trait.html)

**Other software**
- [ZBrush](https://www.maxon.net/en/zbrush) and [ZBrush for iPad](https://www.maxon.net/en/zbrush-for-ipad) (Maxon)
- [Maya](https://www.autodesk.com/products/maya/overview), [3ds Max](https://www.autodesk.com/products/3ds-max/overview), [Maya Indie](https://www.autodesk.com/campaigns/me-indie/maya-indie), [Autodesk education access](https://www.autodesk.com/education/edu-software/overview) and [3ds Max 2027 system requirements](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/System-requirements-for-Autodesk-3ds-Max-2027.html)
- [Fusion for personal use](https://www.autodesk.com/products/fusion-360/personal) (Autodesk)
- [Houdini Apprentice](https://www.sidefx.com/products/houdini-apprentice/), [Houdini editions](https://www.sidefx.com/products/compare/) and [Houdini Indie FAQ](https://www.sidefx.com/faq/indie-new/) (SideFX)
- [Plasticity](https://www.plasticity.xyz/), [FreeCAD](https://www.freecad.org/), [Tinkercad](https://www.tinkercad.com/) and its [export help](https://www.tinkercad.com/help/3d-editor/export-filetypes), [Nomad Sculpt](https://nomadsculpt.com/)
- [Animation:Master on Wikipedia](https://en.wikipedia.org/wiki/Animation:Master) and [Hash, Inc.](https://www.hash.com/)
- [Utah teapot on Wikipedia](https://en.wikipedia.org/wiki/Utah_teapot); Macworld on [Alien Song and Animation:Master](https://www.macworld.com/article/159765/buzzalien.html); Animated Views [interview with Victor Navone](https://animatedviews.com/2008/wall-e-victor-navone-on-wall-e-and-cars-toon/); AFI listing for [The Tin Woodman of Oz](https://watch.afi.com/movie/the-tin-woodman-of-oz)
- [Material Maker](https://www.materialmaker.org/), its [source code](https://github.com/RodZill4/material-maker) and [itch.io page](https://rodzilla.itch.io/material-maker); [ArmorPaint](https://armorpaint.org/)

**Learning resources**
- [Blender tutorials page](https://www.blender.org/support/tutorials/), [Blender Studio](https://studio.blender.org/) and [Blender on YouTube](https://www.youtube.com/@BlenderOfficial)
- [Blender Guru donut tutorial page](https://www.blenderguru.com/posts/blender-donut-v5-tutorial)
- [CG Boost free beginner course](https://cgboost.com/courses/free-blender-beginners-course) and [CG Cookie](https://cgcookie.com/)

**Assets, licenses and printing**
- [Poly Haven license](https://polyhaven.com/license), [ambientCG](https://ambientcg.com/), [BlenderKit](https://www.blenderkit.com/) and [Sketchfab](https://sketchfab.com/)
- [Creative Commons licenses](https://creativecommons.org/share-your-work/cclicenses/)
- [glTF (Khronos Group)](https://www.khronos.org/gltf/) and [3MF Consortium](https://3mf.io/)
- [Formlabs: minimum wall thickness for 3D printing](https://formlabs.com/blog/minimum-wall-thickness-3d-printing/)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
