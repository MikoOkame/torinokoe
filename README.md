# 鳥の声（Tori no Koe）

鳥の鳴き声を耳コピして作るツール。声の線を描くと、その形どおりに鳴る。作った声は WAV や JSON に書き出せる。

## ファイル

| 場所 | 中身 |
| :- | :- |
| `index.html` | 今の版（v2）。公開用。YouTube を埋め込んで、元の鳴き声を聞きながら耳コピできる |
| `versions/torinokoe_v1.html` | 前の版（v1）。YouTube の埋め込みが無い。Claude の Artifact でも動く |
| `docs/handoff.md` | 作りの説明と、まだ入っていない機能（次に手を入れる人向け） |

## 作った声の置き場

このリポジトリは道具だけ。作った声（JSON）は `MikoOkame/birds`（非公開）の `voice/` にまとめてある（2027-01-02。前はここの `voices/` に五つあった）。

ツールの「Save」で書き出した JSON を「Load」で読み込むと、続きから直せる。
