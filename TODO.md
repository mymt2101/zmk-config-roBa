# TODO

保留中のタスク。

## Vim 向けに Esc を押しやすくする

- 現状 Esc は Q+W のコンボのみ。Vim では `qw`(レジスタ w へのマクロ記録)と衝突して Esc に化ける恐れがあり、コンボ判定待ちで `w` などの確定もわずかに遅れる。A+S(Tab)も `as` の早打ちで誤爆しうる。
- 案:
  - 左手親指の Ctrl をタップ Esc / ホールド Ctrl にする(定番)
  - Vim 側で `inoremap jk <Esc>` 等を設定する
  - コンボの `timeout-ms` を短くする / `require-prior-idle-ms` を付ける(runtime combos で焼き直し無しに試せる)

## 打鍵中にトラックボールに触れてカーソルが動く

- 打鍵中に親指がボールに触れてカーソルが動く。クリックは MOUSE 層でしかできないので実害は小さい。
- 案: ボールを MOUSE / SCROLL 層でのみ有効にする。焼き直し不要で試せる:
  `roba trackball set active-layers 192`(bit6=MOUSE, bit7=SCROLL)。戻すときは `roba trackball reset`。
  CLI 名・引数は `--help` で要確認。
