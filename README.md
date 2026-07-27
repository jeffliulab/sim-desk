<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/Language-English-2f81f7?style=flat-square" alt="English"></a>
<a href="README_zh.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-e67e22?style=flat-square" alt="简体中文"></a>

</div>

# sim-desk — a standalone world for ANIMA

A virtual desk, a pen, and a canvas you can draw on. It is a **separately running program**
standing in for "the real world": it has its own state, its own picture, and its own interface
for a person to use (switch between pen and eraser to draw, and reset). ANIMA — the brain —
never touches its internals. It observes and operates it across a **standard MCP interface**,
exactly as it would the real world.

It declares **three tools**: `move_pen` (move the pen to a point), `draw` (fill the rectangle
x1, x2, y1, y2 black) and `erase` (clear a rectangle back to blank).

## What it offers (a world is a standard MCP server)

Every world is an **MCP server** mounted at `/mcp`, speaking three kinds of primitive. On
ANIMA's side, changing the URL is all it takes to connect to a different one — which is also
the path to sim2sim and to real hardware.

```
# brain ↔ world (standard MCP, mounted at /mcp)
Tools      tools/list · tools/call             ->  declare and invoke capabilities
                                                   (name + description + JSON Schema + kind)
Resources  resources/read anima://observation  ->  perception (state + image; here
                                                   state = {"pen":[x,y], "drawn":N})
Prompts    prompts/get "guidance"              ->  the world's guidance (how to deal with me)

# out-of-band plain HTTP (never on the brain ↔ world channel)
POST /reset       ->  the world resets itself (used by the human UI below)
GET  /stream      ->  live picture (MJPEG; a camera or MuJoCo works the same way)
GET  /awi-events  ->  live AWI traffic (SSE — who is calling my interface)
GET  /awi-stats   ->  call statistics
GET  /            ->  the world's own human UI (live picture + AWI status bar + terminal)
GET  /health      ->  {ok:true}  # lightweight liveness for ANIMA's online/offline dot;
                                 # deliberately not counted as AWI traffic, or it would flood
```

## Files

- `world.py` — `DeskWorld`: the world itself (pen position, canvas state, the step function for
  each of the three tools, observe, reset).
- `render.py` — renders desk, canvas (the blacked-in cells) and pen to a PNG with Pillow.
- `server.py` — FastAPI: exposes the world over the interfaces above and hosts the human UI.
- `web/index.html` — the single page for people. Three tools along the bottom: pen and eraser
  **drag out a rectangular selection** (with a dashed outline) to fill or clear; move drags the
  pen. Plus a reset button.

## Running it

```bash
pip install -e .            # or: pip install fastapi uvicorn pillow pydantic
uvicorn server:app --port 8100
```

Then:

- Open `http://localhost:8100` — the world's own interface. Pick pen or eraser and drag out a
  selection to draw or clear, pick move and drag to move the pen, or press reset.
- ANIMA (anima-zero) connects to this world at `http://localhost:8100` to observe and operate
  it.

Try proving to yourself that the world is genuinely independent: draw a few marks by hand in
this interface, and ANIMA's next perception will show the picture has changed — the world runs
on its own, and the brain is only an observer.
