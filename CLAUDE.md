# このリポジトリで作業するClaudeへ

区画貫通選定アプリ(GitHub Pagesで公開しているアプリ。区画貫通のスリーブ・開口と処理方法(認定工法)の選定)です。持ち主はタイチ。
2026-12-06に「配管区画選定」(tree4384/conduit)の区画貫通選定を分けて作りました。画面のつくりは配管選定アプリ・電圧降下アプリとそろえます。
クラウドの保存先は users/<id>/kukaku、スマホの保存先は kk-sites-v1。はじめて開いたとき(保存がないとき)だけ、配管区画選定(conduit)のデータから貫通の入っている現場を引き継ぎます(元は消さない)。APPM は FIXM="k" で固定。

## アプリを更新したら、Googleドライブにバックアップする
タイチの希望で、アプリを更新して main に push したら、そのたびに Googleドライブ「電気 › アプリ」へ zip でバックアップします。
ドライブへの保存はバックアップページ(Claudeのアーティファクト)が行います。ページを開くと、まだの分を自動でドライブに保存し、同じアプリの古いzipをゴミ箱に移します。

- バックアップページ: https://claude.ai/artifact/Rzjzq7G4T7dycu5ozNWEAi
- このリポジトリの key: `kukaku` / アプリ名: `区画貫通選定アプリ`
- 4つのアプリ: tree4384/vd-calc(電圧降下アプリ)・tree4384/conduit(配管選定アプリ)・tree4384/kukaku(区画貫通選定アプリ)・tree4384/photo-ledger(施工写真台帳)
- ArtifactData(file_path渡し)が使えないセッションでは、Google Drive の create_file に base64Content を「sha256:<ハッシュ>:<zipの絶対パス>」のファイル参照で渡して「電気/アプリ」フォルダへ直接上げる(中身は書き写さない)。そのあと同じアプリの古いzipはゴミ箱へ。

手順(push したあと):
1. 下のスクリプトで zip を作り、ページのデータ置き場に入れる JSON を作る(REPO_DIR はこのリポジトリのパス)。
2. ArtifactData ツールの action "batch" で、url にバックアップページのURLを入れ、writes に
   中身 `{op:"set", collection:"backup_parts", doc_id:"<id>-<番号>", file_path:"<out>/<id>-<番号>.json"}` を全部、
   最後に目録 `{op:"set", collection:"backups", doc_id:"<id>", file_path:"<out>/<id>.json"}` を入れて書き込む。
   中身は必ず file_path で渡す(書き写さない)。id は「key-更新番号の先頭7文字」。
3. Artifact ツールの action "open" でバックアップページを開く。タイチの画面でページが動いて、ドライブに保存される。
4. 少し待って ArtifactData の list で collection "saved" にその id が入ったか確かめる。入っていなければ、ページを開いてもらうよう一言伝える。

zip の中身を書き写して Googleドライブに直接アップロードしないこと(1文字でも間違えると壊れたファイルが黙って保存されるため)。

```bash
set -e; KEY=kukaku; APP=区画貫通選定アプリ; REPO_DIR=${REPO_DIR:-$(git rev-parse --show-toplevel)}  # このリポジトリの中で実行する(場所は環境で /home/claude/… や /home/user/… に変わる)
W=$(mktemp -d); SHA=$(git -C $REPO_DIR rev-parse HEAD)
WHEN=$(TZ=Asia/Tokyo git -C $REPO_DIR log -1 --date=format-local:'%Y-%m-%d_%H%M' --format=%cd); MSG=$(git -C $REPO_DIR log -1 --format=%s)
git -C $REPO_DIR archive --format=zip -9 --prefix=$KEY/ -o $W/b.zip HEAD
python3 - "$W" "$KEY" "tree4384/$KEY" "$APP" "$SHA" "$WHEN" "$MSG" <<'PY'
import base64,hashlib,json,os,sys,time
w,key,repo,app,sha,when,msg=sys.argv[1:]
z=open(w+'/b.zip','rb').read(); b=base64.b64encode(z).decode()
bid=key+'-'+sha[:7]; os.makedirs(w+'/out',exist_ok=True)
parts=[b[i:i+150000] for i in range(0,len(b),150000)]
for k,p in enumerate(parts): json.dump({'data':p},open(f'{w}/out/{bid}-{k}.json','w'))
meta={'repo':repo,'app':app,'sha':sha,'date':when,'msg':msg,'size':len(z),'md5':hashlib.md5(z).hexdigest(),'name':f'{app}_{when}_{sha[:7]}.zip','parts':len(parts),'created':int(time.time()*1000)}
json.dump(meta,open(f'{w}/out/{bid}.json','w'),ensure_ascii=False)
print(bid,len(parts),w+'/out')
PY
```

