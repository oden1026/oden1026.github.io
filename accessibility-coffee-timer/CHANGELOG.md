# 更新履歴 / Changelog

Accessibility Coffee Timer: https://oden1026.github.io/accessibility-coffee-timer/

## 2.1.1 (2026-12-27)

- 設定の「注ぎ始めるまでの待ち時間」を、「音」の最初の項目に移しました。前は合図の試聴ボタンの後ろにあり、見つけにくい場所でした。選んだ秒数は変わりません。

English: The start wait is now the first item under Sound in the settings, so it is easier to find. The saved value is kept.

## 2.1 (2026-12-27)

- 設定の「音」に「注ぎ始めるまでの待ち時間」を足しました。最初の指示の声が終わってから、開始の合図（ピロリーン）が鳴るまでの時間です。3、5、7、10、15、20、30秒から選べます。初期値は5秒です（今までは約2.5秒）。
- 7秒以上を選ぶと、開始の合図の3秒前に、短い音「ピロン」が鳴ります。「10秒ごとの合図」で音を鳴らさない設定のときは鳴りません。
- 待っている間、「開始」ボタンが「今すぐ始める」に変わります。押すと、待たずに始まります。
- 待っている間にほかのアプリへ移っても、開始が遅れにくいようにしました。
- 豆、粉、ドリップバッグの名前を押すと、その中のレシピの一覧が開くようにしました。レシピが1つだけのときも同じです。最近使ったものから並びます。
- 豆の画面に「新しいレシピを追加」を足しました。その豆のレシピ、ほかの豆で使ったレシピ、白紙のどれかを元に作れます。豆の名前、国、購入店は自動で入ります。
- 「1つだけ変えて試す」を「少し変えて淹れる」に変えました。いくつでも一度に変えられます。淹れただけではレシピは増えません。
- 少し変えて淹れたあとは、「記録を残す」「レシピとして保存する」「記録を残して、レシピにも保存する」から選べます。記録だけ残したものは、豆の画面の「少し変えて淹れた記録」に並び、同じ内容でもう一度淹れたり、あとからレシピにしたりできます。バックアップにも入ります。
- レシピを削除したあとに新しいレシピを作ると、削除したレシピの記録が出ることがあったのを直しました。

English: The wait between the first announcement and the start note can now be set from 3 to 30 seconds (default 5, was about 2.5). Waits of 7 seconds or more get a short chime 3 seconds before the start, a "start now" button skips the wait, and the wait now keeps running when another app is in front. Choosing a bean, ground coffee or drip bag now opens its list of recipes, where new ones can be added from any recipe used before. A cup brewed with a few changes no longer becomes a recipe by itself: keep a record, save it as a recipe, or both.

## 2.0.2 (2026-12-23)

- 「制作者のおすすめ器具」のコマンダンテの説明を直しました。「（視覚障害者向け）」の印を外し、ドイツ製で、挽いた粉の大きさが正確にそろうことを特徴として書きました。ミルは、最初は好きなものでよいことも足しました。
- ドリッパーの説明を、V60、V60 NEOの順にし、V60 NEOはV60との違いだけを書きました。
- ドトールのプレミアム マイルドブレンドの説明を、クイズと「きょうの図鑑ひとこと」でも、公式の「炭火焙煎」に合わせました。
- 指示の言い方の初期値を「詳しく」にし、使い方と設定の説明も合わせました。すでに保存されている設定は変わりません。

English: Corrected the Comandante, V60 and V60 NEO descriptions on the recommended gear screen, and the roasting description of a Doutor blend in the quiz and the daily note. Detailed spoken instructions are now the default for new users; saved settings are kept.

## 2.0.1 (2026-12-23)

- 豆の一覧のボタンに、国の名前を入れました。
- 「このアプリの使い方」を短く書き直しました。設定を変えないときの動きを中心にし、変えたいときの方法を添えました。
- 「ドリップコーヒーについて」に、お店で粉にしてもらう頼み方、手で回すミルと電動ミルの使い方、豆と粉の保存を足しました。
- 読み物を短く分かりやすく書き直しました。健康の話と商品の説明を確かめ直し、正確でない書き方を直しました。

