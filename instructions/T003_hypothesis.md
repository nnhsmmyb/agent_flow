# T003_hypothesis — 原因仮説

## 目的

タイムラインの事実に基づき、原因仮説を `hypothesis.md` にまとめる。

## 入力

- `./incident_context.md`（必須）
- `./timeline.md`（必須）

## 作業

1. `incident_context.md` と `timeline.md` を読む。
2. 以下の形式で `hypothesis.md` を作成する。

```markdown
# hypothesis

## 仮説一覧

| ID | 仮説 | 根拠（timeline のイベント） | 信頼度 |
|----|------|-------------------------------|--------|
| H1 | ... | 時刻 + イベント | 高/中/低 |

## 除外した仮説
（検討したが事実と矛盾するため除外したもの。あれば）
```

3. 各仮説には必ず timeline の事実を根拠として引用すること。
4. 根拠のない仮説は書かない。
5. 即時対応の要否を判定し、`result.json` に書く。
   - 信頼度「高」または「中」の仮説があり、即時対応が妥当 → `{"status":"action_required"}`
   - 上記に該当しない（監視・継続観察で足りる）→ `{"status":"monitor_only"}`
6. 変更してよいのは `hypothesis.md` と `result.json` のみ。

## 停止条件

- `timeline.md` が存在しない、またはイベントが空 → `abort.txt` に理由を書いて終了。
