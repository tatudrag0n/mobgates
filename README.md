# モブゲート | MOB GATES

広告でよく見る「兵士をゲートに通して増やして大軍とぶつかる」系の3Dブラウザゲーム。

- 大砲をドラッグ（または←→キー）で左右に動かすと、兵士が自動で湧いて進軍する
- ゲート：×N（通った兵士が増える）／+N（先頭が通ると増援）／−N（罠、通った兵士がやられる）
- ×99ゲートの前には赤軍の護衛がいる
- 奥の赤軍（96人）を全滅させれば制圧

兵士と大砲の3Dモデルは Blender でモデリングし glTF 化、Three.js（InstancedMesh）で描画している。

Live: https://mobgates.mct-official.com/
公開方法: GitHub (tatudrag0n/mobgates) → `python3 ~/workspace/deploy-mobgates.py`（Cloudflare Workers 静的配信）
