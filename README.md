# Photo Retouch

A small photo retouching project in Python and OpenCV. Click a blemish on a face photo and the program covers it with the skin colour around it.

Built in October 2021 by a team of four for the PSIT (Problem Solving in Information Technology) course. My part was the image processing, shared with one teammate.

## What it does

| Script | What it does |
| :--- | :--- |
| [`main_files/main.py`](main_files/main.py) | Opens a photo. Each left click covers the spot under the cursor, and the result is saved as `Image.jpg`. |
| [`main_files/beautiful.py`](main_files/beautiful.py) | Finds faces with dlib and draws a box and 68 landmarks (jaw, eyebrows, eyes, nose, mouth) on each one. |

## How the retouch works

```mermaid
flowchart LR
    A[Click a spot] --> B[Read 4 pixels just outside the circle:<br/>up, down, left, right]
    B --> C[Average blue, green and red]
    C --> D[Fill the circle with that colour]
```

The four pixels sit one pixel outside the chosen radius, so the fill colour comes from the skin next to the spot and not from the spot itself.

## Run it

```bash
git clone --depth 1 https://github.com/professorkong/Project_PSIT.git
cd Project_PSIT/main_files
pip install opencv-python numpy dlib
```

`dlib` is only needed for `beautiful.py`. If it fails to build, `pip install dlib-bin` installs a ready-made version.

Run the scripts from inside `main_files`, because the image paths are relative.

**Retouch a photo**

```bash
python main.py
```

1. Type the brush radius in pixels, for example `8`, and press Enter.
2. Click the spots to cover in the **After** window.
3. Press any key to save `Image.jpg` and close.

To use another photo, change the path in the first `cv2.imread` line.

**Show face landmarks**

```bash
python beautiful.py
```

## Folders

| Path | Contents |
| :--- | :--- |
| `main_files/` | The two scripts, sample images and the dlib landmark model |
| `archive/` | Image sets kept with the project. The scripts do not use them. |
| `PhotoRetouch.pptx` | Project slides (Thai) |

## Known limits

- Clicking too close to the right or bottom edge stops the program, because it reads pixels outside the photo.
- Each spot is filled with one flat colour, so large circles look painted. Blending the edge or using `cv2.inpaint` would look more natural.
- There is no undo.
