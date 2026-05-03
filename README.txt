JP Unified Names

■ ざっくり
- 「日本語UIなのにポーン名だけ英語になる」現象を減らすために、命名ルール（NameMaker）をこのMODのRulePackへ差し替える。
- 名前素材は全部 .txt のまま。だから追加/削除が超ラク。


========================================
■ 何をしてるMOD？（仕組み）
========================================
RimWorld 1.6+ の命名は環境（DLCや他MOD）で参照先が変わる。
なのでこのMODは「FactionDef じゃなくて」以下を狙って NameMaker を差し替える：
- CultureDef : pawnNameMaker / pawnNameMakerFemale
- PawnKindDef（Human）: nameMaker / nameMakerFemale（無い環境もある）
- XenotypeDef（Biotech）: nameMaker / nameMakerFemale

やってることは単純で、Patches/JPUnified_ApplyToFactions.xml が上のDefに対して
「存在するなら置換 / 無いなら追加」をやってるだけ。
（昔みたいに FactionDef へ pawnNameMaker を書くと 1.6 では死ぬので、それはやってない）


========================================
■ 入れ方
========================================
- RimWorld/Mods/JP Unified Names Standalone/ に置いて有効化。
- 命名系MOD（Pawn Name Variety等）と併用するなら、基本このMODを下（後）に置く。
  ※ 英語に戻る時は「一番下へ」から試すのが早い。


========================================
■ 名前素材（.txt）
========================================
場所：
- Languages/Japanese/Strings/Names/JPUnified/
  （英語テンプレ：Languages/English/Strings/Names/JPUnified/ も同梱）

このMODは RulePack 側で
  Names/JPUnified/First_Male
みたいに書いてあるやつを、実際には
  Languages/<Language>/Strings/Names/JPUnified/First_Male.txt
として読み込みます。

■ いじるのは超簡単
- 1行 = 1名前（空行はあってもOK）
- 追加したいなら行を増やす、消したいなら行を消す。それだけ。
- 文字コードは UTF-8（BOMなし推奨）。
- ダブルクォート（"）は入れない方が無難（ニックはルール側で " " を付けてる）。
- 変更は基本「再起動」で反映。（ロード中に拾い直すタイプじゃない）


■ 主に使うファイル（ざっくり）
- First_Male.txt / First_Female.txt : 名
- Last_Male.txt / Last_Female.txt   : 姓
- Nick_Male.txt / Nick_Female.txt / Nick_Unisex.txt : ニックネーム
- First.txt / Last.txt : 男女共通の混ぜ物（レア枠で使う）
- *_H / *_M / *_Irish / *_SA / *_Double など : たまに出る“味変”枠

========================================
■ ニックネームで遊ぶ（厨二歓迎）
========================================
ニックネーム（Nick）は「完全ランダム」です。
ただし“いつでも付く”わけじゃなく、RulePackで「ニック付きルート」が当たった時だけ、
Nick_*.txt からランダムに1つ引かれます。
（RimWorldは表示名がニックになる場面が多いので、ここをいじると体感が一番変わる）

■ 追加のやり方（いちばん簡単）
- Languages/Japanese/Strings/Names/JPUnified/Nick_*.txt の末尾に「1行=1ニック」で追記するだけ。
- 男だけなら Nick_Male / 女だけなら Nick_Female / どっちでもなら Nick_Unisex。

■ 例（そのまま貼れば出ます）
- ✞暗黒の魔術師✞
- 断罪の天使
- 漆黒の堕天使
- 終末の観測者
- ドクロ収穫係

■ 「〇〇の天使」みたいな“穴あき”は？
- そのまま「〇〇の天使」と書くと、文字通り『〇〇の天使』が出るだけです（〇〇が自動で埋まるわけではない）。
- ちゃんと遊びたいなら、具体例をたくさん書くのが手堅い：
  砂漠の天使 / 鋼鉄の天使 / 極寒の天使 / 血濡れの天使 … みたいに。

■ 注意（ここだけ）
- ✞や♡などの記号は“フォント次第”で □ になることがあります。
  その時は「その行だけ」消せばOK（ゲームが壊れる類じゃない）。


