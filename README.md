# 🧊 cub3D — Ray-Caster (42 Lausanne, 125% with bonus)

> A compact Wolfenstein-like ray-casting engine built with **MiniLibX**.  
> Co-created by **Bei** and **Eva (42 Lausanne)** — project scored **125%** including bonuses.

---

![alt text](<Screenshot 2025-09-18 at 22.54.46.png>)


## 🔎 About the project
`cub3D` parses a `.cub` configuration (textures, colors, map), validates the map, and renders a 3D scene using a classic **DDA/step ray-casting** loop with textured walls and fisheye correction.  
Controls: **W/A/S/D** to move, **←/→** to rotate, **Esc** to quit.

---

## 🧩 Architecture at a glance

.cub file
│
├─ parse specs: NO/SO/WE/EA (xpm), F/C (RGB)
├─ parse map: grid of '1' walls, '0' space, N/S/E/W spawn
└─ validate: borders, single player, DFS closure
│
▼
[init MiniLibX + textures]
│
▼
┌───────────────────────────────┐
│ per-frame render loop │
│ for x in [0..SCREEN_W): │
│ cast ray @ angle(x) │
│ sample texture by hit side │
│ draw wall slice │
│ paint ceil/floor │
└───────────────────────────────┘


## 🧠 Ray-casting details (project-specific)
- **FOV & sweep**: per column angle = `player.fc + offset` (see `render.c`)
- **Hit resolution**: separate **vertical/horizontal** intercept tracing (`vertical_angle`, `horizontal_angle`)
- **Fisheye correction**: multiply distance by `cos(Δangle)` (column from screen center)
- **Texturing**: NSEW face picks texture; `tex_x` from wall fractional hit coordinate; `tex_y` from slice progress
- **Map safety**: border checks + **DFS algo checking closure**; single spawn enforced
- **Performance**: tight inner loop, direct MLX buffer writes (`addr[IMG]`)


![alt text](image.png)


---

## 🗂 .cub format (example: `maps/map.cub`)
NO texture/north.xpm
SO texture/south.xpm
WE texture/west.xpm
EA texture/east.xpm

F 30,30,100
C 230,180,50

1111111
1N00001
1000001
1111111

yaml
Copy code

---

## ⚙️ Build & run (macOS, MiniLibX)
```bash
# clone
git clone https://github.com/whatevacreates/cub3d.git
cd cub3d
cd bonus

# build (also builds libft and minilibx)
make

# run
./cub3D maps/map.cub
Makefile links OpenGL and AppKit frameworks (macOS). For Linux, adjust MiniLibX + linker flags accordingly.

🎮 Controls
W/A/S/D — move

← / → — rotate

Esc — exit

✅ Quick tests
Basic:

bash
Copy code
./cub3D maps/map.cub                         # happy path
Textures present / missing:

bash
Copy code
sed 's/^NO .*/NO texture/sprite2.xpm/' maps/map.cub | ./cub3D -  # stdin or temp
Map closure & single spawn:

bash
Copy code
# break border -> should error and exit cleanly
awk 'NR==10{sub("1","0")}1' maps/map.cub | ./cub3D -
# duplicate player -> should error
awk '{gsub("0","N&", $0); print; exit}1' maps/map.cub | ./cub3D -
RGB parsing:

bash
Copy code
# invalid RGB (out of range / malformed) -> should error
( printf "F 256,0,0\nC 0,0,0\n"; tail -n +3 maps/map.cub ) | ./cub3D -
Performance sanity:

bash
Copy code
# larger map slice test (expect stable FPS, no leaks/crash)
./cub3D maps/map.cub
🧪 What makes our version “cool”
Solid map validator: DFS closure + consistent border checks prevents out-of-bounds ray steps.

Clean fisheye fix: cosine-based correction per column (kept tight for perf).

Texture side-aware sampling: consistent tex_x flip on S/W faces to avoid shearing.

Deterministic input handling: simple, responsive WASD/arrow pipeline.

Memory discipline: central alloc tracking + single end_game frees all paths.

🛠 Dependencies
MiniLibX, OpenGL, AppKit (macOS)

libft (included)

📦 Project structure (high level)
css
Copy code
cub3d/
├── Makefile
├── cub3d.h
├── maps/
├── minilibx/
├── libft/
└── src/
    ├── parsing/
    ├── render/
    └── utils/


👥 Authors
Bei — 42 Lausanne

Eva — 42 Lausanne

