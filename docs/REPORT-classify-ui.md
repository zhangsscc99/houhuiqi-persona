# 自检报告：分类答题页 v3 `web-classify/index.html`

对照 `docs/TASK-classify-ui-v3.md`、`docs/CLASSIFICATION.md`、`docs/USER-ACCOUNT.md` 与 `docs/DOSSIER-8.md` 完成 v3 改版与全项自检，结果均为 **PASS**。

---

## 1. 32 题可核对证明（8 人 × 4 维，按维度分组）

`web-classify/index.html` 将 32 道题目以静态 `<section class="q" data-q="1..32" data-guest="0..7" data-dim="0..3">` 写入 DOM，严格按维度分为 4 组，每组依次覆盖 8 位嘉宾（许飞、厉娜、马天宇、张萌、文吉儿、王子璇、白小纯、青稚）：

- **第 1 组（Q01–Q08，`data-dim="0"`，D1）**：闹矛盾怎么应对（`C` / `W`）
- **第 2 组（Q09–Q16，`data-dim="1"`，D2）**：朋友之间分多清（`B` / `M`）
- **第 3 组（Q17–Q24，`data-dim="2"`，D3）**：情绪藏不藏得住（`O` / `R`）
- **第 4 组（Q25–Q32，`data-dim="3"`，D4）**：遇事更看重什么（`T` / `F`）

每题结构均为：`【嘉宾名】` → 一句含 `「」` 的节目真实言行事实句 → `你觉得这说明她/他更偏向哪种？` → 两个性格解释选项按钮 + 固定第三个按钮 `说不准（用原判）`。顶部一行说明固定展示：`每题都摆一句节目里的话，你只判断这句说明她/他更在意哪个`。

核对命令与输出：

```bash
grep -c 'class="q"' web-classify/index.html
# 输出:
32
```

---

## 2. 事实句与选项最长字数、禁术语及零 Emoji 测量

使用 Python 解析全部 32 个 `<section class="q">` 的 `.q-fact` 与 `.opt-btn`，同时核对汉字数、总字符数、`「」` 引号、分组顺序、禁用术语（`维度 / 边界 / 取向 / 锚定 / 务实`）与 Emoji 数量：

```bash
python3 -c '
import re
html = open("web-classify/index.html", encoding="utf-8").read()
banned = ["维度", "边界", "取向", "锚定", "务实"]
print("Banned jargon counts:", {w: len(re.findall(w, html)) for w in banned})
emoji_re = re.compile("[\U0001F300-\U0001FAFF\U00002600-\U000027BF\U0000FE00-\U0000FE0F\U0001F1E6-\U0001F1FF]")
print("Emoji count:", len(emoji_re.findall(html)))
sections = re.findall(r"<section class=\"q\"[^>]*data-q=\"(\d+)\"[^>]*data-guest=\"(\d+)\"[^>]*data-dim=\"(\d+)\"[^>]*>(.*?)</section>", html, re.S)
hanzi_re = re.compile(r"[\u4e00-\u9fff]")
max_fh = max_fc = (0, None, "")
max_oh = max_oc = (0, None, "")
for idx, (q, g, d, body) in enumerate(sections):
    assert int(q) == idx + 1 and int(d) == idx // 8 and int(g) == idx % 8
    fact = re.search(r"<p class=\"q-fact\">(.*?)</p>", body).group(1)
    assert "「" in fact and "」" in fact
    fh, fc = len(hanzi_re.findall(fact)), len(fact)
    if fh > max_fh[0]: max_fh = (fh, int(q), fact)
    if fc > max_fc[0]: max_fc = (fc, int(q), fact)
    for pole, txt in re.findall(r"<button[^>]*class=\"opt-btn\"[^>]*data-choice=\"([A-Z])\"[^>]*>(.*?)</button>", body):
        oh, oc = len(hanzi_re.findall(txt)), len(txt)
        if oh > max_oh[0]: max_oh = (oh, f"Q{q}-{pole}", txt)
        if oc > max_oc[0]: max_oc = (oc, f"Q{q}-{pole}", txt)
print("Section count:", len(sections))
print(f"Max fact Hanzi: {max_fh[0]} (Q{max_fh[1]}: {max_fh[2]})")
print(f"Max fact total chars: {max_fc[0]} (Q{max_fc[1]}: {max_fc[2]})")
print(f"Max option Hanzi: {max_oh[0]} ({max_oh[1]}: {max_oh[2]})")
print(f"Max option total chars: {max_oc[0]} ({max_oc[1]}: {max_oc[2]})")
'
```

