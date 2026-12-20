# mozc-readable 共有メモリ仕様(外部の読み手向け)

[mozc-readable](https://github.com/cuzic/mozc-readable) の TIP(Mozc の TSF 入力方式)が書き出す、IME の開閉・入力モードの共有メモリの仕様です。awase を含め、外部のプロセスが「いまの IME の状態」を読むための取り決めです。方針と経緯は [ADR-265](https://github.com/cuzic/awase/blob/develop/docs/adr/265-mozc-readable-integration.md)(awase リポジトリ) を参照してください。

- 本書の「ADR-nnn」は、awase リポジトリの `docs/adr/` の文書を指します。
- **版**: **version 8**(288 バイト。未リリースの2つの実験「version 6」を1つにまとめた版。オフセット 160〜175 に直接actuationコマンドの nonce/結果/宛先〈**EXPERIMENTAL**、awase `exp/mozc-direct-actuation` の実験用〉、176〜287 に開閉〈`tsf_open`〉を変えた経路ごとの回数・最後の時刻〈`QueryPerformanceCounter`〉・打鍵の通番と、Mozc の応答の後の compartment への書き込みの失敗〈awase の ADR-298 段階 0〉。6-5)。**どちらの「version 6」もリリースされておらず、同じ version 番号で並びが違った**(176 バイトの直接actuation版と、272 バイトの開閉の経路版)ため、読み手が取り違えないよう version を 8 に上げた(7 は 2026-11-04 に短期間だけ別の未リリース版〈160 バイト〉が使っていたので飛ばした)。その前の **version 5**(160 バイト。フォーカス時刻・キーの食べた/素通り数・入力方式の3グループを、状態を先・診断専用を後にまとめて追加。6-4)。version 4(112 バイト。診断用のカウンタなどを追加。6-3)は実際にリリースされた最後の版です(GitHub Release `v3.35.6354-readable.1`)。version 3(80 バイト。組成の状態。ADR-267)は `readable` に入っています(a0c5074c、PR #4)。version 2 は `aa228f6`。version 2 の動作は CI で確認済みです(通常の窓・Chrome・Notepad・AppContainer の窓から別プロセスが読めること。IME を切り替えたあとの `active=0` も実測済み。5-1)。version 4・version 5 の項目は**実機での実測がまだありません**。version 1(`reserved` のまま、`magic` が先に書かれる)の読み方は、古いビルド向けに 6 章に残します。**注記(2026-11-04)**: version 5 は、同日まで短期間だけ別々の未リリース版(5/6/7)として `readable` に存在した内容を、最初のリリース前に1つへ統合したものです。どのリリースにも version 5/6/7 が単独で出たことは無いため、旧3版の並びを保存する義務はなく、7章の変更履歴も統合後の形にまとめ直してあります。
- 出典: mozc-readable の `src/win32/tip/tip_state_publisher.{h,cc}`(`readable` ブランチ)。食い違いがあれば実装が正です。
- 効く IME は mozc-readable だけです(公式の Mozc・Google 日本語入力・Microsoft IME には書き出し側が無い)。

## 想定読者と使い道: 自作キーボード(QMK など)

主な想定読者は、**自分でキーボードのファームウェアを書く人**(QMK など)です。IME の状態をキーボード側へ伝えると、たとえば次ができます。

- OLED に「あ / A」を出す。LED の色で IME の開閉を示す。
- IME が開いているときだけ、日本語入力用のレイヤーへ自動で切り替える(閉じたら戻す)。
- 「いま日本語か英数か分からず、打ってから気づく」を減らす。

Windows の標準の API では、他のアプリの IME の状態を外から確実に読めません(アプリごとに答えが違い、嘘をつくこともあります)。mozc-readable は、IME 自身がその値を共有メモリへ出すので、ここから読めば推測が要りません。

### 全体像

```text
[mozc-readable の TIP] --共有メモリ--> [PC 側の小さなブリッジ] --USB(HID)--> [キーボードのファーム]
   IME の中の値を書く                   読んで、変わったら送る               受け取って OLED/レイヤーに反映
```

キーボードのファームは、PC の IME の中を直接は見られないので、**PC 側にブリッジ(常駐する小さなプログラム)が要ります**。ブリッジの読み取り部分の最小例が [`examples/read_ime_state.py`](examples/read_ime_state.py) です(標準ライブラリだけ・約 100 行)。表示する代わりに、変わったときに HID でキーボードへ送れば完成です。

### キーボードへ送る(スケッチ。未検証)

QMK なら、PC からキーボードへ小さなデータを送る **Raw HID** が使えます(`rules.mk` の `RAW_ENABLE = yes`)。既定では usage page `0xFF60`・usage `0x61`、1 回 32 バイトです(自分のファームの設定で確認してください)。ブリッジ側は `hidapi` などで、たとえば次の 3 バイトを送ります。

| バイト | 内容 |
| --- | --- |
| 0 | 0(Raw HID のレポート ID。環境によっては要らない) |
| 1 | IME の開閉(0=閉、1=開、2=不明) |
| 2 | 入力モード(0〜5、不明は 255。値は 2 章の表) |

ファーム側(QMK)は `raw_hid_receive()` で受け取って、OLED の描画やレイヤー切り替えに使います。

```c
static uint8_t ime_open = 2, ime_mode = 255;   // 2=不明、255=不明

void raw_hid_receive(uint8_t *data, uint8_t length) {
    ime_open = data[1];
    ime_mode = data[2];
    // ここでレイヤーを切り替える・OLED を更新する、など
}
```

ZMK など Raw HID の仕組みが標準で無いファームについては、筆者は確認していません。PC → キーボードの経路は各自で用意してください(この仕様書の範囲外です)。

### 使う前に知っておくこと

- **Windows 専用**で、**mozc-readable を入力方式にしている窓だけ**で値が出ます。公式の Mozc・Google 日本語入力・Microsoft IME には書き出し側がありません。読めない窓は **「不明」** として扱い、キーボード側で「閉」と決め打ちしないでください(誤表示になります)。
- **version 2 では `active` で「いま mozc-readable が使われているか」が分かります**(5-1)。スレッドを TIP の無いレイアウトへ切り替えると `active=0` になることは、CI で実測しています(5-1。ほかの切り替え方法は未検証)。version 1 のブロックは、IME を別の IME に切り替えても最後の状態が残るので、読み手は捨ててください。
- 反映の遅さは、CI の実測で、キーを押してから共有メモリに反映されるまで約 61 ms でした。ブリッジの送信と、キーボード側の描画は別にかかります。
- AppContainer で動くアプリ(UWP など)の窓は、`OpenFileMappingW` では読めず、`NtOpenSection` で名前空間のパスを指定する必要があります(4-4 章)。同梱の例は、この方法に対応していません(通常の窓だけ読めます)。
- インストーラー(MSI)は署名がなく、SmartScreen の警告が出ます。配布は最初の Release が出てからです(ADR-265)。

## 1. オブジェクト名

名前はすべて、対話ユーザーセッションの `Local\` 名前空間にあります。

| 種別 | 名前 | 中身 |
| --- | --- | --- |
| 共有メモリ(ページファイル裏付けのファイルマッピング) | `Local\mozc-readable-ime-<TID>` | 下記の `TipSharedState`(version 3 は 80 バイト、version 2 は 48 バイト。読み手の map サイズは 4-1)。`<TID>` は TIP が動いているスレッドの ID(10 進数) |
| 通知イベント(manual-reset) | `Local\mozc-readable-ime-changed` | 状態が変わるたびに pulse(`SetEvent` の直後に `ResetEvent`) |

- マッピングは **スレッドごと**です(TSF の状態はスレッドごとに独立。ADR-191)。読み手は、読みたい窓の**キーボードフォーカスを持つスレッド**の ID で開きます(前面窓のスレッドとは限りません。UWP は前面が `ApplicationFrameHost` で、入力は別プロセスの `CoreWindow` のスレッドです)。
- マッピングの DACL は、LocalSystem・Administrators・現在のユーザーに全権、`ALL APPLICATION PACKAGES` に読み取りです(`WinSandbox::kSharableFileForRead`)。
- **AppContainer 内のプロセス(UWP など)が作る `Local\` は、`\Sessions\<n>\AppContainerNamedObjects\<AppContainer SID>\` に振り分けられます**。そのため、`OpenFileMappingW("Local\\mozc-readable-ime-<TID>")` では届きません。**`NtOpenSection` で、その名前空間の完全なパスを指定すれば外から読めます**(CI で実測済み。4-4 章)。通知イベント(`...-changed`)も同じ名前空間に振り分けられる見込みですが、未確認です。

## 2. `TipSharedState`(version 8、288 バイト、160〜175 は **EXPERIMENTAL・未リリース**)

リトルエンディアン。構造体の配置は外部インターフェースの一部で、**追記のみ・互換を壊すときは `version` を上げる**取り決めです。

| オフセット | 型 | 名前 | 意味 |
| --- | --- | --- | --- |
| 0 | u32 | `magic` | `0x5A52444D`(メモリ上のバイト列は `4D 44 52 5A`、ASCII の `MDRZ`) |
| 4 | u32 | `version` | 現行は `8`。旧サイズの共有メモリが残っているときの書き出し側は `5`(160 バイト)・`4`(112 バイト)・`3`(80 バイト)または `2`(48 バイト)(3-2)。version 1 は古いビルド(6 章) |
| 8 | u32 | `seq` | seqlock の番号。**書き込み中は奇数** |
| 12 | u32 | `effective_open` | 0/1。Mozc のセッションから見た IME の開閉(入力スコープによる上書き後) |
| 16 | u32 | `effective_mode` | `commands::CompositionMode`(Mozc のセッション) |
| 20 | u32 | `tsf_open` | 0/1。TSF から見える開閉(compartment 相当) |
| 24 | u32 | `tsf_mode` | `commands::CompositionMode`(TSF) |
| 28 | u32 | `thread_id` | 書き出したスレッドの ID(マッピング名の `<TID>` と同じ) |
| 32 | u32 | `process_id` | 書き出したプロセスの ID |
| 36 | u32 | `active` | 1 のとき、この TIP がそのスレッドで有効(Activate から Deactivate まで)。version 1 では `reserved`(0) |
| 40 | u64 | `update_tick_ms` | 最後に**変化を書いた**時の `GetTickCount64()` |
| 48 | u32 | `phase` | 0=組成なし、1=組成中(読みを入力中)、2=変換中(未確定文字列に注目文節〈`annotation == HIGHLIGHT`〉がある) |
| 52 | u32 | `candidate_category` | 0=候補の窓なし、1=`SUGGESTION`、2=`PREDICTION`、3=`CONVERSION`。TIP が実際に表示する対象かの判定(`TipUiElementManager::IsVisible`)を通した結果。UI-less(アプリが候補窓を描く)のときは 0。**値は Mozc の `commands::Category` の数値ではない**(Mozc は `CONVERSION=0`, `PREDICTION=1`, `SUGGESTION=2`)。この表のとおりに読む |
| 56 | u32 | `preedit_utf16_len` | 未確定文字列の **UTF-16 の長さ**(TIP が文書へ書く長さと同じ単位)。`phase=0` なら 0 |
| 60 | u32 | `preedit_cursor` | 未確定文字列内のカーソル位置。**UTF-32 のコードポイント単位**(Mozc の `preedit().cursor()` の単位。直上の項目と単位が違う) |
| 64 | u32 | `key_seq` | TIP が見たキーダウンの通番(下記「`key_seq`」)。ラップする |
| 68 | u32 | `scope_forced_mode` | 入力スコープが 1 つのモードに決めているときの「`CompositionMode` の値 + 1」。0=指定なし。**1(DIRECT)は「IME を閉じる」指定で、`effective_mode` は変わらない**。値は 0〜6 |
| 72 | u32 | `server_ready` | 1=この TIP が Mozc サーバーから応答を受け取れている。0=まだ応答を受けていない、または直近の呼び出しが失敗した。**仮説の段階で、cold の指標かは未確認**(下記) |
| 76 | u32 | `composition_key_seq` | `phase`・`candidate_category`・`preedit_*` の元になった出力を**生んだ打鍵**の `key_seq`(下記「鮮度」) |
| 80 | u32 | `composition_start_count` | **スレッドの公開 `phase`** が 0 から 0 以外になった回数(単調増加、ラップする)。context をまたぐ: フォーカスが別の context に移って戻ると、新しい組成が無くても増えうる。`update_context_id` の変化と並べて読む。`phase=1` が数 ms しか続かず読み手が取りこぼしても、増えた数で分かる |
| 84 | u32 | `submit_end_edit_count` | `OnEndEdit` が SUBMIT を要求した回数。選択範囲が composition の外に出たとき |
| 88 | u32 | `submit_terminated_count` | `OnCompositionTerminated` が SUBMIT を**送ろうとした**回数(送信の失敗も含む)。アプリ側が composition を終わらせたとき |
| 92 | u32 | `revert_count` | `OnEndEdit` が REVERT を要求した回数。composition の範囲が空になったとき |
| 96 | u32 | `submit_other_count` | UI-less のアプリが候補 UI 要素に `Finalize` / `Abort` を呼んだ回数(どちらも SUBMIT として数える。Mozc 自身の候補窓のクリックは数えない) |
| 100 | u32 | `edit_session_fail_count` | `RequestEditSession` が失敗した(または**同期で実行された**編集セッションが失敗を返した)回数。非同期で許可されたセッションが後で失敗しても数えない。`TF_E_SYNCHRONOUS`(Word の回避策が始まる合図)も入る(`diag_flags` の bit0 と並べて区別する) |
| 104 | u32 | `diag_flags` | bit0=スレッドの `use_async_lock_in_key_handler`(一度 `TF_E_SYNCHRONOUS` が返ると真になる。`ActivateEx`/`Deactivate` で落ちる)、bit1=`TipUiHandler::Update` が、`last_output` が TEST_SEND_KEY の応答(`last_output_is_test`)の context を**一度でも**読んだ(一度立つと下がらない。編集セッションごとに `last_output_is_test` は偽へ戻るため、瞬間値では見えない) |
| 108 | u32 | `update_context_id` | `TipUiHandler::Update` が最後に読んだ context(`TipPrivateContext`)の**通番**(プロセス内で 1 から増える。ポインタではなく、解放後に同じ値が再利用されない)。context の同一性の比較にだけ使う |
| 112 | u32 | `prefer_kana_input` | 0/1。**フォーカスのある edit context**(`TipPrivateContext`)の `InputBehavior::prefer_kana_input` の生値。0=ローマ字入力、1=JISかな直接入力。**OSのキーボードロックビット(`GetKeyState(VK_KANA)`)ではなく、Mozc自身が読み書きする入力方式そのもの**。設定ダイアログを開かなくても、`use_romaji_key_to_toggle_input_style=1` のとき `VK_DBE_ROMAN`/`VK_DBE_NOROMAN` の押下だけで反転する(次項、`win32/base/keyevent_handler.cc`) |
| 116 | u32 | `use_romaji_key_to_toggle_input_style` | 0/1。Mozcの設定 `use_keyboard_to_change_preedit_method` の生値。1のとき、**どのスレッド・プロセスのキー入力でも** `VK_DBE_ROMAN`/`VK_DBE_NOROMAN` の押下で `prefer_kana_input` が反転する(この設定キーはシステム/セッション全体のトグルで、スレッド・プロセス単位ではない。ソースのコメント参照) |
| 120 | u64 | `key_sink_focus_tick_ms` | `ITfKeyEventSink::OnSetFocus(TRUE)` が呼ばれた `GetTickCount64()`(この TIP がキーボードフォーカスを持つキーシンクになった時刻)。0=まだ無い。Windows Terminal 等で「フォーカス変更直後の最初の打鍵が TIP に届かない」型の症状を調べるための診断用 |
| 128 | u64 | `key_sink_blur_tick_ms` | `ITfKeyEventSink::OnSetFocus(FALSE)` が呼ばれた時刻。0=まだ無い |
| 136 | u64 | `thread_focus_tick_ms` | `ITfThreadFocusSink::OnSetThreadFocus` が呼ばれた時刻(OS のキーボードフォーカスがこのスレッドに届いた)。0=まだ無い |
| 144 | u64 | `first_key_tick_ms` | `key_sink_focus_tick_ms` を更新したあと、TIP が**最初に数えたキーダウン**(`key_seq` が増えた)の時刻。0=フォーカスの後まだキーが来ていない。キーシンクが前景になるたびに 0 へ戻る |
| 152 | u32 | `key_eaten_count` | `key_seq` が増えたキーダウンのうち、キーシンクが**食べた**(`eaten = TRUE`)数。単調増加でラップ。結果は `OnTestKeyDown` が返したもの(`OnTestKeyDown` を飛ばすホストは `OnKeyDown` のもの)。Windows Terminal 等の「先頭だけ素通り」を、素通りした数で調べるための診断用 |
| 156 | u32 | `key_passed_count` | `key_seq` が増えたキーダウンのうち、キーシンクが**食べなかった**(アプリへ素通りさせた)数。`key_eaten_count + key_passed_count` は、TIP が読み込まれてからの `key_seq` の増分に等しい(`OnTestKeyDown` の食べた結果と `OnKeyDown` の最終結果が食い違う稀な場合を除く) |
| 160 | u32 | `last_cmd_nonce` | **EXPERIMENTAL(version 8、未リリース)**。6-5 の直接actuationコマンドで、この TIP が最後に処理した要求の nonce(要求側がメッセージの wparam に乗せた値)。0=まだ1件も処理していない |
| 164 | u32 | `last_cmd_result` | **EXPERIMENTAL(version 8、未リリース)**。`last_cmd_nonce` の要求の結果。0=`kNone`(未処理)、1=`kApplied`(適用済み。実キーと同じ `TURN_ON_IME`/`TURN_OFF_IME`/`SWITCH_COMPOSITION_MODE` の server round trip が完了し、`effective_open`/`tsf_open` 等はこの書き込みより前に反映済み)、2=`kNoFocusedContext`(このスレッドにフォーカス中の `ITfContext` が無い)、3=`kSendCommandFailed`(server round trip 自体が失敗、または edit session が得られなかった)、4=`kReservedBitsSet`(要求の予約ビットが 0 でなかったため何もしていない) |
| 168 | u64 | `cmd_window_handle` | **EXPERIMENTAL(version 8、未リリース)**。6-5 の直接actuationコマンドを送る宛先の `HWND`(値をそのまま u64 にしたもの)。0=まだ窓が無い(未アクティベート、または作成失敗) |
| 176 | u64×6 | `open_change_qpc[i]` | 経路 i(下の表)が `tsf_open` を最後に変えた時の `QueryPerformanceCounter()`。0=まだ無い。Windows 10 以降の QPC はシステム全体で一貫するので、別プロセスの `QueryPerformanceCounter()` と比べられる(周波数は `QueryPerformanceFrequency()` で読み手が取る) |
| 224 | u32×6 | `open_change_count[i]` | 経路 i が `tsf_open` を**実際に変えた**回数(単調増加、ラップする)。呼ばれた回数ではない |
| 248 | u32×6 | `open_change_key_seq[i]` | 経路 i の最後の変化を生んだ打鍵の `key_seq`。経路 0(Mozc の応答)ではその応答を生んだ打鍵の番号(非同期の編集セッションでも、後の打鍵の番号にならない)。ほかの経路では変化の時点の `key_seq` |
| 272 | u32 | `open_change_last_open` | bit i = 経路 i の最後の変化が開(1)か閉(0)か |
| 276 | u32 | `set_open_fail_count` | 経路 0 で `tsf_open` を変えた後の、開閉の compartment への書き込み(`TipStatus::SetIMEOpen`)が失敗した回数。共有メモリの `tsf_open` は書き込みの前に出るので、失敗すると compartment と食い違う(次のフォーカスで経路 2 が compartment の値に戻す) |
| 280 | u32 | `set_open_last_hresult` | その最後の失敗の HRESULT |
| 284 | u32 | `reserved_v8` | 0 |

経路(`open_change_*` の添字 i、`TipOpenCloseCause`):

| i | 経路 | 入口 |
| --- | --- | --- |
| 0 | Mozc の応答 | `TipInputModeManager::OnReceiveCommand`(`VK_IME_ON`/`VK_IME_OFF` など、TIP のキーシンクに届いたキーを Mozc が処理した結果) |
| 1 | compartment の外からの変更 | `OnChangeOpenClose`(OS・ctfmon・アプリ・他の TIP が開閉の compartment を書いた。**漢字キー〈`VK_KANJI`〉は OS の IME のホットキーなのでここ**: キーシンクに届かず `key_seq` も増えない。CI run 47963200048 で確認) |
| 2 | フォーカス時の読み直し | `OnSetFocus` |
| 3 | 有効化 | `OnInitialize`(`ActivateEx`) |
| 4 | TIP 自身の UI | 言語バーの項目のクリックが compartment を書いた(書く間スレッドに印を立て、経路 1 から外す。compartment の通知が書き込みと同期で来る前提) |
| 5 | 再変換 | 選択が空の再変換が IME を開いた |

- 全体は 288 バイト。version 8 の追記(160〜287)は、直接actuationの u32×2(160〜167)→u64×1(168〜175)、開閉の経路の u64×6(176〜223)→u32×12(224〜271)→u32×4(272〜287)の順。version 5 までの 160 バイトは `update_tick_ms`〈u64〉がオフセット 40 で 8 の倍数、version 3 の追記の u32×8 が 48〜79、version 4 の追記の u32×8 が 80〜111、version 5 の追記が 112〜159(version 5 内は u32×2(112〜119)→u64×4(120〜151)→u32×2(152〜159))。暗黙の詰め物なし、どのブロックも 8 の倍数のオフセットに揃う。今後の追記は 288 から始め、u64 は 8 の倍数のオフセットに置く。参考: Python は `struct.Struct("<10IQ16I2I4Q2I2IQ6Q12I4I")`(= 288、先頭 176 バイトだけなら `<10IQ16I2I4Q2I2IQ`、version 5 だけなら `<10IQ16I2I4Q2I` = 160、version 4 だけなら `<10IQ16I` = 112、version 3 だけなら `<10IQ8I` = 80)。
- **version 5 のうち `prefer_kana_input`・`use_romaji_key_to_toggle_input_style`(オフセット 112〜119)は状態です**(診断用カウンタではない)。`effective_mode` などと同様に、**変化したら通知イベントを pulse します**(同じ version 5 の他の項目や version 4 の項目と違い、打鍵のたびには書かれない——`prefer_kana_input` が実際に反転したときだけ書く)。`active == 0` のときは無視してください。**段階1(ADR-287, awase)はこの項目を観測専用として使い、belief/actuation の判断には混ぜません**——OSのロックビット(`GetKeyState(VK_KANA)`)との食い違い・遅延を実機で集めるためです。
- **version 5 のうちフォーカス時刻(オフセット 120〜151)とキーの食べた/素通り数(オフセット 152〜159)は診断用**です。時刻はすべて `GetTickCount64()`、カウンタは単調増加でラップし、**変化したときだけ書き、通知イベントは pulse しません**。`active == 0` のときは無視し、`Deactivate` でもカウンタは 0 に戻しません。読み手は、自分が打鍵を送った時刻と並べて「その打鍵が、TIP がキーを受け取る側になる前だったか」(フォーカス時刻)、自分の打鍵の前後で差を取り `Δkey_seq == Δeaten + Δpassed` のうち何打鍵が食べられ何打鍵が素通りしたか(キー数)を調べます。
- **version 8 の開閉の経路の項目(オフセット 176〜287)は診断用**です。`tsf_open` の変化と同じ書き込みで書かれます(`tsf_open` の変化が pulse するので、項目そのものは pulse しません。書き込みの失敗の数だけは単独で書き、pulse しない)。読み手は、自分が IME のキーを送る前後で経路ごとの回数の差を取り、「誰が開閉を変えたか」「閉じてすぐ開き直されたか」(2 回の読みの間に 2 回変わっても回数で分かる。時刻は経路ごとに最後の 1 回だけ)を調べます。`active == 0` のときは無視し、`Deactivate` でも 0 に戻しません。
- **version 4 の項目(オフセット 80〜111)は診断用**です(「ひらがなにはなるが変換候補にならない」型の症状を調べるため。Windows Terminal で観測)。カウンタはすべて単調増加でラップし、**変化したときだけ書き、通知イベントは pulse しません**。`active == 0` のときは他の項目と同じく無視し、`Deactivate` でもカウンタは 0 に戻しません(スレッドの通算)。読み手は差を取って使います。
- **version 8 のうち `last_cmd_nonce`・`last_cmd_result`(オフセット 160〜167)は状態です**(診断用カウンタではない)。6-5 の直接actuationコマンドの完了を表すので、**変化したら通知イベントを pulse します**。`cmd_window_handle`(オフセット 168〜175)は診断用で、作成・破棄のたびに書きますが pulse しません(読み手は宛先を知るためにどうせブロックを読む必要があるため)。詳細は 6-5。
- 48 バイトまでの意味は version 2 と同じです。

### 入力モードの値(`CompositionMode`、Mozc の `protocol/commands.proto`)

| 値 | 名前 | 意味 |
| --- | --- | --- |
| 0 | `DIRECT` | 直接入力(IME が閉じているときの値) |
| 1 | `HIRAGANA` | ひらがな |
| 2 | `FULL_KATAKANA` | 全角カタカナ |
| 3 | `HALF_ASCII` | 半角英数 |
| 4 | `FULL_ASCII` | 全角英数 |
| 5 | `HALF_KATAKANA` | 半角カタカナ |

### version 3 の項目の読み方

- **`active == 0` のときは、他の項目をすべて無視してください**(必須)。IME を切り替えたあとも古い値が残りうるためです。書き出し側は `Deactivate` で `phase`・`candidate_category`・`preedit_utf16_len`・`preedit_cursor`・`scope_forced_mode`・`composition_key_seq` を 0 に落とします(`key_seq` は残す)。
- **`key_seq`**: `TipKeyeventHandler::OnTestKeyDown` と `TipTextService::OnPreservedKey` の**関数の入口**(中の早期 return より前)で +1 します。`OnKeyDown` は、直前の `OnTestKeyDown`/`OnPreservedKey` で数えていないときだけ数えます(`OnTestKeyDown` を呼ばずに `OnKeyDown` だけを呼ぶホストがある。実機の Windows Terminal で、`OnTestKeyDown` だけを数える版は `key_seq` が 0 のままだった。食べたキーを 2 回数えないため、数えた印を `OnKeyDown` で消す)。IME が閉じていて TIP が食べないキーでも進みます。**打鍵のたびに毎回書かれます**(値が変わらないキーでも進む)が、通知イベントは pulse しません(3-1)。送ったキーの数と完全には一致しません: ①アプリが同じキーで `TestKeyDown` を複数回呼ぶと重複して数える、②`TestKeyDown` なしで `KeyDown` を直接呼んだ場合は `OnKeyDown` が数える(Windows Terminal はこの型と見られる。CI では再現できず実機で確認)、③IME 自身が送る BackSpace(`VKBackBasedDeleter`)が入りうる。③`#8` 以後は、アプリが `TestKeyDown` の結果を見ずに(食べなかったキーにも)`KeyDown` を呼ぶと、そのキーは `TestKeyDown` と `OnKeyDown` の両方で数えて**二重**になりうる(EDIT では二重にならないことを CI で確認。他のホストは未確認)。④`OnTestKeyDown` が食べたのに `OnKeyDown` が来なかったキーの印は、次の同じキーの `OnKeyDown` を 1 回数え損ねる(印はキーの VK を持ち、別のキーには影響しない)。`OnPreservedKey` が `OnKeyDown` を内部で呼ぶので、そこでは印が自動で消える。これらは**実測が済んでいません**。目安として使ってください。
- **鮮度**: `key_seq` は編集セッションの外で進み、組成の項目は編集セッションの末尾で書かれるので、`key_seq` だけでは組成の項目が反映済みか分かりません。`composition_key_seq` は、組成の項目の元になった出力を生んだ打鍵の番号です(公開した時点の `key_seq` ではない。非同期の編集セッションや、打鍵と無関係の更新でずれないため)。打鍵に由来しない出力(言語バー、アプリによる組成の打ち切りなど)は直前の値を引き継ぎます。読み手は、**`(int32_t)(composition_key_seq - 自分が送った打鍵の番号) >= 0` のときだけ組成の項目(`phase`・`candidate_category`・`preedit_*`)を採ってください**。u32 の差を符号付きにする書き方で、ラップを越えても正しく比較できます。「自分が送った打鍵の番号」は、読み始めた時点の `key_seq` に送った数を足して作ります(上記のずれがあるため目安)。
- 値は TIP が編集セッションの中で公開した時点の状態です。Word の回避策などで編集セッションが非同期になると、受け取りと公開の間にアプリがロックを与えるまでの遅れが入ります。
- **`scope_forced_mode`**: 入力欄(パスワード欄など)が入力モードを指定していることの IME 自身の申告です。打鍵では消えません。1(DIRECT)は IME を閉じる指定で、`effective_mode` はそのまま(`effective_open` が 0 になる)。「いま食い違っている」は、読み手が `effective_*` と `tsf_*` から導いてください。
- **`server_ready`**: 実測で採否を決める項目です(ADR-267 D10)。「1 の間は最初のキーが落ちず、0 の間は落ちる」という差が出なければ、cold の指標ではないとして項目を外します。実測前は、表示と記録のみに使ってください。
- **組成の状態はスレッドの `ITfContext` ごとの値**ですが、共有メモリはスレッドごとに 1 ブロックです。同じスレッドの別の context へフォーカスが移ったときは、移った先の context の値(管理外の context なら組成なしの 0)に書き換わります(フォーカス移動の更新の経路で書く)。移る前の context の組成が残っている場合、その context に戻るまで共有メモリには出ません。`composition_key_seq` は移った先の context が最後に処理した打鍵の番号です。

### どちらの `*_open` / `*_mode` を使うか

- `effective_*` は、入力スコープ(パスワード欄など)による上書きの**後**の値です。
- `tsf_*` は、TSF の compartment 相当の値です。awase の belief は compartment 相当なので、awase は `tsf_*` を既定にする予定です(awase の ADR-265 D3)。両者が食い違うとき(パスワード欄など)の扱いは、実測してから決めます。

## 3. 書き込み側の動作(version 3)

- マッピングは、そのスレッドで最初に書き出しが要るときに作られます。**`magic` は最後に(メモリバリアの後で)書きます**。したがって `seq == 0` は「未公開」で、`magic` が正しくても中身はまだ有効ではありません。
### 3-1. 書く判定と pulse する判定は別

- **書くかどうか**は、公開する全項目(`key_seq` を含む)の比較です。どれかが変わったときだけ書き、変化が無ければ `seq` も進めません(フォーカス移動やクリックのたびに呼ばれるが、ほとんどは無変更のため)。
- **通知イベントを pulse するかどうか**は、状態の項目(`active`・`effective_*`・`tsf_*`・`phase`・`candidate_category`・`scope_forced_mode`・`server_ready`・version 5 の `prefer_kana_input`・`use_romaji_key_to_toggle_input_style`)の変化だけです。`preedit_utf16_len`・`preedit_cursor`・`key_seq`・`composition_key_seq` と、version 4 の項目(80〜111)・version 5 のフォーカス時刻とキー数(120〜159)・version 8 の open-change と compartment 書き込み失敗の項目と `cmd_window_handle`(168〜287)だけが変わったときは書きますが pulse しません(打鍵のたびに起こされるのを避けるため)。これらは、状態の変化で起きたときに読み直すか、自分の打鍵の後に読んでください。最初の書き込みは常に pulse します。
- したがって **`update_tick_ms` は「最後に書いた時刻」であり、生存の印ではありません**。
- 書き込みの手順: `seq` を +1(奇数)→ 項目と `update_tick_ms` を書く → `seq` を +1(偶数)。どちらの +1 も全バリア(`InterlockedIncrement`)。
- 組成の項目(`phase`・`candidate_category`・`preedit_*`・`composition_key_seq`)は、TIP が UI を更新する地点(`TipUiHandler::Update`、編集セッションの末尾)で書きます。`key_seq` は打鍵の入口で、`scope_forced_mode` は入力モードの更新(フォーカス移動・入力スコープの変化)で書きます。

### 3-2. 旧サイズの共有メモリが残っているとき

長寿命のプロセスは旧 DLL のまま 48・80・112・160 バイトのセクションを作り続けるので、新旧が同時に存在します。同名のセクションが旧サイズで残っていて 288 バイトで map できないとき、書き出し側はまず 160 バイトで map し直して **`version = 5` として最初の 160 バイトだけ**を書き、160 バイトでも map できなければ 112 バイトで map し直して **`version = 4` として最初の 112 バイトだけ**を書き、112 バイトでも map できなければ 80 バイトで map し直して **`version = 3` として最初の 80 バイトだけ**を書き、80 バイトでも map できなければ **`version = 2` として最初の 48 バイトだけ**を書きます(どちらもそれ以降には触れない)。version 4 の項目(または version 3 の項目)は出しません。(version 5 は 144 バイト・152 バイトという中間サイズで出たことが無いので、そのサイズへのフォールバックは存在しません。)
- `active` は、`TipTextService::ActivateEx` の**成功した末尾**(実際の開閉・モードを書いた後)で 1、`Deactivate()` の(アンロード済みかの検査の直後)で 0 になります。`ActivateEx` が途中で失敗したときは 1 になりません。有効にする直前に 0 を書き、組成の項目と `diag_flags` の bit0 を落とします(前回の有効化の値を見せない)。
- スレッドが終わるか DLL が外れるとビューとハンドルが閉じられ、**最後のハンドルが閉じるとマッピングは消えます**。

## 4. 読み手の規約

### 4-1. 読み方(seqlock)

```text
open  = OpenFileMappingW(FILE_MAP_READ, FALSE, "Local\mozc-readable-ime-" + tid)
view  = MapViewOfFile(open, FILE_MAP_READ, 0, 0, 48)   # まず 48 で map し、version を読む
if view.version >= 3: map し直す(version 3 は 80、version 4 は 112、version 5 は 160、version 6 は並びが2通りあるので読まない〈6-5〉、version 8 以上は 288)   # 固定サイズで map すると小さいブロックが読めない
loop (数回まで):
    seq1 = acquire_load(view.seq)
    if seq1 is odd: retry                  # 書き込み中
    copy = volatile_read(view[0..size])     # size = 48(version 2)/ 80(version 3)/ 112(version 4)/ 160(version 5)/ 288(version 8)。中身は 1 回だけ読む
    fence(acquire)
    seq2 = load(view.seq)
    if seq1 == seq2: accept copy; break     # 一致したときだけ採る
    retry
UnmapViewOfFile; CloseHandle                # 読むたびに閉じる(ハンドルを持ち続けない)
```

- **ハンドルを持ち続けない**: 読むたびに Open → Map → 読む → Unmap → Close します。持ち続けると、書き出し側のプロセスが終わった後も古いブロックが残ります。
- **map サイズ**: 「サイズ 0(セクション全体)で map する」か、「48 で map して `version` を読み、`version == 4` なら 112、`version == 5` なら 160、`version >= 8` なら 288(`version == 6`・`7` は読まない、6-5)、`version == 3` なら 80 で map し直す」(`version >= 5` で 160 だけ読む読み手は、version 8 のブロックでも先頭 160 バイトの意味が同じなのでそのまま動きます)のどちらかにしてください。固定サイズで map すると、小さいブロックの開閉・モードまで読めなくなります。**version 3 の読み手(80 バイトだけ map して読む)は、version 4 のブロックでも先頭 80 バイトの意味が同じなのでそのまま動きます**(`version` を `>= 3` で判定している限り。`== 3` で判定する読み手は version 4 を捨てます)。書き出し側が旧サイズのセクションを見つけたときの `version` は 3(80 バイト)または 2(48 バイト)です(3-2)。
- Rust では `read_volatile` と `fence(Ordering::Acquire)` が要ります。

### 4-2. 受け入れ条件(すべて満たしたときだけ「読めた」とする)

1. `magic == 0x5A52444D`。
2. `version >= 2`(**version 1 のブロックは捨てる**。version 1 には `active` が無く、IME を切り替えた後も最後の状態が残るため。下の 5-1)。
3. `seq` が偶数で、seqlock の読みが一致した。`seq == 0` は「未公開」(作った直後で、まだ最初の書き込みが無い)なので捨てる。
4. `process_id` が、対象の窓のプロセスの PID と一致する(**スレッド ID は再利用される**ので、別プロセスの新しいスレッドが同じ番号になると古いブロックを読んでしまう)。
5. `active == 1`。0 のときは、その窓では mozc-readable が使われていないので「不明」として扱う(**version 3 の項目も、すべて無視する**)。

### 4-3. 通知イベント

- `Local\mozc-readable-ime-changed` は **pulse** です。待っている間に別の処理で忙しかった読み手は取りこぼします。**起きるたびに、読みたいスレッドのブロックを読み直してください**(イベントは「読み直す合図」にだけ使う)。
- manual-reset のイベントを `SetEvent` の直後に `ResetEvent` するので、待っている全員が起きます。

### 4-4. AppContainer(UWP など)の窓を読む

対象のプロセスが AppContainer で動いているとき、共有メモリは次の名前で作られます(名前に `Local\` は付かない)。

```text
\Sessions\<セッション番号>\AppContainerNamedObjects\<AppContainer SID の文字列>\mozc-readable-ime-<TID>
```

読み手は `NtOpenSection`(`SECTION_MAP_READ`)でこのパスを開き、`NtMapViewOfSection` か、得たハンドルを `MapViewOfFile` に渡して読みます。以降の seqlock の手順・受け入れ条件は同じです。

- **実測**: GitHub Actions(windows-2025)で、AppContainer 内で動かした窓(`ReadableCiHost`)のブロックを、AppContainer の外のプロセスから `NtOpenSection(\Sessions\2\AppContainerNamedObjects\S-1-15-2-…\mozc-readable-ime-1908)` で開き(NTSTATUS `0x00000000`)、開閉・モードが入力のたびに期待どおりに変わることを確認しました(mozc-readable の `readable` ブランチ `dbba777`、run `39097062197`)。
- **SID の取り方(実測済み)**: 読み手は、対象の窓のプロセスの pid から、`OpenProcess`(`PROCESS_QUERY_LIMITED_INFORMATION` = 0x1000)→ `OpenProcessToken`(`TOKEN_QUERY` = 8)→ `GetTokenInformation`(`TokenIsAppContainer` = 29 で AppContainer かを確かめ、`TokenAppContainerSid` = 31 で SID を取る)→ `ConvertSidToStringSidW` で SID の文字列を得ます。セッション番号は `ProcessIdToSessionId` です(参照実装: mozc-readable の `readable/ci/drive_foreground.py` の `appcontainer_sid()` と `open_ac_section()`)。上の run では、パスの SID が、AppContainer を起動した側が出した SID と一致しました。
- **未確認**: 昇格していない通常ユーザーのトークンで、同じ手順が通るか(CI のランナーは管理者で、昇格済みとみなせる)。通知イベント(`...-changed`)が同じ名前空間にあるかどうかも未確認です。
- 取れなかったとき(権限・SID が取れない)は、その窓を「不明」として扱ってください。

### 4-5. 古い値への備え

- `update_tick_ms` の新しさでブロックの生死を判定しないでください(変化が無ければ書かないため、長く変わらない窓が「古い」と誤判定される)。生存は `process_id` の照合と、`active` で見ます。

## 5. 既知の限界

### 5-1. IME を切り替えたときの `active`(CI で実測、条件つき)

version 1 の書き出し側は、TIP の無効化(Win+Space で同じスレッドの IME を MS-IME などへ切り替える)で何も書かず、マッピングはスレッドが生きている限り最後の値(例: 開・ひらがな)のまま残る見込みでした(ソースの読み取り、未実測)。

version 2 は、`active`(Activate で 1、Deactivate で 0)でこれを区別します。CI は、`active=1` を Hard、スレッドを英語レイアウトへ切り替えたあとの `active=0` を Soft で確認します。

**実測**(GitHub Actions、windows-2025。mozc-readable の run 39098693442 以降): `ActivateKeyboardLayout`(英語 `00000409`)で、そのスレッドを TIP の無いレイアウトへ切り替えると、8 秒以内に `active=1` → `active=0` になりました。

**条件と未検証**: 「アプリウィンドウごとに異なる入力方式を設定する」がオフ(既定)のとき、この切り替えは**セッション全体に効き**、あとに起動するプロセスにも TIP が付かなくなります(CI の検証はこのため、切り替えを専用のジョブの最後に置いています)。Win+Space など、ほかの切り替え方法のときと、その設定がオンのときの挙動は測っていません。

### 5-2. 最初の書き込みの前

`magic` は最後に書かれるので、マッピングができた直後で `magic` がまだ 0 のブロックは、受け入れ条件 1 で捨てられます。version 1 では `magic` が先に書かれ、中身が 0(閉・`DIRECT`)の状態を「閉・直接入力」として読んでしまう余地がありました。受け入れ条件 3(`seq == 0` は捨てる)は、どちらの版でも守ってください。

### 5-3. 信頼境界は同一ユーザー

同じセッションのどのプロセスでも、TIP より先に同名のマッピングを作れば値を偽れます(TIP は既存のものを開いて書きます)。同一ユーザーの攻撃者は他の手段もあるため、脅威としては許容します。

### 5-4. 取れる情報

- 開閉と 6 つの入力モードに加え、version 3 で組成の段階(`phase`)・候補の種類(`candidate_category`)・未確定文字列の長さとカーソル位置を出します。**未確定文字列の中身・候補の数・選択位置は出しません**(パスワード欄の組成も 0 にはしません。同一ユーザーのプロセスは信頼境界の内側として扱う。ADR-267 D3)。
- **新しいプロセスの最初の打鍵が落ちる**ように見えた件は、mozc-readable の不具合ではありませんでした。CI で、コンソールの python プロセスを並行して起動すると、その**コンソール窓が前面を奪い、キーが別の窓に行って**いました(公式の無改造 Mozc でも同じ。mozc-readable の run 39104699356: 単独で起動した新しいプロセスでは、公式 12/12・mozc-readable 12/12、窓を出して 0.5 秒後でも最初の ON キーが効く。並行起動したときの失敗はすべて、キーを送る瞬間に別の窓が前面にあった)。検証スクリプトで新しいコンソール窓を作らないようにして解消しました。
- **Chrome だけ**、新しいページで最初の IME ON キーが 1 回目は効かない現象が、CI で繰り返し出ています。確認できた run(1 回目は無効で、8 秒後の再送で有効: 39091429374・39105209924・39105589162。3 回〈約 24 秒〉とも無効: 39104994181・39105396367)。前面は Chrome のままで(キーが別の窓に行ったわけではない)、コンソール窓の対策(`-NoNewWindow`)の前後で変わりません。Chrome の TSF が最初の IME ON のときに文脈を初期化する間はキーが効かない、という awase の既知の挙動(BUG-002)と整合しますが、同じ原因とは確認していません。また、公式の Mozc を Chrome で試してはいないので、mozc-readable に固有かどうかも未確認です。Chrome の窓を読む側は、最初の ON が少し遅れて見えうる、と考えてください。

## 6. version 1 との違い(古いビルドを読む場合)

version 2 で変わったのは次の 3 点です(`readable` の `aa228f6`)。

- `reserved`(オフセット 36)が `active` になった。
- 変化の判定が `active` を含む全体の比較になった。
- `magic` を最後に書くようになった(`seq == 0` が確実に「未公開」を表す)。

version 1 のブロックを読む場合は、`active` が無いので「いま使われているか」を判別できません。このため、**version 1 は捨ててください**(受け入れ条件 2)。

## 6-2. version 2 から version 3 へ

- 追記のみです(オフセット 48〜79 に u32×8)。0〜47 の意味は変わりません。`version` は 3、サイズは 80 です。
- version 2 の読み手は、48 バイトで map して読み続ければ動きます(`version` が 3 でも)。

## 6-3. version 3 から version 4 へ

- 追記のみです(オフセット 80〜111 に u32×8)。0〜79 の意味は変わりません。`version` は 4、サイズは 112 です。
- version 3 の読み手は、80 バイトで map して読み続ければ動きます(`version >= 3` で判定している場合)。CI(`verify.ps1` の state の節)が、version 3 の読み手(`reader.py`)で version 4 のブロックが読めることを確かめます。

## 6-4. version 4 から version 5 へ

- 追記のみです(オフセット 112〜159、48 バイト)。0〜111 の意味は変わりません。`version` は 5、サイズは 160 です。
- version 4 の読み手は、112 バイトで map して読み続ければ動きます(`version >= 4` で判定している場合)。version 3 の読み手(80 バイト)も同じです。
- 中身は3グループ、**状態を先、診断専用を後**に並ぶ: `prefer_kana_input`・`use_romaji_key_to_toggle_input_style`(オフセット112〜119、状態として扱い変化したら pulse します、2章参照)→ キーボードフォーカスの時刻4つ(120〜151、診断専用)→ `key_eaten_count`・`key_passed_count`(152〜159、診断専用)。
- **経緯(2026-11-04 の統合)**: version 5 は一度もリリースされていません。この版の内容は、同日まで `readable` ブランチ上で短期間だけ別々の未リリース版として存在していました——(旧)version 5(144バイト、キーボードフォーカスの時刻のみ、2026-10-21 起案)・(旧)version 6(152バイト、キー数のみ、2026-11-01 起案)・(旧)version 7(160バイト、入力方式のみ、2026-11-04 起案、awase の BUG-106/ADR-287 由来)。どの版も GitHub Release には出ておらず(実際にリリースされた最後の版は version 4、`v3.35.6354-readable.1`)、保存すべき互換性が無かったため、最初のリリース前に1つの version 5 へ統合し、ついでに「状態(pulseする)を先、診断専用(pulseしない)を後」という読みやすい順に組み直しました(旧版では歴史的な追記順のまま、状態の `prefer_kana_input` 等が末尾に来ていた)。7章の変更履歴も、旧3版のエントリをこの1件にまとめています。

## 6-5. version 5 から version 8 へ(2つの未リリースの「version 6」をまとめた版)

- **version 6・7 は欠番**: 未リリースのまま、同じ「version 6」で並びが違う2つの実験ビルドが出回った——直接actuation(176 バイト、160〜175 に nonce/結果/宛先、mozc-readable `exp/direct-actuation-channel`)と、開閉の経路(272 バイト、160〜271 に経路ごとの回数・時刻、`feat/shm-open-close-counts`)。読み手は version だけでは見分けられず、実機で awase が開閉の経路の QPC を nonce/結果/宛先として読み違えた(2026-12-17、dragonflyg4)。version 8 で両方を1つの並びにまとめ、`version == 6` のブロックはどちらの並びか分からないものとして扱う(version 7 は 2026-11-04 に別の未リリース版〈160 バイト、入力方式〉が短期間使っていたので飛ばした)。
- 直接actuationの 160〜175 は、awase `exp/mozc-direct-actuation` の読み手(`version >= 6` で 176 バイトを読む)がそのまま読めるように、176 バイト版と同じ位置に置いた。開閉の経路は 176〜287 へ移した(272 バイト版の 160〜271 から +16)。
- 新しい DLL は、176・272 バイトの古いセクションに出会っても「version 6」としては書かない(version 5 のサイズへ戻って version 5 として書く。3-2)。

### 6-5-1. 直接actuationコマンド(160〜175、**EXPERIMENTAL・未リリース**)

- 追記のみです(オフセット 160〜287、128 バイト)。0〜159 の意味は変わりません。`version` は 8、サイズは 288 です。
- version 5 の読み手は、160 バイトで map して読み続ければ動きます(`version >= 5` で判定している場合)。version 4 以前の読み手も同様に、自分の版のサイズで読み続けられます。
- **この版は共有メモリ自体を actuation の入口にはしません**。要求(awase → TIP)は、別の経路(登録ウィンドウメッセージ、下記)で送ります。共有メモリに追記したのは、その要求の**結果**(`last_cmd_nonce`/`last_cmd_result`)と、要求を送る**宛先**(`cmd_window_handle`)だけです。読み手(=この窓口を使う awase 自身)が自分の `thread_id`/`process_id` の正しいブロックから `cmd_window_handle` を読めば、`FindWindow` 等の列挙なしに宛先が分かります。
- **要求の送り方(ウィンドウメッセージ、`mozc::kDirectActuationMessageName` を `RegisterWindowMessage` した値)**:
  - 送り先: そのスレッドの `cmd_window_handle`。`PostMessage`(`SendMessage` ではない。TIP 側のメッセージループが同じスレッドで動くため、別プロセスから `SendMessage` すると実質ブロックする恐れがあるのを避ける)。
  - `wparam`: nonce(0 以外の u32。下位 32 ビットだけを見る)。読み手(awase)は、送るたびに違う値を使い、`last_cmd_nonce` がその値になるまで待つ。
  - `lparam`: bit0 = `desired_open`(0=IME を閉じる、1=IME を開く。開くときは、そのスレッドの**いまの変換モードを保ったまま**開く)。bit1〜31 は予約(0 でなければ `kReservedBitsSet` になり、何もしない)。下位 32 ビットだけを見る(WOW64 越しに 32bit の受け手へ届くときに上位ビットが保証されないため)。
  - 受け手(TIP)は、実キーが `VK_DBE_*` などを処理するときと**同じ** `TURN_ON_IME`/`TURN_OFF_IME`/`SWITCH_COMPOSITION_MODE` の server round trip(`TipEditSession::SwitchInputModeAsync`)を使います。別の簡略ルートは用意しません(実キーとの振る舞いの食い違いを避けるため)。
  - 結果は `last_cmd_result`(`kApplied`/`kNoFocusedContext`/`kSendCommandFailed`/`kReservedBitsSet`)に、**要求が起こした `effective_open`/`tsf_open` 等の変化がすべて書き込まれたあと**に書かれ、変化を pulse します(2章参照)。読み手は、通知イベントで起きるか `last_cmd_nonce` をポーリングし、自分の nonce になった時点で `effective_open`/`tsf_open` も最新だと見なせます。
  - **投げっぱなしで確認しない開ループとの違い**: 実キーを模した `SendInput` 等では「送った」ことしか分からず、TIP が実際に受け取り処理したかは別途ポーリングで推測するしかありません。この経路は、TIP 自身が「この nonce の要求をどう処理したか」を書き戻すので、**要求ごとに成否が確定します**(閉ループ)。ただし `TF_ES_ASYNCDONTCARE` の edit session は本当に非同期になる場合があり、`last_cmd_result` が付くまでの遅延は未実測です。
- **未実測・未検証(実機での動作確認はまだ無い)**:
  - cmd_window_handle 経由の `PostMessage` が実際に届くまでの遅延。
  - `TF_ES_ASYNCDONTCARE` が実際に非同期側へ回る頻度と、そのときの `last_cmd_result` までの遅延分布。
  - 複数の要求を連続で投げたときの順序保証(TSF の edit session のキューイングに依存、未調査)。
  - AppContainer の窓(4-4)への `PostMessage` が UIPI を越えて届くか(`ChangeMessageFilter` は要求元が同一セッションの通常ユーザーであることまでしか保証しない)。
- **実装**: mozc-readable `exp/direct-actuation-channel` ブランチ(`src/win32/tip/tip_state_publisher.{h,cc}`・`tip_edit_session.{h,cc}`・`tip_text_service.cc`・`src/base/const.h`)。対応する awase 側のクライアントは awase `exp/mozc-direct-actuation` ブランチ。どちらも **develop/readable へはまだマージしていません**(実験運用で様子を見てから判断)。

### 6-5-2. 開閉を変えた経路(176〜287)

- 動機(awase の ADR-298 段階 0、BUG-247): GJI × Edge で、Ctrl+無変換(`VK_IME_OFF`)を送っても IME が閉じないことがある。共有メモリは最新の状態だけを持つので、
  「閉が TIP に届かなかった」「Mozc が閉じた後に誰かが開き直した」「Mozc は閉じたが compartment への書き込みが失敗した」を区別できなかった。
  経路ごとの回数・最後の時刻・打鍵の通番と、書き込みの失敗の数で区別する。
- version 5 は単独でリリースされていない(GitHub Release の最後は version 4)が、CI のビルドが 160 バイトのセクションを作っている可能性があるので、統合せずに version を上げた。

## 7. 変更履歴

| 日付 | 内容 |
| --- | --- |
| 2026-10-18 | 初版。version 1(現行実装)と version 2(予定)を記述。自作キーボード向けの使い道と最小例を追加 |
| 2026-10-18 | version 2 が `readable` の `aa228f6` に入ったため、「予定」を実装済み(CI 確認中・リリース前)に改める。`reserved` は `active` に |
| 2026-10-18 | 5-1: `active=0` を CI で実測(run 39098693442 以降)した結果と条件を書く。5-4: 「最初の打鍵が落ちる」の原因を、検証スクリプトのコンソール窓が前面を奪っていたこと(run 39104699356)に直し、Chrome だけに残る現象を別に書く |
| 2026-10-18 | version 3(80 バイト、ADR-267)を追加: `phase`・`candidate_category`・`preedit_utf16_len`・`preedit_cursor`・`key_seq`・`scope_forced_mode`・`server_ready`・`composition_key_seq`。書く判定と pulse の判定を分離。読み手の map サイズの規約を追加。実装中・CI 未確認 |
| 2026-10-19 | version 4(112 バイト)を追加: 診断用のカウンタ(`composition_start_count`・SUBMIT/REVERT の入口別・`edit_session_fail_count`)・`diag_flags`・`update_context_id`。実機の Windows Terminal で `phase=0` が数秒続く症状(1 打鍵ごとに確定される疑い)を調べるため。CI 確認前 |
| 2026-10-21〜2026-11-04 | (統合により以下の 2026-11-04 の1件に置き換え)version 5(144バイト、フォーカス時刻)→ version 6(152バイト、キー数)→ version 7(160バイト、入力方式)の順に起案したが、いずれも未リリースのまま次の版に追い越された |
| 2026-11-04 | **version 5(160 バイト)を追加・統合**: キーボードフォーカスの時刻(`key_sink_focus_tick_ms`・`key_sink_blur_tick_ms`・`thread_focus_tick_ms`・`first_key_tick_ms`、実機の Windows Terminal で「フォーカス変更直後の最初の打鍵が TIP に届かず素通りする」症状を調べるため)・`key_eaten_count`・`key_passed_count`(実機で、IME ON から 137ms 後の `da`〈Chrome〉の `d`/`a` のどちらが素通りしたかを `key_seq` では区別できなかったため)・`prefer_kana_input`・`use_romaji_key_to_toggle_input_style`(dragonflyg4 の実機〈Windows Terminal、Mozc Readable運用中〉で、awase が送った romaji "to" の瞬間だけ JIS かな配列として解釈され「ｶﾗ」に化る事例を確認——awase の BUG-106 追補7。従来の検知〈OS の `GetKeyState(VK_KANA)` ロックビット、ADR-118〉は Mozc 自身の入力方式そのものとは別軸だったため、`InputBehavior::prefer_kana_input`〈`VK_DBE_ROMAN`/`VK_DBE_NOROMAN` で反転しうる、システム/セッション全体のトグル〉を直接出す。詳細は awase の [ADR-287](https://github.com/cuzic/awase/blob/develop/docs/adr/287-mozc-input-style-signal.md))。この3グループは2026-10-21〜11-04の間、別々の未リリース版(旧5/6/7)として `readable` に短期間存在したが、どのGitHub Releaseにも出ていなかったため(実際にリリースされた最後の版は version 4、`v3.35.6354-readable.1`)、最初のリリース前に1つの version 5へ統合し、オフセット順を「状態(pulseする`prefer_kana_input`等)を先、診断専用(pulseしない時刻・カウンタ)を後」に組み直した(旧版は追記順のまま、状態項目が末尾に来ていた)。挙動は変えない(Publish する値を読むだけ、計算ロジックには触れていない)。Windows 向けのビルドと CI は実行中・結果はこの文書にまだ反映していない |
| 2026-12-08 | **version 6(272 バイト)を追加**: `tsf_open` を変えた経路(Mozc の応答・compartment の外からの変更・フォーカス・有効化・TIP 自身の UI・再変換)ごとの回数・最後の `QueryPerformanceCounter`・打鍵の通番・向き、Mozc の応答の後の開閉の compartment への書き込みの失敗の数と HRESULT。awase の ADR-298 段階 0(BUG-247)。6-5 |
| 2026-11-05 | **version 6(176 バイト)を追加: 直接actuationコマンド(`last_cmd_nonce`・`last_cmd_result`・`cmd_window_handle`)。EXPERIMENTAL、未リリース**。awase の「開ループ(キーを送って成功を推測する)ではなく閉ループ(送った要求ごとに成否を確認する)にしたい」という方針(所有者判断、同日)を受け、合成キー送信を介さず、実キーと同じ `TURN_ON_IME`/`TURN_OFF_IME`/`SWITCH_COMPOSITION_MODE` server round trip(`TipEditSession::SwitchInputModeAsync`)を要求ごとの nonce 付きで呼び、結果をこの共有メモリへ書き戻す経路を追加した。要求自体は共有メモリではなく登録ウィンドウメッセージ(`mozc::kDirectActuationMessageName`、宛先 `cmd_window_handle` もこの共有メモリで公開)で送る。詳細・未検証事項は 6-5。mozc-readable `exp/direct-actuation-channel`・awase `exp/mozc-direct-actuation` の両ブランチで実装中、どちらも未マージ。実機・CI 確認前 |
| 2026-12-17 | **version 8(288 バイト)**: 上の2つの「version 6」(未リリース、並びが違う)を1つにまとめた。160〜175 に直接actuation(176 バイト版と同じ位置)、176〜287 に開閉の経路(272 バイト版から +16)。version 6・7 は欠番。6-5 |