■ 他言語でも動かしたい時
- Languages/English/Strings/Names/JPUnified/ をテンプレとして同梱してる。
  これをコピーして Languages/<LanguageName>/Strings/Names/JPUnified/ を作れば、その言語でも動く。
  (例) Languages/French/Strings/Names/JPUnified/


========================================
■ 確率（出現率）の調整：いちばん分かりやすいやつ
========================================
触る場所：
- Defs/RulePackDefs/JPUnified_Namer.xml
  → <rulesStrings> の中の (p=数字) をいじる。

読み方：
- p は「確率」そのものじゃなく “重み” です。
- 同じ左側（name とか JPFirstMale とか）で p を合計して、
  その中の比率で選ばれる。
  だいたいの確率 ≒ p /（同じ左側のp合計）

例（男性の name だけ見る）：
- name(p=5000)->[JPFirstMale] [JPLastMale]
- name(p=1)->[JPFirstMale] "[JPNickMale]" [JPLastMale]
- name(p=0.25)->[JPFirstMale] "[JPNickUnisex]" [JPLastMale]

合計は 5000 + 1 + 0.25 = 5001.25
ニック入り合計は 1 + 0.25 = 1.25
→ ニックが出る確率は 約 1.25 / 5001.25 ≒ 0.025%（だいたい 1/4000 くらい）
（女性も同じ考え方）

■ 調整のコツ
- 迷ったら “5000 を 100 に縮めて” から触ると直感的。
  比率が同じなら出方も同じ（重みは倍率でしかない）


----------------------------------------
ニック頻度を上げたい（おすすめレシピ）
----------------------------------------
【ニック5%くらい】
- name(p=95)->通常
- name(p=4)->性別ニック（Nick_Male/Nick_Female）
- name(p=1)->ユニセックスニック（Nick_Unisex）
→ 5 / (95+5) = 5%

【ニック20%くらい】
- name(p=80)->通常
- name(p=16)->性別ニック
- name(p=4)->ユニセックス
→ 20 / 100 = 20%

※ Nick_Unisex を使わないなら 0 にしてOK（その分、性別ニック側を増やすと良い）


----------------------------------------
レア名（味変枠）を増やしたい
----------------------------------------
First（名）は、この2行が入口：
- JPFirstMale(p=5000)->[JPFirstMale_Core]
- JPFirstMale(p=1)->[JPFirstMale_Rare]
（女性は JPFirstFemale で同じ構造）

デフォだと Rare は 1 / 5001 くらいで、ほぼ出ない。
例えば【レア名 2%】にしたいなら、こんな感じ：
- JPFirstMale(p=98)->Core
- JPFirstMale(p=2)->Rare
（女性も同じ比率にすると分かりやすい）

Last（姓）はこの2行が入口：
- JPLastMale(p=5000)->[JPLastMale_Core]
- JPLastMale(p=1)->[JPLastMale_Rare]
（女性は JPLastFemale）

例：【レア姓 5%】
- JPLastMale(p=95)->Core
- JPLastMale(p=5)->Rare

■ Rare の中身（どれが出るか）
Rare の中でさらに分岐してるので、ここも好みで調整できる：
- JPFirstMale_Rare(p=1)->[JPFirstMale_Double]
- JPFirstMale_Rare(p=1)->[JPFirstMale_EMale]
- ...
ここを p=2 / p=5 とかにすれば、その系統が出やすくなる。

----------------------------------------
Nick_Unisex に First.txt を混ぜる頻度
----------------------------------------
Nick_Unisex は「普通の Nick_Unisex.txt」だけじゃなく、低確率で First.txt を混ぜてる：
- JPNickUnisex(p=5000)->[JPNickUnisex_Core]   （Nick_Unisex.txt）
- JPNickUnisex(p=1)->[JPNickUnisex_FromFirst] （First.txt）

デフォはほぼ出ない（1/5001）。
例えば【First 混ぜ 10%】なら：
- JPNickUnisex(p=90)->Core
- JPNickUnisex(p=10)->FromFirst