实测输出：

```text
Banned jargon counts: {'维度': 0, '边界': 0, '取向': 0, '锚定': 0, '务实': 0}
Emoji count: 0
Section count: 32
Max fact Hanzi: 25 (Q26: 谈起当年雪藏七年，她直言「恨过非常久，不会原谅也不会理解」。)
Max fact total chars: 31 (Q30: 当 6 天领队，她账本清清楚楚，交接留下「1100 元结余」。)
Max option Hanzi: 13 (Q27-T: 更看重外人眼里的体面和成绩)
Max option total chars: 13 (Q2-W: 不爱纠缠对质，心里有数就退)
```

- 事实句最长 **25 汉字 / 31 字符**（严格 ≤ 32 汉字上限，且 32 条均含 `「」`）
- 选项最长 **13 汉字 / 13 字符**（严格 ≤ 14 汉字上限）
- 禁用术语命中 **0**，Emoji 命中 **0**

---

## 3. 32 条事实句出处对照表

每位嘉宾 4 题对应 4 件互不重复的节目实事，全部可追溯至 `docs/USER-ACCOUNT.md` 或 `docs/DOSSIER-8.md`：

| 题号 | 嘉宾 | 组/维 | 事实句 | 出处文件与段落 |
|---|---|---|---|---|
| Q01 | 许飞 | D1 | 被疑告密，她当面追问：「你总得告诉我，我到底告了什么密。」 | `docs/USER-ACCOUNT.md` §第一组；`docs/DOSSIER-8.md` §一（处理方式） |
| Q02 | 厉娜 | D1 | 面对许飞追问告密源头，她不对峙，只回「答案在你我心中」。 | `docs/USER-ACCOUNT.md` §第一组；`docs/DOSSIER-8.md` §二（处理方式） |
| Q03 | 马天宇 | D1 | 听完气话他直接「拉黑」，后来道歉也「绕开她找她老公」。 | `docs/USER-ACCOUNT.md` §第二组；`docs/DOSSIER-8.md` §三（矛盾） |
| Q04 | 张萌 | D1 | 她最恨被叫「老板娘」，当面质问「为什么不跟我说」。 | `docs/USER-ACCOUNT.md` §第二组；`docs/DOSSIER-8.md` §四（矛盾）、§九-2、§十 |
| Q05 | 文吉儿 | D1 | 心结压了八年，她在节目里「拿出三笔转账记录」当面对质。 | `docs/DOSSIER-8.md` §五（矛盾）、§十、§十一 |
| Q06 | 王子璇 | D1 | 被当面追问三万元，她先说「记不清收过」，看到记录落了泪。 | `docs/DOSSIER-8.md` §五（矛盾）、§六（处理方式） |
| Q07 | 白小纯 | D1 | 见到青稚，他直接当面质问：「你怎么能说我人品不好呢。」 | `docs/USER-ACCOUNT.md` §关键词；`docs/DOSSIER-8.md` §七（处理方式）、§十 |
| Q08 | 青稚 | D1 | 觉得白小纯训练松了、劝不动，他绕开本人「找教练打报告」。 | `docs/USER-ACCOUNT.md` §第四组；`docs/DOSSIER-8.md` §八（处理方式） |
| Q09 | 许飞 | D2 | 记着旧事，她说：「和你没有关系，这是在说我美好的记忆。」 | `docs/DOSSIER-8.md` §一（记忆/表达风格）、§十 |
| Q10 | 厉娜 | D2 | 被问以后还来往吗，她回：「会，但是不会成为朋友。」 | `docs/DOSSIER-8.md` §二（收尾表态）、§十 |
| Q11 | 马天宇 | D2 | 被问交友，他说「一段关系没必要捆绑」，密友一栏填了 0。 | `docs/DOSSIER-8.md` §三（近期采访）、§十、§十一 |
| Q12 | 张萌 | D2 | 断联近十年，她「每到一个城市都给他带马克杯」，攒了一排。 | `docs/DOSSIER-8.md` §四（处理方式）、§十、§十一 |
| Q13 | 文吉儿 | D2 | 做朋友时「日常消费她出八成、对方出两成」，以为朋友不谈钱。 | `docs/USER-ACCOUNT.md` §第三组 |
| Q14 | 王子璇 | D2 | 当场退完三万元，她干脆表态：「我不想做朋友了。」 | `docs/DOSSIER-8.md` §五（矛盾）、§六（处理方式）、§十 |
| Q15 | 白小纯 | D2 | 被问电竞对自己意味着什么，他很直白地回答：「赚钱。」 | `docs/DOSSIER-8.md` §七（处理方式）、§十 |
| Q16 | 青稚 | D2 | 被问电竞意义他答「一切」，六件旅途心愿五件想和搭档一起。 | `docs/DOSSIER-8.md` §八（矛盾与处理方式）、§十 |
| Q17 | 许飞 | D3 | 厉娜情绪爆掉后，她只说「冷静一点」，自己去河边坐着消化。 | `docs/DOSSIER-8.md` §一（处理方式） |
| Q18 | 厉娜 | D3 | 台上听见《那年夏天》她当场泪目，跳舞时「主动张开手」邀许飞。 | `docs/DOSSIER-8.md` §十一（厉娜） |
| Q19 | 马天宇 | D3 | 谈起录节目起争执，他说「前面忍了很长一段，旁人看不见」。 | `docs/DOSSIER-8.md` §三（处理方式）、§十一 |
| Q20 | 张萌 | D3 | 邀戏被拒，她脱口就说气话：「以后我的工作你都别来。」 | `docs/USER-ACCOUNT.md` §第二组；`docs/DOSSIER-8.md` §四、§十 |
| Q21 | 文吉儿 | D3 | 出院时她直接喊话：「我出院了，来个人接我。」 | `docs/DOSSIER-8.md` §五（处理方式） |
| Q22 | 王子璇 | D3 | 面对争议她说：「虚荣心是真的，但那不是全部的我。」 | `docs/DOSSIER-8.md` §六（处理方式）、§十 |
| Q23 | 白小纯 | D3 | 狠话环节刚放完重话，他转头又补了一句「早点休息」。 | `docs/DOSSIER-8.md` §七（处理方式）、§十 |
| Q24 | 青稚 | D3 | 平时谦和，直到听人说队友吐槽「被青稚压力」，才裹毯痛哭。 | `docs/DOSSIER-8.md` §十、§十一（青稚） |
| Q25 | 许飞 | D4 | 被问关系能不能修复，她直接回答「0 或 100%」。 | `docs/DOSSIER-8.md` §十（许飞） |
| Q26 | 厉娜 | D4 | 谈起当年雪藏七年，她直言「恨过非常久，不会原谅也不会理解」。 | `docs/DOSSIER-8.md` §一（矛盾）、§二（收尾表态）、§十 |
| Q27 | 马天宇 | D4 | 被称退居二线是反面教材，他回：「人生的选择是不一样的。」 | `docs/DOSSIER-8.md` §三（处理方式）、§十 |
| Q28 | 张萌 | D4 | 带冷战的两人去「买 4 块钱柠檬水」，没讲道理就破了冰。 | `docs/DOSSIER-8.md` §十一（张萌） |
| Q29 | 文吉儿 | D4 | 对方问价她随口说「别人给三四万」，事后却心里难受记了八年。 | `docs/USER-ACCOUNT.md` §第三组；`docs/DOSSIER-8.md` §五、§十 |
| Q30 | 王子璇 | D4 | 当 6 天领队，她账本清清楚楚，交接留下「1100 元结余」。 | `docs/DOSSIER-8.md` §六（处理方式）、§十、§十一 |
| Q31 | 白小纯 | D4 | 听说对方说他人品不行后，他离队断联两年，直言「恨比爱长久」。 | `docs/USER-ACCOUNT.md` §第四组；`docs/DOSSIER-8.md` §七（矛盾）、§十 |
| Q32 | 青稚 | D4 | 节目里确认传话失真，他「当场主动道歉、拥抱」修补关系。 | `docs/DOSSIER-8.md` §八（处理方式）、§十 |