English: Bean buttons now include the country, and the how-to screen and reading pages are rewritten to be shorter and simpler. Added how to ask a shop to grind beans and how to use hand and electric grinders. Health notes and product facts were rechecked and corrected.

## 2.0 (2026-12-23)

- 「みんなのレシピ集」を、フォルダのボタンだけが並ぶ形にしました。フォルダを押すと、中のレシピが並びます。フォルダの名前は見出しではなくボタンです。名前のあとの件数は、中のフォルダの分も含みます。
- フォルダの中に、さらにフォルダを作れるようにしました。フォルダの画面の「この中に新しいフォルダを作る」から作れます。
- 同じ豆のコーヒーのレシピを、一覧で1つのボタンにまとめました。押すと前回使った淹れ方で開き、「淹れ方を選ぶ」でほかの淹れ方に変えられます。
- 「1つだけ変えて試す」を足しました。挽き目、湯温、豆の量、お湯の量、蒸らしの長さ、落ち切りの時刻のどれか1つを変えて、同じ豆の中に保存します。
- 記録の「次回の調整ヒント」の下に、「このヒントで次の淹れ方を作る」を足しました。変えるところを選んだ状態で「1つだけ変えて試す」が開きます。値は自分で決めます。
- 「制作者のおすすめ器具」の画面を足しました。制作者が使っているスケール、手挽きミル、計量カップ、計量スプーンなどを、初めての人向けと、こだわりたい人向けに分けて紹介しています。日本点字図書館で買える音声のはかりなどもあり、視覚障害のある人にすすめるものには「（視覚障害者向け）」と付けています。紹介料の入るリンクはありません。
- 2026-12-22のメキシコのゲイシャのレシピを、KT coffeeに足しました。
- コーヒーの並べ方を、豆ごと(初期値)、国ごと、購入店ごとから選べるようにしました。フォルダの画面と設定で変えられます。分からないものは「国が未記入」「購入店が未記入」に入ります。
- コーヒーのレシピに、豆の名前、国、購入店を書けるようにしました(任意)。書き出しと読み込み、バックアップにも入ります。
- 2026-12-10のゲイシャブレンドの評価を、記録に合わせて9.3点から8.7点に直しました。
- レシピの画面の「その他の操作」から、レシピを別のフォルダに移せるようにしました。最初から入っているレシピも移せます。
- フォルダを削除すると、中のレシピとフォルダは消えずに、1つ上へ移ります。
- 入力の間違いなどのお知らせが、出ないことがあったのを直しました(1.4.10からの不具合)。

English: The shared collection now lists only folders, as buttons; folders can contain folders; recipes of the same bean share one button, with a one-change variant tool; coffee can be listed by bean, country or shop; and any recipe except the samples can be moved to another folder. A new screen introduces the gear the maker uses, and the hint after a tasting record can open the one-change tool directly. Error notices that failed to appear since 1.4.10 are fixed.

## 1.4.16 (2026-12-23)

- 最初の指示の声（「最初の指示は35グラム。」など）が終わってから、開始の合図（ピロリーン）が鳴るまでの間を、約0.5秒から約2.5秒に延ばしました。スケール、ケトル、ドリッパーの位置を手で確かめてから注ぎ始められます。説明がシンプルでも詳しくでも同じ長さです。
- その間に「準備してください。」と言い、画面にも出すようにしました。録音にない言葉なので、端末の声で読みます。

English: The pause between the first announcement and the start note is now about 2.5 seconds (was 0.5) in both wordings, leaving time to find the scale, kettle and dripper by hand; the app says "please get ready" (device voice) meanwhile.

## 1.4.15 (2026-12-21)

- 称号を手に入れたら、次にホームを開いたときの最初のひと言で、マスターがお祝いを言うようにしました。称号ごとのセリフと、どの称号にも使うセリフを、たくさん用意しました。マスターが子猫のときは、子猫らしいセリフも出ます。
- 称号を手に入れる一杯だけ、締めの音がお祝いのファンファーレになります。締めの音を「なし」にしているときは鳴りません。
- ちょうど称号を手に入れたばかりでお祝いをまだ聞いていない人は、次にホームを開いたときに一度だけ聞けます。

