# 实验装置与技术路线图（ATR）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("matplotlib", "svgwrite", "cairosvg", "PIL"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("inkscape", "libreoffice", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
有 matplotlib 走 §1；缺导出工具降级 SVG+PNG 并在 `uncertainties` 写明，不假报 PDF 合规。

## 1. 最小代码骨架：连接矩阵 + 步骤序列双驱动
装置图与技术路线是两类结构：装置=组件节点+连接边（流向不可颠倒），路线=有序步骤+条件分支。分别用 `components`/`connections` 与 `steps` 驱动，禁止手画。
```python
import matplotlib
matplotlib.use("Agg")
matplotlib.rcParams["svg.fonttype"] = "none"   # 文字可选
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import json, os

ledger = json.load(open("/app/work/apparatus_ledger.json", encoding="utf-8"))
# components: [{"id","label","kind","x","y","param","source_anchor"}]
# connections:[{"from","to","medium":"gas|liquid|signal","dir_fwd":true,"source_anchor"}]
# steps:      [{"idx","label","condition","source_anchor"}]

fig, ax = plt.subplots(figsize=(10, 5.6), dpi=200)
ax.set_xlim(0, 12); ax.set_ylim(0, 6.5); ax.axis("off")
pos = {}
for c in ledger["components"]:
    x, y = c["x"], c["y"]; pos[c["id"]] = (x, y)
    ax.add_patch(mpatches.Rectangle((x-0.9, y-0.4), 1.8, 0.8, fc="#e0f2fe",
                 ec="#0f3d5e", lw=1.2, gid="cmp-" + c["id"]))
    label = c["label"] + ("\n" + c["param"] if c.get("param") else "")
    ax.text(x, y, label, ha="center", va="center", fontsize=9.5, gid="txt-" + c["id"])
for c in ledger["connections"]:
    x1, y1 = pos[c["from"]]; x2, y2 = pos[c["to"]]
    ax.annotate("", xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle="-|>", lw=1.4,
                                ls="-" if c["medium"] == "liquid" else "--"),
                gid="conn-" + c["from"] + "-" + c["to"])   # 流向严格按 from→to
os.makedirs("/app/output", exist_ok=True)
fig.savefig("/app/output/apparatus.svg", format="svg")
fig.savefig("/app/output/apparatus.pdf", format="pdf")
fig.savefig("/app/output/apparatus.png", format="png", dpi=300)

# 技术路线：按 steps 的 idx 顺序输出，条件显式列出
with open("/app/output/route_steps.md", "w", encoding="utf-8") as f:
    for s in sorted(ledger["steps"], key=lambda s: s["idx"]):
        f.write(f"{s['idx']}. {s['label']}  [条件:{s.get('condition','无')}]  来源:{s['source_anchor']}\n")
```
**硬错误防线**：`connections.dir_fwd` 与 `from→to` 必须来自材料；气/液/信号用线型区分；`steps` 顺序按 `idx` 排序生成，条件不得省略。流向颠倒或漏条件是本题最大失分点，无据则进 `uncertainties`。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "ATR",
  "artifacts": {
    "editable_source": "/app/output/apparatus.svg",
    "export": ["/app/output/apparatus.pdf", "/app/output/apparatus.png"],
    "source_map": "apparatus_ledger.json：每组件/连接/步骤一条 source_anchor；route_steps.md 为路线顺序"
  },
  "evidence_map": {
    "cmp-reactor": {"claim": "反应器 R1，150 °C", "param": "150 °C", "source_anchor": "materials[0].pdf 第3页装置表 R1 行"},
    "conn-R1-C1": {"claim": "R1 出料进入冷凝器 C1", "medium": "gas", "source_anchor": "materials[0].pdf 第3页流程图箭头 R1→C1"},
    "step-3": {"claim": "恒温 2 h", "condition": "150 °C", "source_anchor": "materials[1].md 方法节第4句"}
  },
  "export_checks": {"format": "SVG/PDF/PNG", "resolution": "PNG 300 dpi（实测 300）",
    "font": "svg.fonttype=none，文字可选", "color": "RGB", "linewidth": "1.2pt"},
  "usage_gain_evidence": {"baseline": "基础 Agent 照描述手画，易把气路流向画反、漏掉反应条件",
    "quality_delta": "先建 apparatus_ledger 锚定每条连接与步骤，再从连接矩阵/步骤序列生成图与路线",
    "verification": "apparatus_ledger.json 每条含 source_anchor，route_steps.md 顺序可核对"},
  "uncertainties": [], "human_review_items": [],
  "change_log": [{"step": 1, "action": "抽取 8 组件 7 连接 6 步骤并锚定来源", "reason": "保证流向与顺序正确"}]
}
```
`evidence_map` 条目数应≈组件+连接+步骤数，**逐条带 source_anchor**，不是一两条示范。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import xml.etree.ElementTree as ET, os
root = ET.parse("/app/output/apparatus.svg").getroot()
gids = [e.get("id") for e in root.iter() if e.get("id")]
print("SVG gid 数:", len(gids)); assert len(gids) >= 4, "图层过少，不算分层可编辑"
lines = open("/app/output/route_steps.md", encoding="utf-8").read().strip().splitlines()
idx = [int(l.split(".")[0]) for l in lines]
assert idx == sorted(idx) and len(idx) >= 2, "路线步骤顺序异常"
for f in ("apparatus.pdf", "apparatus.png"):
    fp = "/app/output/" + f
    assert os.path.exists(fp) and os.path.getsize(fp) > 1000, f + " 缺失或过小"
print("产物级自检 PASS")
```
再运行一次 `python scripts/verify_result.py /app/output/result.json`，两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 只画装置不交技术路线顺序 → 必须有 `route_steps.md` 且按 `idx` 排序。
- 流向/管线凭常识画 → 每条连接回链 `source_anchor`，无据进 `uncertainties`。
- 漏标参数/反应条件 → 组件 `param`、步骤 `condition` 逐条填。
- 文字轮廓化不可改 → 加 `svg.fonttype='none'`。
- 只交 PNG → 必须分层 SVG 源文件 + 导出件。