---

## 4. Playwright 390×844 两遍全流程实测（`--repeat-each=3`）

测试视口 `390×844`（mobile + touch，启用剪贴板读写权限），在单次用例内完整跑完两遍并重复 3 轮：

1. **第一遍（全程只点「说不准（用原判）」）**：连续 32 题只点第三个按钮 → 结果页正常出现 8 行嘉宾编码（与 `CLASSIFICATION.md` 完全一致：`CBRF / WBOF / WBRF / CMOT / CMOF / WBRT / CBOF / WMRT`）、红标 diff 为 0 行、汇总显示 `共改了 0 处` → 点击「复制我的答案」读取真实剪贴板校验 → 点击「重做」回到 `第 1 / 32`。
2. **第二遍（全程点第一个选项）**：逐题点击首项（并在 Q2 验证「上一题」回退到 Q1 再推进）→ 结果页出现 8 行 `CBOT`、8 行全部标红并写明各自改动的 `D1..D4` 与原→新字母、汇总显示 `共改了 16 处`、重合提示可见 → 读取真实剪贴板校验 → 模拟剪贴板拒绝写入验证 fallback `<textarea>` 显现且内容一致 → 点击「重做」正常复位。
3. **逐屏度量断言**：全部 32 题 × 2 遍 + 两遍结果页检查无横向溢出、最小可点高度 ≥ 56px、未答题目两选项样式完全一致、console 零 error、pageerror 零错。