English: The home master now congratulates every new title, and the cup that earns a title ends with a celebration fanfare.

## 1.4.14 (2026-12-21)

- コーヒーを淹れたあとなどに、クイズの正解の音、ハズレの音、お祝いの音が鳴らないことがあったのを直しました。クイズの音を、タイマーと同じ音の通り道で鳴らすようにし、音の準備ができてから鳴らすようにしました。
- 次の称号まであと1杯になったら、ホームのマスターの最初のひと言で、必ず予告するようにしました。称号の名前は、手に入れるまで秘密のままです。

English: Fixed quiz sounds going silent (for example after a brew) on iPhone. The home master now always gives notice one cup before a new title.

## 1.4.13 (2026-12-21)

- 始まりの音の初期値を「カップの音風」に、締めの音の初期値を「風鈴」にしました。設定を保存したことがある人は、選んでいた音がそのまま残ります。

English: New defaults: the cup sound to start, the wind chime to close.

## 1.4.12 (2026-12-21)

- 5秒前の予告を変えました。短い合図の音「ピロン」が鳴ったあと、「次、40グラム。」（シンプルのときは「次、75まで。」）と言います。「5秒」という言葉は、5秒間注ぐのかと迷いやすいので、やめました。
- 合図の音を鳴らさない設定（振動だけ、なし）のときは、「ピロン」は鳴らず、声だけです。

English: The 5-second warning is now a short chime followed by "next, 40 grams."

## 1.4.11 (2026-12-21)

- 説明が詳しくのときの5秒前の予告を、「あと5秒。40グラム。」から「5秒、40グラム注いで。」にしました。全部録音の声で、約1.7秒で言い終わります。説明がシンプルのときは「次、75まで。」のままです。

English: The detailed 5-second warning now says "5 seconds, pour 40 grams."

## 1.4.10 (2026-12-21)

- サンプルレシピ1など、注ぎ方のメモがあるレシピで、注ぎ始めの合図のあとに「35グラム注いで。」が聞こえないことがあったのを直しました。注ぐ量は録音の声で合図と同時に言い、メモ（「粉全体を濡らして…」）はそのあとに続けて読みます。途中の指示も同じです。
- 説明がシンプルのときも、注ぎ始めの合図と同時に「35まで。」ともう一度言うようにしました。
- 録音の声の読み込みが間に合わないときも、注ぎ始めの合図が声のすぐあとに鳴るようにしました。
- いちばん上の段を、左上に「ホームへ戻る」、その横に画面の名前、そのあとに1つ前へ戻るボタンの順にしました。

English: The pour amount is now always said in the recorded voice on the start note, with the recipe note after it; Home sits top-left beside the screen title.

## 1.4.9 (2026-12-21)

- 「ホームへ戻る」などの戻るボタンが、画面の上と見出しのあとや画面の下に重なって出ていたのを直しました。戻るボタンは画面のいちばん上の1か所だけです。

English: The way back is now only in the top row; duplicate back buttons elsewhere on each screen were removed.

## 1.4.8 (2026-12-21)

- ホーム以外のどの画面でも、いちばん上に「ホームへ戻る」ボタンを置きました。レシピ集の奥など、1つ前の画面がホームでないときは、その隣に1つ前へ戻るボタンも置きました。スクロールしても画面の上に残ります。タイマーの画面では「タイマーをやめてホームへ戻る」になります。
- 1分、2分など分が変わるときの長い合図を、低い音ではなく、いつもの高さにしました。30秒だけ少し低い音のままです。
- 設定の「出力モード」を「指示を読むのは」に変え、選択肢を「アプリの声」「VoiceOver」「両方」にしました。初期値はアプリの声です。両方だと、VoiceOverとアプリの声が重なり、VoiceOverが話す間はiPhoneがアプリの音を小さくします。
- 今まで両方だった人は、一度だけアプリの声に切り替わります。両方に戻したいときは、設定で選び直してください。

English: Fixed Home and one-step-back buttons at the top of every screen; minute ticks at the normal pitch; app voice only is now the default so VoiceOver does not talk over it.

## 1.4.7 (2026-12-21)

