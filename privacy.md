# 개인정보 처리방침

[Privacy is Luxury : 프라이버시는 가장 완벽한 럭셔리입니다]

주식회사 프라임노드(이하 '회사')가 서비스하는 제모아(Gemoir)는 사용자의 가장 내밀한 감정과 기록을 타인의 시선과 외부의 침해로부터 완벽하게 보호하는 것을 최우선 가치로 삼습니다. 본 방침은 사용자의 데이터가 어떻게 철저히 격리되고 투명하게 다뤄지는지 안내합니다.

Ⅰ. 온디바이스(On-Device) 저장 원칙 및 수집·처리 정보
- 회원가입 및 개인정보 수집 제로(Zero-Account): 제모아는 이메일, 이름, 전화번호 등 개인을 식별할 수 있는 어떠한 회원가입 정보도 요구하거나 수집하지 않습니다.
- 일기·꿈 및 감정 기록의 로컬 보관: 사용자가 작성한 모든 텍스트, 사진, 보석 기록은 회사의 서버 데이터베이스에 저장되지 않으며, 오직 사용자 기기(스마트폰) 내부의 OS 보안 저장소(샌드박스)에만 보관됩니다.
- 서비스 안정성 및 부정 이용 방지용 비식별 정보: 앱의 치명적인 오류(Crash) 진단, 구독 상태 확인, 일일 AI 이용 한도 및 세공 쿨다운 유지를 위해 개인을 특정할 수 없는 익명 기기 식별자(해시값) 및 제한된 오류 로그만 최소한으로 처리될 수 있습니다.

Ⅱ. AI 세공·꿈 해몽 처리 및 제로 리텐션(Zero-Retention)
- 일시적 암호화 전송: 사용자가 AI 감정 분석, 보석 결정화(Crystallization), 꿈 해몽 기능을 직접 실행하거나 보석 결정화 조건이 충족되어 대기 시간 단축을 위한 결과 준비가 이루어지는 시점에 한하여, 분석에 필요한 최소한의 텍스트가 개인 식별 정보 없이 암호화된 통신(HTTPS/TLS)을 통해 무저장 중계 서버(Supabase Edge Functions 및 Google Cloud Run 서울 프록시) 및 외부 AI 분석 엔진(Google Vertex AI / Gemini API)으로 일시 전송됩니다. 사용자가 일기에 첨부한 사진 파일은 외부로 일체 전송되지 않습니다.
- 즉시 파기 및 AI 학습 미사용: 전송된 텍스트는 분석 결과 생성 직후 서버 메모리에서 즉시 휘발·파기되며, 회사의 서버 데이터베이스에 일체 저장·로깅되지 않습니다. 또한 Google의 기업용 API 정책에 따라 사용자의 기록은 어떠한 AI 모델의 학습(Training) 용도로도 사용되지 않습니다.

Ⅲ. 시선의 차단 (Obfuscation) 및 기기 보안
의도치 않은 타인의 시선조차 허락하지 않습니다. 앱을 백그라운드로 전환하거나 최근 실행 앱 목록을 띄울 경우, 제모아는 즉시 화면을 보안 장막(트루 블랙 스크린 등)으로 덮어 사용자의 기록을 은닉합니다.

Ⅳ. 데이터의 소유권, 암호화 백업 및 파기
- 완전한 소유권과 즉시 파기: 모든 기록의 소유권은 전적으로 사용자에게 있습니다. 기기에서 제모아 앱을 삭제하는 순간, 기기 내부에 보관된 모든 일기와 보석 데이터는 복구 불가능한 상태로 영구 파기됩니다.
- 개인 암호화 백업(.gemoir): 서버 해킹 및 계정 탈취 위험을 원천 차단하기 위해 제모아는 자동 클라우드 동기화를 제공하지 않습니다. 대신 기기 변경 등에 대비해 앱 전용 암호화 키로 보호되는 개인 백업 파일(.gemoir) 내보내기·복원 기능을 제공하며, 해당 파일의 보관·이동·삭제에 대한 통제권은 오직 사용자에게 있습니다.

