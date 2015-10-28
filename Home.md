# 設計メモ
## エッジの作成順序
- ノードは一般的なやり方通りに、モデル > ビューの順で作る
- エッジはjsPlumbの都合に合わせて、ビュー > モデルの順で作る。
 - jsPlumb上にエッジを作ったあとに、jsPlumbの`connection`イベントを契機にモデル上のエッジを作成する。
 - 削除も同様に、jsPlumb上のエッジを消した後に、`connectionDetached`イベントを契機にモデル上のエッジを削除する。
 - これによって、D&Dによるエッジの作成削除と同じロジックが使える

## グラフ以外のビュー
- pgp, table, mappings はモデルに変更があるたびに表示を更新
- tableは[ractive](http://www.ractivejs.org/)を使って変更を検知して、モデルに通知

# その他
- [User Acceptance Test](User-Acceptance-Test)