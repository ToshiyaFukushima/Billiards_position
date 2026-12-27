# ビリヤード配置エディタ

9フィート台のボール配置エディタ。単体HTML（`index.html`）で動作し、外部依存はない。

- 公開URL: https://billiards-position.vercel.app
- 手球＋1〜15番のボールを台へ追加・移動し、台の外へ引くとラックへ戻る（9〜15番は実物のストライプ意匠）
- グリッド吸着（精度はダイヤ単位で変更可）
- 矢印キーで選択中のボールを移動、Deleteでラックへ戻す
- ホーム画面に追加すると専用アイコン・短縮名「配置エディタ」でアプリのように開ける（standalone表示）。Service Workerでオフラインでも開け、新しい版があると更新通知が出る
- ライト／ダーク両対応（Apple Human Interface Guidelines寄りのUI）
