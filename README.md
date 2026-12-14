# 润泽说 道可道之詞林正韻

清戈載《詞林正韻》的通释读本。**依十九部，一部一課**：导读三（詞林正韻：詞韻之為物／十九部與詩韻一百六韻／四聲相承與入聲五部）＋卷上平聲十四部＋卷下入聲五部，凡 22 課。每课六段：篇題、所訓、條例、讀法、圖說、斷語；配图一（纸本）／图二（义理 SVG）／田字格。

- 底本：`book/src/clz/clz_01.txt`–`clz_19.txt`（由《佩文詩韻》一百六韻字表按十九部併合，简转繁、未校勘）
- 站点：<https://q1z2q3-debug.github.io/daokedao-cilinzhengyun/>
- 体例：见 `book/體例.md`（半韻之归、入聲目缺略均已明示）
- 许可：正文 CC BY-NC-SA 4.0；`scripts/` MIT

## 重建

```bash
python3 scripts/fig/scene.py && python3 scripts/fig/fig2.py && python3 scripts/fig/grid.py
python3 scripts/build_site.py && python3 scripts/mkfont.py
```