Ⅴ. 서드파티 인프라 위탁 및 국외 이전
제모아는 원활한 AI 세공, 구독 결제 검증 및 앱 안정성 유지를 위해 검증된 글로벌 플랫폼 인프라를 최소한의 범위로 활용하며, 기능 실행·결제 검증·오류 발생 시점에 한해 네트워크를 통한 암호화 전송(HTTPS/TLS) 방식으로 일부 비식별 정보 또는 분석 요청 텍스트가 대한민국 서울 프록시를 경유하거나 미국 등 해외 서버로 이전·처리될 수 있습니다.
- Google LLC (Google Cloud Run / Vertex AI · Gemini API / 대한민국 서울·미국 등): AI 감정 분석, 꿈 해몽 및 문학 텍스트 생성 (분석 완료 즉시 휘발·파기, AI 학습 미사용)
- Supabase, Inc. (Edge Functions / 미국 등): AI 요청 암호화 중계 및 비식별 기기 해시 기반 이용 한도·쿨다운 확인 (일기·꿈 원문 DB 미저장 및 즉시 휘발, 이용 한도·쿨다운 카운터는 목적 달성 시까지 보관)
- RevenueCat, Inc. (미국): 인앱 구독·평생 소장권 결제 영수증 검증 및 권한 동기화 (익명 앱 사용자 ID 활용, 구독 유지 및 관련 법령상 보존 기간까지)
- Functional Software, Inc. (Sentry / 미국): 앱 강제종료(Crash) 및 치명적 오류 진단 (일기 원문 자동 차단·미수집, 오류 분석 완료 시까지 보관)
- Apple Inc. / Google LLC (App Store / Google Play): 결제 처리 및 환불 관리 (회사는 카드번호 등 금융 정보에 일체 접근하거나 저장하지 않음)
- 국외 이전 거부 방법 및 제한 사항: 사용자는 AI 세공·꿈 해몽 기능을 이용하지 않거나 앱을 삭제함으로써 국외 이전을 거부할 수 있습니다. 다만 이 경우 AI 기반 감정 분석·보석 결정화·꿈 해몽 및 유료 구독 검증 기능의 이용이 제한될 수 있습니다.

Ⅵ. 아동의 프라이버시 보호
제모아는 성인의 깊고 내밀한 감정을 다루는 공간으로, 만 14세 미만(해외 거주 사용자의 경우 거주국 법정 최소 연령 미만) 아동의 서비스 이용을 제한합니다. 회사는 해당 연령 미만 아동의 개인정보를 의도적으로 수집하지 않으며, 부득이하게 수집된 사실이 확인될 경우 지체 없이 영구 파기합니다.

Ⅶ. 이용자의 권리 및 행사 방법
제모아는 서버에 사용자의 일기나 개인정보를 보관하지 않으므로, 사용자는 기기 내에서 언제든지 직접 기록을 수정·삭제하거나 앱 삭제를 통해 모든 데이터를 즉시 영구 파기할 수 있습니다. 비식별 오류 로그나 구독 검증 이력에 관한 열람·삭제·처리정지 요청은 아래 전담 채널을 통해 접수하실 수 있으며, 회사는 지체 없이 조치합니다.

Ⅷ. 개인정보 보호책임자 및 권익침해 구제 안내
사용자의 데이터 주권과 프라이버시 보호에 관한 문의 사항이 있으실 경우 아래 전담 채널로 연락해 주시기 바랍니다.
- 개인정보 보호책임자: 주식회사 프라임노드 대표이사 이승원
- 전담 이메일: contact@primenode.co.kr
- 권익침해 구제기관: 개인정보침해신고센터(privacy.kisa.or.kr / 118), 개인정보분쟁조정위원회(www.kopico.go.kr / 1833-6972), 대검찰청 사이버수사과(www.spo.go.kr / 1301), 경찰청 사이버수사국(ecrm.police.go.kr / 182)

[부칙]
본 개인정보 처리방침은 2026년 12월 2일부터 시행됩니다.

---

# Privacy Policy

[Privacy is Luxury: Privacy is the most perfect form of luxury.]

Prime Node Co., Ltd. (hereinafter "the Company"), through its Gemoir service, holds the absolute protection of users' most intimate emotions and records from the eyes of others and external intrusion as its foremost value. This policy transparently explains how your data is strictly isolated and handled.

Ⅰ. On-Device Storage Principle & Information Handled
- Zero Account & Zero Personal Sign-Up Data: Gemoir does not require or collect any personal registration information such as email addresses, names, or phone numbers.
- Local Storage of Diaries, Dreams & Emotion Records: All text, photos, and gemstone records you create are never stored in the Company's server database and reside exclusively within your smartphone's OS sandboxed local storage.
- De-identified Technical Data: Only non-identifying anonymous device hash identifiers and limited crash logs may be minimally processed to diagnose critical crashes, verify subscription status, and enforce daily AI usage limits and crafting cooldowns.

