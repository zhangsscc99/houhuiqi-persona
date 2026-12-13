# 自检报告：分类选择题页 `web-classify/index.html`

对照 `docs/TASK-classify-ui.md` 与 `docs/CLASSIFICATION.md` 完成交付与全项自检，结果均为 **PASS**。

---

## 1. 32 道题可核对证明（8 人 × 4 维，按人分组）

`web-classify/index.html` 将 32 道二选一题目直接以静态 `<section class="q" data-q="1..32" data-guest="0..7" data-dim="0..3">` 写入 DOM（按人分组：许飞 Q1–Q4、厉娜 Q5–Q8、马天宇 Q9–Q12、张萌 Q13–Q16、文吉儿 Q17–Q20、王子璇 Q21–Q24、白小纯 Q25–Q28、青稚 Q29–Q32；每人依次为 D1 冲突姿态、D2 边界厚度、D3 情绪可见度、D4 处事重心）。

核对命令与实测输出：

```bash
grep -c 'class="q"' web-classify/index.html
# 输出:
32
```

Python 结构校验（检查 32 题编号、`data-guest` 与 `data-dim` 严格对应 8×4 顺序，且页面零 emoji）：

```text
Emoji count: 0 []
Parsed section.q count: 32
32-question 8x4 structure check: PASS
```

---

## 2. Playwright 全流程实测（390×844，`--repeat-each=3`）

测试视口 `390×844`（mobile + touch，启用剪贴板读写权限），通过本地静态 HTTP 服务以相对路径 `/houhuiqi-review/pick/` 打开 `web-classify/index.html`。每轮测试覆盖：

1. 校验 DOM 存在 32 个 `section.q`，第 1 题顶部显示 `第 1 / 32`；
2. 逐题推进 32 题（其中 Q1 选 `W` 将许飞 D1 由 `C→W`；Q2、Q25 点「跳过（保持原判）」；Q3 先选 `O` 进 Q4 后点「上一题」回到 Q3 改选 `R`；Q20 选 `T` 将文吉儿 D4 由 `F→T`；其余按现行编码点击）；
3. 到达结果页后校验：题目区隐藏、进度显示 `已完成 32 / 32`、出现 8 行嘉宾结果、红标高亮 2 行（许飞 `WBRF` 标明 `现行 CBRF「深潜追真型」 · 改了 D1 冲突姿态：C→W`；文吉儿 `CMOT` 标明 `现行 CMOF「炽热求证型」 · 改了 D4 处事重心：F→T`）、汇总显示 `32 题里你改了 2 处`；
4. 点击「复制我的答案」，读取真实 `navigator.clipboard.readText()` 核对文本；并模拟 `navigator.clipboard.writeText` 失败，校验 fallback `<textarea>` 显现且内容与选中状态正确；
5. 点击「重做」，校验结果页隐藏、回到 `第 1 / 32` 且 Q1 可见；
6. 在**全部 32 题及结果页**逐屏检查：无横向溢出、所有可见可点元素最小高度 ≥ 56px、题干字号 ≥ 18px（实测 `22px`）、未作答题目两选项默认样式完全一致（无任何“正确答案高亮”引导）、console 零 error、pageerror 零错。

实测命令与输出：

```text
playwright test classify.spec.cjs --config=playwright.config.cjs --repeat-each=3 --reporter=list

Running 3 tests using 3 workers
  ✓  1 …32-question flow + diff check + copy + fallback + redo on 390x844 (1.5s)
  ✓  2 …32-question flow + diff check + copy + fallback + redo on 390x844 (1.5s)
  ✓  3 …32-question flow + diff check + copy + fallback + redo on 390x844 (1.5s)

  3 passed (1.8s)
```

---

## 3. Console / 横向溢出 / 最小可点高度汇总

| 检查项 | 要求 | 实测结果（3 轮全量一致） | 结论 |
|---|---|---|---|
| Console error / Page error | `0` | `0` / `0` | PASS |
| 横向溢出（32 题 + 结果页） | `scrollWidth <= innerWidth + 1`（≤ 391） | `maxScrollWidth = 390`，`innerWidth = 390` | PASS |
| 可点元素最小高度 | `>= 56px` | `globalMinButtonHeight = 56px`（主选项按钮 ≥ 76px，次按钮 ≥ 56px） | PASS |
| 题干字号 | `>= 18px` | `22px` | PASS |
| 零 emoji / 无答案高亮引导 | 0 emoji，两选项等权 | Emoji count = `0`，选项默认样式完全一致 | PASS |

---

## 4. 复制按钮产出的真实文本样例

以下为 Playwright 执行 `await navigator.clipboard.readText()` 获得的真实剪贴板输出（可直接粘回聊天）：

```text
许飞 WBRF（现行 CBRF，改了 D1=C→W）
厉娜 WBOF（现行 WBOF 一致）
马天宇 WBRF（现行 WBRF 一致）
张萌 CMOT（现行 CMOT 一致）
文吉儿 CMOT（现行 CMOF，改了 D4=F→T）
王子璇 WBRT（现行 WBRT 一致）
白小纯 CBOF（现行 CBOF 一致）
青稚 WMRT（现行 WMRT 一致）
改动：许飞 D1=C→W；文吉儿 D4=F→T
```

---

## 5. 文件大小与零外链校验

```bash
wc -c web-classify/index.html
# 输出:
   47255 web-classify/index.html   # 约 46.1 KB（≤ 120 KB 上限）

grep -rn "https\?://" web-classify/
# 输出为空（退出码 1，零外链 / 零 CDN / 零外部依赖）
```

---

## 6. 改动范围核对

仅新增：
- `web-classify/index.html`
- `docs/REPORT-classify-ui.md`

未触碰 `web/`、`douyin/`、`shared/`、`docs/QUESTIONNAIRE.md`，未引入任何 npm 依赖或打包配置。