========================================
■ ゲーム内オプションで World / Mixed / JP 比率を調整したい人へ
========================================
追加アドオン：JP Unified Names - Options (XML Extensions)
- XML Extensions 必須
- ロード順：XML Extensions → JP Unified Names → Options
- World / Mixed / JP の比率をスライダーで調整できる（デフォ：World 95 / Mixed 4 / JP 1）
- 設定値は Config に保存される（本体のXMLは変わらない）
- 反映は基本「再起動」が確実（既存ポーンの名前は変わらない。新規生成から効く）
- Default（デフォルトに戻す）ボタンあり

（発展）本体に新しい名前枠を足して、スライダーも増やしたい場合
- 本体：RulePackに新しい分岐（例：JP2）を追加
- Options：SettingsMenuDefsにスライダーを追加 → UseSettingで (p=...) に差し込む
  ※ 詳細は Options 側の README を参照

========================================
■ さらに増やしたい人向け（新しいリストを足す）
========================================
例：First_Male_Custom.txt を追加して、レア枠に混ぜる
1) Languages/Japanese/Strings/Names/JPUnified/First_Male_Custom.txt を作る（1行1名前）
2) Defs/RulePackDefs/JPUnified_Namer.xml を編集
   - <rulesFiles> に追加：
     <li>JPFirstMale_Custom->Names/JPUnified/First_Male_Custom</li>
   - <rulesStrings> の Rare 側に追加：
     <li>JPFirstMale_Rare(p=1)->[JPFirstMale_Custom]</li>
3) 再起動

（同じ要領で Last や Nick も増やせる）


========================================
■ オプション：Name in Game（固定名）が邪魔なら
========================================
Patches/JPUnified_DisableNameInGame.xml
- バッカー固定名（Name in Game）が混ざって英字フルネームになるのが嫌な人向け。
- 固定名も楽しみたい人は、このファイルを消せばOK。
  （Workshop公開するなら「本体とは別のオプションMOD」に分けるのが一番揉めない）


========================================
■ 互換とおすすめロード順
========================================
- Pawn Name Variety と相性良い（生成経路が増えるので、このMODで日本語名に寄せると安定しやすい）
- 固定名ポーン（Name in Game / predefined）を「高確率で湧き潰したい」なら、Pawn Name Variety（or類似MOD）側で predefined（固定名プール）の比率を下げるのが一番ラク。
- 命名系MODがあるなら、基本このMODを下（後）に置く。
  もし英語に戻るなら「このMODを一番下」→それでもダメなら Player.log を見る、が早い。

========================================
■ よくある詰まり（最短チェック）
========================================
Q. 全部英語のまま
A. だいたいこれ：
   - MODが無効
   - ロード順で他が上書き
   - 古いパッチが残ってる
   → Player.log で PatchOperation の fail が出てないか確認。

Q. たまに英語が混ざる
A. Name in Game 経由か、特殊生成経路の可能性。
   → まず JPUnified_DisableNameInGame.xml を試す。


========================================
■ 再利用について（名前リストとか）
========================================
- このMOD内の .txt（名前リスト）と .xml（ルール/パッチ）は、基本「好きに使ってOK」。
  改変・再配布・他MOD同梱・他ゲーム流用もOK。連絡いらない。
- 使ってくれたらクレジットしてくれると嬉しいけど、必須じゃない。
- マヂで恐ろしく苦労して和訳されてるので、成仏するためにも利用してほしい。
- メンテナンスされることはないと思ってほしい。
- なので、引き継ぎ、改変、上位互換等自由にしていただいて構いません。
- ただ、〇〇なAIと日夜戦っていた哀れな人間がいた事を忘れないでください。
- ただし：Steam Workshop等の規約と RimWorld（Ludeon）の規約は守ってね（そこだけ頼む）。

（補足）RimWorldは「表示名＝ニックネーム」になる場面が多い。
だから「普段の呼ばれ方」を変えたいなら、まずはニック頻度を調整するのが手っ取り早い。


========================================
■ クレジット
========================================
- 和訳：Gemini PRO
- 構成：ChatGPT Plus
- 監修：哀れな人間