Ⅱ. AI Crafting, Dream Oracle & Zero-Retention
- Transient Encrypted Transmission: Only when you directly invoke AI emotion analysis, gemstone crystallization, or dream interpretation—or when crystallization criteria are met to prepare results in advance for reduced wait time—is the minimum necessary text transiently transmitted without personal identifiers over HTTPS/TLS through stateless relay servers (Supabase Edge Functions and Google Cloud Run Seoul proxy) to the AI engine (Google Vertex AI / Gemini API). Photos attached to your diary are NEVER transmitted externally.
- Immediate Erasure & No AI Training: Transmitted text is immediately discarded from server memory upon generating the result and is never logged or saved to any server database. Under Google's enterprise API terms, your records are never used to train any AI model.

Ⅲ. Shielding Your Gaze (Obfuscation)
We permit no unwanted eyes. When switching the app to the background or opening the recent apps switcher, Gemoir immediately covers the screen with a security veil (such as a true black curtain) to conceal your records.

Ⅳ. Ownership, Encrypted Backup & Deletion
- Full Ownership & Permanent Deletion: You hold sole ownership of all records. Uninstalling Gemoir immediately and permanently destroys all local diaries and gemstone data on your device.
- Personal Encrypted Backup (.gemoir): To eliminate cloud breach and account hijacking risks, Gemoir provides no automatic cloud sync. Instead, for device transfers, Gemoir offers manual export and restore of personal backup files (.gemoir) encrypted with an app-dedicated key. Storage, transfer, and deletion of backup files remain solely under your control.

Ⅴ. Third-Party Infrastructure & Cross-Border Processing
To deliver AI crafting, subscription verification, and stability, Gemoir minimally utilizes trusted global infrastructure. Only upon invoking features, verifying purchases, or diagnosing crashes may de-identified identifiers or transient AI analysis text be transmitted over encrypted networks (HTTPS/TLS) via South Korea (Seoul) or overseas servers (such as the United States):
- Google LLC (Google Cloud Run / Vertex AI & Gemini API / South Korea & US): AI analysis, dream interpretation, and literary crafting (immediately discarded upon completion, zero AI training).
- Supabase, Inc. (Edge Functions / US): Stateless encrypted AI relay and de-identified device-hash quota/cooldown checks (no diary/dream text stored in DB; quota counters retained only as needed for enforcement).
- RevenueCat, Inc. (US): In-app subscription and Lifetime Pass entitlement verification using anonymous app user IDs (retained during active entitlement or as required by law).
- Functional Software, Inc. (Sentry / US): Critical crash diagnostics (diary/dream text automatically scrubbed and never collected; retained until diagnostic completion).
- Apple Inc. / Google LLC (App Store / Google Play): Billing and refund handling (the Company never accesses or stores payment card details).
- Right to Refuse Cross-Border Processing: You may refuse cross-border processing by refraining from using AI crafting/dream features or by deleting the app; however, doing so will restrict access to AI features and paid subscription verification.

Ⅵ. Children's Privacy
Gemoir is designed for adults and restricts access to individuals under age 14 (or the statutory minimum age in your jurisdiction). We do not knowingly collect data from underage children and will promptly destroy any such data if identified.

Ⅶ. Your Rights & Contact
Because Gemoir stores no diaries on external servers, you can edit, delete, or permanently wipe all data directly on your device at any time. For requests regarding de-identified error logs or subscription verification records, please contact our Privacy Officer below:
- Chief Privacy Officer: Seungwon Lee, CEO, Prime Node Co., Ltd.
- Email: contact@primenode.co.kr

[Effective Date]
This Privacy Policy takes effect on December 2, 2026.

---

# プライバシーポリシー

[Privacy is Luxury：プライバシーは最高の贅沢です]

株式会社プライムノード（以下「当社」）が提供するGemoir（ジェモア）は、ユーザーの最も内密な感情と記録を他者の視線や外部の侵害から完璧に守ることを最優先の価値としています。本方針は、お客様のデータがいかに厳格に隔離され、透明性をもって取り扱われるかをご説明します。

Ⅰ. オンデバイス保存原則および取り扱う情報
- アカウント登録・個人情報収集ゼロ：Gemoirはメールアドレス、氏名、電話番号など個人を特定できる会員登録情報を一切要求・収集しません。
- 日記・夢・感情記録のローカル保管：ユーザーが作成したすべてのテキスト、写真、宝石記録は当社のサーバーデータベースに保存されず、お客様ご自身のスマートフォン内のOS保護領域（サンドボックス）にのみ保管されます。
- 技術的安定性および不正利用防止のための非識別情報：重大なクラッシュ診断、サブスクリプション確認、日次AI利用上限および精製クールダウン維持のため、個人を特定できない匿名デバイス識別子（ハッシュ値）および限定的なエラーログのみを最小限処理する場合があります。

