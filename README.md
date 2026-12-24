# QuatHarbor | 回転キーの符号と許可した段差の確認票

[配布ZIPをダウンロード](./QuatHarbor-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 計算と比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

四元数の回転キー q と −q は同じ姿勢を表します。しかし4成分を線形補間する場合、符号の組合せによって途中の向きが変わります。QuatHarborは、指定したキーの時間と回転姿勢を保ち、固定符号・共有符号グループ・内積余裕を守る符号反転を選びます。明示的に許した区間だけ、連続補間が両立しなければCONSTANT（次のキーまで保持する段差）を候補にします。

## 見本

- 2トラックの共通反転（配布ZIP内: `examples/paired/review.pdf`） · Blender見本（配布ZIP内: `examples/paired/animation.blend`）：Midの共通符号グループ1箇所反転。正規化内積−0.6/−0.8が+0.6/+0.8に。キー姿勢は維持し、全区間LINEAR。
- 始終同じグループの一回転（配布ZIP内: `examples/loop_hold/review.html`）：始点と終点の符号変数を共有したままでは、3区間すべてを正内積にできず保留。
- 明示許可した段差版（配布ZIP内: `examples/loop_cut/review.pdf`） · Blender見本（配布ZIP内: `examples/loop_cut/animation.blend`）：最後の区間のみCONSTANT。これは元の連続動作を保持する修正ではありません。
- 終点の符号グループを分離（配布ZIP内: `examples/loop_split/review.pdf`） · Blender見本（配布ZIP内: `examples/loop_split/animation.blend`）：終点の符号だけ反転し、全LINEAR。始終は同じ回転姿勢でも四元数成分は異なります。
- 内積0で保留（配布ZIP内: `examples/orthogonal/review.html`）：物理姿勢差180°に相当し、指定余裕を満たす符号はありません。

Blender実評価による姿勢比較図（配布ZIP内: `examples/loop-comparison/loop-review.pdf`） では段差版のF21→F26が同じ姿勢、F31で変化。分離版はF26でも回転しています。図は実アプリで評価した世界ローカルX方向の作図で、レンダー画像ではありません。Blender見本ではタイムラインをスクラブして非対称の矢印小物で確認できます。

## 自分のデータで使う

Python 3.10以上・標準ライブラリ。Windowsは python3 を py -3 に置換可能。
```sh
python3 quatharbor.py examples/paired.json my_review
```
未作成フォルダにplan.json、レビューHTML/SVGを生成。0は制約内で成功、2は保留、1は入力/出力エラー。見本PDFはレビューSVGから作成。成功したplan.jsonから別の合成Blender見本を作るには：
```sh
blender -b --threads 2 --python-exit-code 8 --python tests/blender_check.py -- make examples/paired.json examples/paired/plan.json new-animation.blend
```

入力例（配布ZIP内: `examples/paired.json`） をコピーして編集。
- min_cos：正規化内積の下限を正の有理数 [分子,分母]、1以下、分母1000以下。
- groups：1〜14個。id（英字で始まる英数字/下線24字、FIXEDは予約）、weight（反転重み1〜100）、locked（真なら元符号を維持）。同じグループを参照するキーは同じ反転ビットを持ちます。
- tracks：1〜8本。2〜16個のkeys（厳密に増加する整数frame 0〜1000、qはwxyz順の非零整数4成分±100、group参照）。qは回転方向として扱い、実キー出力では単位化します。
- edges：隣接キー間に1個ずつ continuous（必ず正内積条件）、cut_ok（条件が満たせないとき段差を許可）。

単位四元数同士の内積が下限以上の区間をLINEAR、明示許可されていて条件不成立の区間をCONSTANT。段差数、反転グループ重み、反転グループ数、入力順符号列で最適化。候補外で不可は保留します。

## 範囲と注意

キーの姿勢と時間は維持しますが、元の中間姿勢・速度・曲線や演出意図の維持とは異なります。LINEARは4成分を線形補間して回転として単位化するモデルで、SLERPの一定角速度、ベジェ曲線、任意の軌道・物理補間を保証しません。CONSTANTは明示許可区間を変化させます。始終符号を分離した例も、循環アニメーションの外挿を作成/保証するものではありません。既存.blend、カスタムFカーブ、骨リグを読込変更しません。Blender4.3.2で実Fカーブ、時刻キー、4分点・中間時点の回転行列と保存再読込を検証。GPUレンダリング、一般の実ゲーム、音楽・音声は未検証・未生成。