实测命令与输出：

```text
playwright test classify.spec.cjs --config=playwright.config.cjs --repeat-each=3 --reporter=list

Running 3 tests using 3 workers
  ✓  1 … 32-question dual pass (all unsure + all first option) on 390x844 (2.6s)
  ✓  2 … 32-question dual pass (all unsure + all first option) on 390x844 (2.6s)
  ✓  3 … 32-question dual pass (all unsure + all first option) on 390x844 (2.5s)

  3 passed (2.9s)
```

---

## 5. Console / 横向溢出 / 最小可点高度汇总

| 检查项 | 要求 | 实测结果（3 轮 × 两遍全量一致） | 结论 |
|---|---|---|---|
| Console error / Page error | `0` | `0` / `0` | PASS |
| 横向溢出（32 题 + 结果页） | `scrollWidth <= innerWidth + 1`（≤ 391） | `maxScrollWidth = 390`，`innerWidth = 390` | PASS |
| 最小可点按钮高度 | `>= 56px` | `globalMinBtnHeight = 56px`（主选项 ≥ 64px，说不准 ≥ 58px，上一题/重做 = 56px） | PASS |
| 事实句字号 | 深色大字 | `20px`（选项 `19px`） | PASS |
| 零术语 / 零 Emoji / 等权选项 | 禁用词 0、Emoji 0、两选项同样式 | 禁用词 0、Emoji 0、两选项默认样式完全一致 | PASS |

---

## 6. 复制按钮产出的真实文本样例

以下均为 Playwright 执行 `await navigator.clipboard.readText()` 获得的真实剪贴板内容：

### 样例 A：全点「说不准（用原判）」

```text
许飞 CBRF（现行 CBRF 一致）
厉娜 WBOF（现行 WBOF 一致）
马天宇 WBRF（现行 WBRF 一致）
张萌 CMOT（现行 CMOT 一致）
文吉儿 CMOF（现行 CMOF 一致）
王子璇 WBRT（现行 WBRT 一致）
白小纯 CBOF（现行 CBOF 一致）
青稚 WMRT（现行 WMRT 一致）
共改了 0 处（32 题全部与现行一致）
```

### 样例 B：全点第一项

```text
许飞 CBOT（现行 CBRF，改了 D3=R→O、D4=F→T）
厉娜 CBOT（现行 WBOF，改了 D1=W→C、D4=F→T）
马天宇 CBOT（现行 WBRF，改了 D1=W→C、D3=R→O、D4=F→T）
张萌 CBOT（现行 CMOT，改了 D2=M→B）
文吉儿 CBOT（现行 CMOF，改了 D2=M→B、D4=F→T）
王子璇 CBOT（现行 WBRT，改了 D1=W→C、D3=R→O）
白小纯 CBOT（现行 CBOF，改了 D4=F→T）
青稚 CBOT（现行 WMRT，改了 D1=W→C、D2=M→B、D3=R→O）
共改了 16 处：许飞 D3=R→O、D4=F→T；厉娜 D1=W→C、D4=F→T；马天宇 D1=W→C、D3=R→O、D4=F→T；张萌 D2=M→B；文吉儿 D2=M→B、D4=F→T；王子璇 D1=W→C、D3=R→O；白小纯 D4=F→T；青稚 D1=W→C、D2=M→B、D3=R→O
```

---

## 7. 文件大小与零外链校验

```bash
wc -c web-classify/index.html
# 输出:
   50088 web-classify/index.html   # 约 48.91 KB（≤ 140 KB 上限）

grep -rn "https\?://" web-classify/
# 输出为空（退出码 1，零外链 / 零 CDN / 零外部依赖）
```

---

## 8. 改动范围核对

仅修改：
- `web-classify/index.html`
- `docs/REPORT-classify-ui.md`

未触碰 `douyin/` 及其他目录或无关文档，未在仓库内引入任何 npm 依赖或测试临时文件。