Ⅱ. AI精製・夢解釈処理およびゼロリテンション（Zero-Retention）
- 一時的な暗号化送信：ユーザーがAI感情分析、宝石結晶化、夢解釈を直接実行した場合、または結晶化条件を満たし待機時間短縮のための事前準備が行われる場合に限り、分析に必要な最小限のテキストのみを個人識別情報なしで暗号化通信（HTTPS/TLS）によりステートレス中継サーバー（Supabase Edge FunctionsおよびGoogle Cloud Runソウルプロキシ）と外部AIエンジン（Google Vertex AI / Gemini API）へ一時送信します。日記に添付した写真ファイルが外部へ送信されることは一切ありません。
- 即時破棄およびAI学習への不使用：送信されたテキストは分析結果の生成直後にサーバーメモリから即時消去され、当社データベースに保存・記録されることはありません。またGoogleのエンタープライズAPIポリシーに基づき、お客様の記録がいかなるAIモデルの学習にも使用されることはありません。

Ⅲ. 視線の遮断（Obfuscation）
意図しない第三者の視線すら許しません。アプリをバックグラウンドへ切り替えたり最近使用したアプリ一覧を開いたりした際、Gemoirは即座にセキュリティヴェール（トゥルーブラック画面等）で記録を隠蔽します。

Ⅳ. データの所有権、暗号化バックアップおよび削除
- 完全な所有権と即時消去：すべての記録の所有権はユーザーに帰属します。端末からGemoirアプリを削除した瞬間、端末内のすべての日記と宝石データは復元不可能な状態で永久消去されます。
- 個人暗号化バックアップ（.gemoir）：サーバー侵害やアカウント乗っ取りリスクを根絶するため、Gemoirはクラウド自動同期を提供しません。代わりに機種変更等に備え、アプリ専用暗号化キーで保護された個人バックアップファイル（.gemoir）の書き出し・復元機能を提供し、その保管・移動・削除の管理権はすべてユーザーご自身にあります。

Ⅴ. サードパーティインフラおよび国外移転
Gemoirは円滑なAI精製、課金検証および安定性維持のため、信頼できるグローバル基盤を最小限の範囲で活用し、機能実行・課金確認・クラッシュ発生時に限り暗号化通信（HTTPS/TLS）を通じて一部非識別情報または一時的な分析テキストが韓国（ソウル）経由または米国等の国外サーバーへ送信・処理される場合があります。
- Google LLC（Google Cloud Run / Vertex AI・Gemini API / 韓国・米国等）：AI感情分析・夢解釈・文学テキスト生成（分析後即時破棄、学習不使用）
- Supabase, Inc.（Edge Functions / 米国等）：AIリクエスト暗号化中継および匿名デバイスハッシュによる利用上限・クールダウン確認（日記・夢原文のDB保存なし、上限カウントは目的達成まで保管）
- RevenueCat, Inc.（米国）：アプリ内定期購読・買い切りプラン（Lifetime Pass）の権限検証（匿名アプリユーザーID使用、契約維持または法令上の保存期間まで）
- Functional Software, Inc.（Sentry / 米国）：クラッシュ診断（日記原文の自動除外・非収集、診断完了まで保管）
- Apple Inc. / Google LLC（App Store / Google Play）：決済および返金処理（当社はカード番号等の金融情報を取得・保存しません）
- 国外移転の拒否方法と制限：AI精製・夢解釈機能を利用しない、またはアプリを削除することで国外移転を拒否できますが、その場合AI分析機能および有料プランの権限検証が制限されます。

Ⅵ. 未成年者のプライバシー保護
Gemoirは14歳未満（居住国の法令が定める最低年齢未満）のお子様のご利用を制限しており、該当年齢未満の個人情報を意図的に収集しません。万一確認された場合は遅滞なく永久消去します。

Ⅶ. お客様の権利およびお問い合わせ窓口
記録は端末内にのみ保管されているため、お客様はいつでもアプリ内で直接編集・削除またはアプリ削除による完全消去を行えます。非識別エラーログや課金検証履歴に関するご要望・お問い合わせは下記窓口までご連絡ください。
- 個人情報保護責任者：株式会社プライムノード 代表取締役 イ・スンウォン
- お問い合わせ先：contact@primenode.co.kr

[附則]
本プライバシーポリシーは2026年12月2日より施行します。