- 説明が詳しくのとき、始まりの声を「最初の指示は35グラム。」と短く切れよくしました。注ぎ方の説明は、開始の合図（ピロリーン）のあと、0秒の指示で言います。
- 開始の合図は、始まりの声が終わってから約0.5秒後に鳴ります。前より待ち時間が短くなりました。
- 録音の声の前後にあった無音を詰めました。「最初の指示は」のあとの間がなくなります。
- 最初の注ぐ量と合計が同じときは、「合計」を言わないようにしました（「35グラム注いで。合計35グラム。」の重なりをなくしました）。
- クイズで答えを選ぶと、選択肢のボタンを消して、すぐに結果、解説、「次の問題」のボタンを出すようにしました。問題と自分の答えは、その下に文で残ります。
- 不正解の効果音を、はっきりしたブザーの「ブー」に変えました。前の音は小さく、聞こえにくいものでした。

English: Shorter, tighter start announcement in detailed mode; quiz shows the result screen immediately after answering.

## 1.4.6 (2026-12-21)

- 市販のドリップバッグのレシピ集に5つ足しました: セブンプレミアム オリジナルブレンド、ファミリーマート オリジナルブレンド、ローソン ドリップコーヒー、無印良品 オリジナルブレンド、トップバリュ スイートブレンド。
- 公式の淹れ方がウェブに書かれていないものは、ほかのメーカーに共通する淹れ方をもとにしたアプリの目安です。レシピのメモにそう書いています。
- 今まで使っていた人にも、一度だけ自動で足されます。自分のレシピは変わりません。

English: Added five drip bags: Seven Premium, FamilyMart, Lawson, MUJI and TOPVALU.

## 1.4.5 (2026-12-21)

- 録音の声で数字を読むとき、途中の「2」と「5」が「にー」「ごー」と伸びていたのを、短く読むようにしました(例: 175グラム)。
- 指示の言い方が「詳しく」のとき、5秒前の予告を「あと5秒。175グラム。」だけにしました。合計まで言うと、ふつうの速さで5秒近くかかり、注ぐ指示が遅れていました。合計は注ぐときに言います。
- 「詳しく」の注ぐ指示は、「〇グラム注いで。合計〇グラム。」を先に言い、レシピに書いた指示文はその後に言うようにしました。

English: In the detailed voice, the digits 2 and 5 no longer drag, the 5-second warning is shorter so the pour cue is on time, and the pour amount is spoken first.

## 1.4.4 (2026-12-21)

- iPhoneでクイズの効果音(正解、不正解、結果)が鳴らなかったのを直しました。タイマーと同じしくみで音を出します。
- 設定の「音」に「クイズの効果音」(鳴らす、鳴らさない)を足しました。
- 市販のドリップバッグのレシピ名を短くしました(例: 「タリーズ ハウスブレンド」)。名前を自分で変えていた場合は、そのままです。

English: Quiz sound effects now play on iPhone, a new setting turns them off, and the store-bought drip-bag recipes have shorter names.

## 1.4.3 (2026-12-21)

- クイズの全問題を見直し、ありえない選択肢、形がそろっていない選択肢、不自然な日本語を直しました(約290か所)。
- 内容の確かさに自信が持てない問題を1問外しました。
- 10問全問正解のときの音を大きくして、聞こえやすくしました。

English: Reviewed every quiz question and fixed unnatural choices and wording, and made the perfect-score sound louder.

## 1.4.2 (2026-12-21)

- クイズの画面の説明を、どんなクイズか(4択、全問題数、難易度とジャンルの分け方)だけにしました。
- 使い方の説明から、お楽しみの演出をほのめかす文を外しました。説明は機能についてだけにしています。

English: The quiz screen and the how-to now describe only what the features do.

## 1.4.1 (2026-12-21)

- レシピのボタンは、レシピの名前だけにしました。豆の量や温度は、レシピの画面で分かります。
- 「みんなのレシピ集」のボタンとフォルダの見出しから、件数などの説明を外しました。
- 長い見出しとボタンの名前を短くしました(例: 「今どこ？」、クイズの「入門」)。クイズの問題数と説明は、ボタンのすぐ後に書いています。

