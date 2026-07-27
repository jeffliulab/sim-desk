<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/Language-English-2f81f7?style=flat-square" alt="English"></a>
<a href="README_zh.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-e67e22?style=flat-square" alt="简体中文"></a>

</div>

# sim-desk —— ANIMA 的一个独立「世界」

一张虚拟桌面 + 一支笔 + 一块可涂画的画布。它是一个**单独运行的程序**,模拟「真实世界」:有自己的状态、
自己的画面、还有一个给人用的界面(可切换「笔/橡皮」作画、复位)。ANIMA(大脑)不碰它的内部,只隔着
**标准 MCP 接口**去观测它、操作它——就像看真实世界一样。

它对外声明 **3 个工具**:`move_pen`(把笔移到某点)、`draw`(把某矩形区域 x1,x2,y1,y2 涂黑)、
`erase`(把某矩形区域擦回空白)。

## 它对外提供什么(世界 = 一个标准 MCP server)

任何「世界」都是一个挂在 `/mcp` 的 **MCP server**,用三类原语说话,ANIMA 那边换个 URL 就能接
(这也是 sim2sim / 上真机的路径):

```
# 脑↔世界(标准 MCP,挂在 /mcp)
Tools      tools/list · tools/call        ->  能力声明与调用(名字 + 描述 + JSON Schema 参数 + kind)
Resources  resources/read anima://observation  ->  感知(state + 画面;本世界 state={"pen":[x,y],"drawn":N})
Prompts    prompts/get "guidance"         ->  世界说明书(教大脑怎么跟我打交道)

# 带外普通 HTTP(不进脑↔世界通道)
POST /reset       ->  世界自己复位(给下面的人类 UI 用)
GET  /stream      ->  实时画面(MJPEG;摄像头 / MuJoCo 以后同理)
GET  /awi-events  ->  AWI 实时流量(SSE,谁在调我的接口)
GET  /awi-stats   ->  调用统计
GET  /            ->  世界自己的人类 UI(实时画面 + AWI 状态条 + terminal)
GET  /health      ->  {ok:true}  # 轻量在线探活(给 ANIMA 判断在线/离线;故意不记入 AWI 流量,免得刷屏)
```

## 文件

- `world.py` —— `DeskWorld`:世界本体(笔位置 + 画布状态、3 个工具的 step、observe、reset)。
- `render.py` —— 用 Pillow 把桌面 + 画布(涂黑的格子)+ 笔渲染成 PNG。
- `server.py` —— FastAPI,把世界通过上面那套 HTTP 接口暴露出去 + 托管人类 UI。
- `web/index.html` —— 给人用的单页:下方切换「笔 / 橡皮 / 移动」三个工具——笔、橡皮**拖出一个矩形选区**(带虚线框)
  涂黑 / 擦除;移动拖动 = 移笔;另有「复位」。

## 怎么跑

```bash
pip install -e .            # 或 pip install fastapi uvicorn pillow pydantic
uvicorn server:app --port 8100
```

然后:
- 打开 `http://localhost:8100` —— 世界自己的界面,选「笔/橡皮」拖出选区作画/擦除、选「移动」拖动移笔、点「复位」。
- ANIMA(anima-zero)通过 `http://localhost:8100` 连这个世界来观测和操作它。

试一下「世界是独立的」:在这个界面里手动画几笔,ANIMA 那边下一次 perceive 就会看到画面变了——
证明世界自己独立运行,大脑只是个观测者。
