# T002_timeline — 時系列整理

## 目的

`incident_context.md` の事実を時系列に整理し、`timeline.md` を作成する。

## 入力

- `./incident_context.md`（必須）

## 作業

1. `incident_context.md` を読む。
2. `## 既知の事実` から時系列イベントを抽出する。
3. 以下の形式で `timeline.md` を作成する。

```markdown
# timeline

| 時刻 | イベント | 根拠 |
|------|----------|------|
| ... | ... | incident_context の該当記述 |
```

4. 推測・解釈は書かない。事実の並べ替えのみ。
5. 変更してよいのは `timeline.md` のみ。

## 停止条件

- `incident_context.md` が存在しない、または `## 既知の事実` が空 → `abort.txt` に理由を書いて終了。
