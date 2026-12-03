# MakuRelay

[繁體中文](#繁體中文) · [English](#english) · [日本語](#日本語)

## 繁體中文

MakuRelay 是一款 Chrome 擴充功能，讓你看 YouTube 影片或 Twitch 直播時，直接在播放器上讀到繁體中文、英文或日文的翻譯字幕。兩個平台都能使用同一個 Google 帳號登入。開始翻譯後，可以拖曳字幕、調整文字對齊方式，避開遊戲介面或影片原有的字幕。

- **遊戲與頻道用語**　可以指定角色名、裝備名或實況主招呼語的譯法。例如在《ARC Raiders》的詞表裡把 *Leaper* 設成「跳躍者」，下次看這款遊戲時就能沿用。遊戲與頻道詞表都支援 JSON 匯入與匯出，方便與其他觀眾分享。
- **YouTube 聊天室**　可以閱讀翻譯後的觀眾留言，也可以用自己的語言寫好回覆，確認譯文後再送出。Twitch 目前提供直播字幕。

### 加值、使用費與退款

MakuRelay 目前為封閉測試，預計在 Chrome 線上應用程式商店公開上架。帳戶餘額以美元（USD）顯示，正式版規劃從單次 US$5.00 加值開始。測試期間加值只會增加模擬餘額，實際支付及可退現金均為 US$0.00。

**翻譯費怎麼算？** 使用費依實際送出並完成語音辨識的音訊時間，乘以該次連線的每分鐘單價。未滿一分鐘按比例計算，各段用量加總後才四捨五入到美分。停止送音或重看已儲存的字幕不增加用量。切換分頁後若翻譯仍在執行，送出的音訊會繼續計時，包括其中的靜音。

**如何查看用了多少？** 在會員面板展開「用量、費用與退款」，可以查看已結算的翻譯時間、使用費與未用餘額。每次語音連線結束並收到用量紀錄後，金額才會更新。

**計算範例**　假設單價為 US$0.02／分鐘，翻譯 12 分 30 秒的使用費就是 12.5 × US$0.02 = US$0.25。若加值 US$5.00 且沒有其他交易，未用餘額就是 US$4.75。此單價僅供說明，正式單價會在開放收款前公布。

**能退回多少？** 測試期間沒有實際扣款，所以即使畫面顯示 US$4.75 未用餘額，可退現金仍為 US$0.00。正式版的退款資格與金額計算方式尚未定案，會在開放付款前公布。

遇到誤譯時，請告訴我們原文、看到的譯文，以及你預期的翻法。若是公開影片，也可以附上時間點。[回報問題](https://github.com/Ch1ngY1Y1nO9z9/MakuRelay-info/issues)

## English

MakuRelay is a Chrome extension that displays translated captions directly on YouTube videos and Twitch streams. Sign in with the same Google account on either platform and choose Traditional Chinese, English or Japanese. You can drag the captions and change their alignment to keep game menus or the video's original subtitles in view.

- **Game and channel glossaries.** Choose how character names, equipment and a streamer's greetings appear in translation. Import or export your glossaries as JSON to reuse them or share them with other viewers.
- **YouTube live chat.** Read translated messages, or write a reply in your own language and review the translation before posting. On Twitch, MakuRelay currently supports live captions.

### Top-ups, usage charges and refunds

MakuRelay is in closed testing, with a public Chrome Web Store release planned. Your balance is shown in US dollars (USD). We plan to offer one-time top-ups starting at US$5.00. During testing, top-ups add simulated funds. The amount paid and the cash refundable are both US$0.00.

**How is usage calculated?** We multiply the duration of audio processed for transcription by the per-minute rate for that session. Partial minutes are prorated, and charges are added together before rounding to the nearest cent. Stopping audio capture or replaying saved captions adds no usage. If translation continues in another tab, audio sent for processing still counts, including silence.

**Where can I see my charges?** Open “Usage, charges and refunds” in the account panel to see your settled translation time, usage charges and unused balance. The figures update after an audio session ends and its usage record arrives.

**Example.** At an illustrative rate of US$0.02 per minute, translating 12 minutes and 30 seconds costs 12.5 × US$0.02 = US$0.25. With a US$5.00 top-up and no other transactions, US$4.75 remains. We will publish the actual rate before paid top-ups open.

**How much can I get back?** During testing, the cash refundable is US$0.00, even if your unused balance shows US$4.75, because no money was collected. Refund eligibility and the calculation for paid purchases are still being decided. We will publish both before accepting payments.

To report a translation issue, include what was said, the caption you saw and the wording you expected. A timestamp from a public video also helps. [Report an issue](https://github.com/Ch1ngY1Y1nO9z9/MakuRelay-info/issues)

## 日本語

MakuRelay は、YouTube の動画や Twitch の配信を見ながら、プレーヤー上で翻訳字幕を読める Chrome 拡張機能です。どちらも同じ Google アカウントでログインでき、字幕は繁体字中国語・英語・日本語から選べます。ゲームのメニューや元の字幕に重ならないように、字幕の位置や文字揃えを調整できます。

- **ゲーム・チャンネル別の用語集**　キャラクター名や装備名、配信者の挨拶などに好みの訳語を登録できます。用語集は JSON 形式で読み込み・書き出しができ、他の視聴者とも共有できます。
- **YouTube のライブチャット**　視聴者のコメントを翻訳して読めます。自分の言語で返信を書き、訳文を確認してから投稿することもできます。Twitch では現在、配信の字幕に対応しています。

### チャージ・利用料金・返金

MakuRelay は現在クローズドテスト中で、Chrome ウェブストアでの一般公開を予定しています。残高は米ドル（USD）で表示されます。正式版では、1 回 US$5.00 からのチャージを予定しています。テスト中に追加されるのは模擬残高で、実際の支払額と現金での返金額はいずれも US$0.00 です。

**利用料金の計算方法**　音声認識で処理された時間に、その接続に適用される 1 分あたりの料金を掛けて計算します。1 分未満は実際の長さに応じて計算し、各回の料金を合計してからセント単位に四捨五入します。音声送信を停止している間や、保存済みの字幕を再生している間は加算されません。別のタブに切り替えても翻訳を続けている場合は、無音部分を含め、送信した音声が計算対象になります。

**利用状況の確認方法**　会員パネルの「利用時間・料金・返金」で、集計済みの翻訳時間、利用料金、未使用残高を確認できます。金額は、音声接続が終了し、利用記録が届いた後に更新されます。

**計算例**　仮に 1 分あたり US$0.02 の場合、12 分 30 秒の利用料金は 12.5 × US$0.02 = US$0.25 です。US$5.00 をチャージして他に取引がなければ、未使用残高は US$4.75 です。正式な料金は、有料チャージの開始前に公開します。

**返金額について**　テスト中は実際の支払いが発生しないため、未使用残高が US$4.75 と表示されていても、現金での返金額は US$0.00 です。正式版の返金条件と返金額の計算方法は、決まり次第、有料チャージの開始前に公開します。

誤訳を見つけた場合は、元の発言、表示された字幕、期待していた訳をお知らせください。公開動画であれば、該当箇所の再生時間も参考になります。[問題を報告する](https://github.com/Ch1ngY1Y1nO9z9/MakuRelay-info/issues)