English: Recipe buttons show only the recipe name, and long headings and button names were shortened.

## 1.4 (2026-12-21)

- 見出しを大きな区切りだけにしました。トップは「レシピ一覧」と「その他の機能」だけです。レシピとフォルダは見出しではなくボタンにしたので、見出しジャンプがレシピに止まりません。
- 「みんなのレシピ集」は、フォルダの名前が見出しで、その下にレシピのボタンが並びます。
- 「レシピ一覧へ戻る」を「ホームへ戻る」にしました。フォルダやレシピの画面から開いたときは、「フォルダへ戻る」のように戻り先の名前になります。
- 読み上げ速度の初期値を2.0倍から1.2倍にしました。はじめての人も聞き取りやすい速さです。速く聞きたい人は設定で上げられます。すでに速度を保存している人の設定は変わりません。
- 「みんなが公開したレシピ」のボタンに、レシピの名前を入れました。
- 設定の選択肢の名前を短くしました(例: 「シンプル」「詳しく」)。違いや初期値は、その下の説明に書いています。衣装は、選んだ衣装の様子が説明に出ます。
- 「有名バリスタ」フォルダを「いろいろな淹れ方」にし、レシピの名前とメモから人の名前を外しました。
- 「Muse版から移ってきた人へ」と、使う人にあまり関係のない長い注意書きを消しました。

English: Headings now mark only the big sections, and recipes and folders are buttons, so heading jumps never stop on a single recipe. Back buttons now say where they go (ホームへ戻る for the top screen). The default speech rate is now 1.2x instead of 2.0x; saved settings are kept. Settings choices have short names with the details in the note below. The barista folder and its recipes no longer carry people's names, and the Muse moving notes and other long notes were removed.

## 1.3 (2026-12-21)

- 公開したレシピを削除すると、みんなへの公開も取り下げるようにしました。
- 「みんなが公開したレシピ」の画面で、自分の公開に「公開を取り下げる」ボタンが出ます。レシピは残したまま取り下げられます。取り下げは秘密の鍵で確かめるので、ほかの人には取り下げられません。
- 同じレシピをもう一度公開すると、前のものと入れ替わります。
- 使い方に「ホーム画面に追加する(iOS 26、iOS 27)」を足しました。「ウェブアプリとして開く」がオンのときとオフのときの違いも書いています。
- ホーム画面のアイコンの絵を作りました。
- 録音の声を別のファイルに分けました。アプリ本体は約10.5MBから約1.3MBになりました。
- サンプルレシピ1と2の名前を「サンプルレシピ1」「サンプルレシピ2」に変えました。
- 使い方に、バージョンと更新履歴を足しました。

English: Taking a published recipe back (by deleting it, or with a button in the public list), Home Screen steps for iOS 26 and iOS 27, a Home Screen icon, the recorded voices moved to separate files (the page is now about 1.3 MB), and the two sample recipes renamed.

## 1.2 (2026-12-21)

- 「みんなに公開」で、レシピをアプリを使う人全員に公開できるようにしました。「みんなが公開したレシピ」で読み込んで取り込めます。
- 市販のドリップバッグのレシピ集(12商品)。各メーカーの公式の淹れ方に合わせました。
- 設定で、キャラクターに名前を付けられるようにしました。吹き出しのセリフの前に名前を出すかどうかも選べます。
- 温度のピッカーに100の位を足しました。
- 英語と日本語の説明を書きました。

English: Publishing recipes to everyone, a store-bought drip-bag collection, names for the café master, a hundreds digit for temperatures, and a bilingual description.

## 1.1 (2026-12-21)

- Muse版から、GitHub Pagesの新しいアドレスに引っ越しました。
- 新しいレシピを、種類を選んでからピッカーで数字を選ぶ作り方にしました。文字で打ち込む今までの画面も残しています。
- Muse版から移ってきた人への説明を書きました。
- 書き出しの「コピー」ボタンが動かなかったのを直しました。

English: Moved from Muse to GitHub Pages, a picker-based new-recipe screen, help for people moving from the Muse version, and a fix for the export copy button.

## 1.0

- Muse版。

English: The Muse version.