## 見た目(デザイン層)
- index.html の </head> の直前にある `<style id="ds">` が4つのアプリ共通の見た目(iPhoneの設定アプリ風: グレーの背景・白いカード・塗りの入力欄・白いつまみの切り替え・すりガラスの下のバー)。それより上のCSSの色や形を上書きしている。
- 4つのアプリで中身をそろえる。違うのはアクセント色だけ(このアプリは #b23a1c(ダーク #ff8a6a))。電圧降下=青、配管選定=緑、区画貫通選定=赤茶、写真台帳=オレンジ(アイコンの色に合わせた)。
- デザイン層には、ボタンのマーク(id ごとに --bi、文字の左)、条件・補正・比較管種・備考のマーク(歯車・つまみ・管・えんぴつ)、目立たない「たたむ/閉じる」(.secx はうすい小さな文字だけ)、閉じている条件ボタン(.optc)はうすい文字、入っていない必須欄の赤(.need / .needm「ここを入力してください」)も入っている。
- タイチの方針(2026-12-06): 直すときは、4つのアプリ(電圧降下・配管選定・区画貫通選定・施工写真台帳)で同じようなところがあれば、基本的に全部に同じ直しを入れる。ボタンなどの文言は短く(「〜する」は付けない。例: 複製する→コピー、削除する→削除)。
- 2026-12-07 ボタンの文言を短くした(計算する→計算、PDFを保存→PDF、Excelで保存→Excel、DXFで保存→DXF、拡大して見る→拡大、データを書き出す→書き出し、写真台帳を作成→台帳作成、この工事をリセット→リセット など)。このメモの古い文言(「計算する」など)は今の短い文言に読みかえる。
- タイチの方針: 画面はむだに縦に長くしない(ボタンを縦に1つずつ並べない、ラベルは要らなければ欄の中に小さく、「たたむ」は条件・補正・備考の行の右端など)。
- 欄の名前は欄の中に小さく出す(.f の label を欄の中へ。件名の表 .pjcard は除く)。計算書の PDF・Excel・DXF・拡大(.pvbtns)は横1列。カードの「…」メニューはやめ、「複製」「削除」を上下の小さいボタンで常に出す(削除は2回押し)。横スワイプで最後のカードの先(.rcadd)まで行くと自動で追加(swipeAdd)。
- 色を変えるときは上の :root の変数ではなく、`<style id="ds">` の変数を直す。どれかのアプリで直したら、ほかの3つも同じように直す。

## 選択画面(ホイール)
- ホイールは1行42px(WIH)・7行分の高さで、まん中の上下に3つずつ見える。ぼかし・傾きはなし(重くなるため。タイチの希望でぼかしもいらない)。まん中の項目だけ太字・色付き(pkWLook は変わった2つだけ書きかえる)。
- ケーブル・電線管の選択画面(pkOpen)は、iPhoneの日付の選び方のような「指で回すホイール」(PKW=true、pkWPrep・pkWRender など。電圧降下アプリと同じしくみ)。種類・サイズ・本数を左から横に3列並べて1画面で回し、まん中の帯に来たものが選ばれる。「決定」で確定(pkDone)。
- 左の列を回して止めると、右の列の中身をその種類のサイズに作り直し、次の列に色(.cur)を付ける。種類「その他」はサイズが「－」になり、決定で手入力の欄へ。
- PKW=false にすると前の段ごとの選択画面(pkRender)に戻る。

## 必須の欄
- 「計算する」を押したとき、入っていない必須の欄(needCheck。電圧降下は負荷・こう長・電圧、配管・区画貫通はケーブル/貫通物と本数)を赤くして「ここを入力してください」を出し、そこまで画面を動かす。入れたら消える。

## そのほか
- アプリを更新したら sw.js の CACHE の番号を1つ上げる(iPhoneのホーム画面アプリに新しい版を届けるため)。

## 入力欄へ勝手に進まない(2026-12-10)
- タイチの希望で、選択画面で選んだあと・欄を追加したあと・備考を開いたあとに、入力欄へ自動で進んでキーボードを出すのはやめた(4つのアプリで同じ)。focusMid はフォーカスせず、欄が画面の外にあるときだけ見える位置まで動かす。選択画面の中で左の列から右の列へ進むのは今までどおり。

## ダッシュボード風の見た目と仕組み(2026-12-10〜)
- 電圧降下アプリ(tree4384/vd-calc)と同じ `<style id="ds-dash">` と `<script id="ds-dash-js">`(gbBar・RCOPEN・dselInit)を、`<style id="ds">` のすぐあとに置いている。4つのアプリで中身をそろえる(直すときは全部に同じ直しを入れる)。ライトは会計ダッシュボードのアイボリー、ダークは SolidCraft のような濃いスレート。
- 横棒のクラスは .gbar(表の見出しの .gb とぶつからないように)。下に張り付く「計算」の段だけ .btns:has(>#go) ですりガラスにしている。
- 配管選定・区画貫通選定(同じコード): `<script id="ds-dash-cd">` の cdSumHTML が計算結果のいちばん上のまとめの文と数字カード3つ、pclHTML がスマホ用の管種ごとの1行(サイズ・占積率・基準の縦線。タップで断面図をその管種に。表の行と同じ data-fk/data-ft)。スマホでは段つきの表(table.tiered)をかくす。
- 配管のタブのバー(.rnav)と配管のカードの入れ物(#rows)は1枚につなげて、間はうすい線。
- 「＋ ○○を追加」(.iadd / .madd / .rtadd / .cpq / .kmadd)は、文字だけだと分かりにくいので、うすく色のついたボタンにしている(ds-dash。2026-12-10)。
- 条件・補正・選定条件・比較管種・備考の切り替え(.optc)には、文字の右に開閉のマーク(閉じている=下向き、開いている=上向き。.optc b::after)を付けている(2026-12-10)。

## 開閉マーク・チェックのやり方(2026-12-13)
- 「たたむ」「閉じる」(.secx)の ▲ の文字はやめて、.optc と同じ開閉マーク(くの字。上向き)を CSS(ds-dash の .secx::after)で文字の右に付けた。4つのアプリで同じ。写真台帳の「開く / 閉じる」(.gfold・#kbLTgT)も同じマーク(閉じている=下向き)。▲▼ の文字はもう使わない。
- 電圧降下: こう長の欄(.lenf)はせまいので「入力してください」を1行に収める(.cabline .lenf>.needm)。
- 総チェックのやり方: ①index.html の中の script を全部 node --check、②4つのアプリの `<style id="ds">`・`<style id="ds-dash">`・`<script id="ds-dash-js">` を比べる(違ってよいのはアクセント色と、電圧降下だけの .ccp の段)、③Playwright(iPhone 13・広い画面・ダーク)で開いて、見えているボタンを順に押して JS のエラーが出ないか、④ケーブルを選んで「計算」まで通す。
