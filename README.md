# 🐷 FATCA Piggy

![FATCA Piggy](images/cover.png)

[繁體中文](#繁體中文) · [English](#english) · [简体中文](#简体中文) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español) · [Deutsch](#deutsch)

## 繁體中文

**Windows 版 IDES Nil／帳戶報告製作工具** — 填表、豬仔驗證、下載 IDES ZIP、上傳 IRS IDES Gateway。介面七種語言，新手助手一步一步帶。

### 做咩用

- 跟 FATCA XML Schema v2.0 整 Nil Report 或帳戶報告
- 簽名 → 壓縮 → AES-256 加密 → IRS 公鑰加密金鑰 → IDES ZIP，順序跟足規格
- 豬仔驗證逐項檢查，結構圖一眼睇晒份報告
- 匯出紀錄、年份管理、重複匯出封鎖，唔會重覆申報

### 兩個版本

| 版本 | 適合 | 價錢 |
|---|---|---|
| 🌸 **Nil 版** | 嗰年冇帳戶要報 | US$149／年 |
| 🐷 **全功能版** | 有帳戶數據（Excel／CSV 匯入、控制人、更正／作廢／修訂） | US$299／年 |

一個 Setup.exe 包晒兩個版本，授權碼決定用邊版。一碼一機，綁定公司名，一年有效。

### 2025 參考範例同試用

- 試玩模式係 **2025 完整參考範例**：範例公司＋5 個帳戶，齊股息 501／利息 502／賣出 503／其他 504、已關閉帳戶、Passive NFFE＋控制人
- 免費試用 29 日，最多 5 個帳戶，內置測試證書，唔使自己證書
- 試用只出 **EXAMPLE** 範例 ZIP，唔可以真上傳；買咗先出真申報 ZIP

### 付費功能

- 📦 真 IDES 申報 ZIP
- 🔐 自己證書有效期檢查＋匯出公開證書 `.cer`／`.pem` 俾 IDES 上傳
- 📥 IDES 回覆真解密檢查（NVF＝成功）
- ☁️ Google Drive 同步＋密碼備份匯出
- 📥 Excel／CSV 匯入超過 5 個帳戶

### 免費功能

- 試玩模式、EXAMPLE ZIP、豬仔驗證、結構圖、XML 預覽
- 表格模式改帳戶、5 個假資料 Excel 生成
- GIIN 每月查核提醒（IRS FFI List）、新手助手、七語言說明
- 匯出紀錄、年份管理、備份匯入恢復

### 國家 Model 1／Model 2

- **Model 2**（香港、日本、台灣、澳門、瑞士等）：直接報 IRS IDES，申報類別 FATCA604
- **Model 1**（新加坡、韓國、英國、德國等）：經本地稅局申報，唔係直接交 IDES，類別 FATCA602
- 揀國家預設會自動填國家代碼同類別，Model 1 會出警告

### 安全：只喺你部電腦

- 所有嘢喺你部電腦入面做，其他電腦連唔入嚟；證書密碼只喺記憶體用，唔會儲存或者傳出去
- 公司資料同紀錄用 Windows DPAPI 加密存喺本機；帳戶數據唔會儲存
- Google Drive 同步要自己開先會問，加密先上傳，Google 睇唔到內容
- 永遠唔好上傳 `.p12` 同密碼去任何地方；上傳 IDES 嘅係公開證書 `.cer`

### 下載同購買

- 下載：[Releases](../../releases) 拎 `FATCA-Piggy-Setup.exe`，核對 SHA-256 先開
- 買授權：https://popsoft.gumroad.com/l/ifjuyov
- 你需要自己嘅 GIIN、IDES 帳戶、數碼證書（.p12／.pfx）同 ides-support.com 最新 IRS 公鑰
- ⚠️ 呢個係軟件工具，唔係稅務意見；sponsored entity／direct reporting NFFE 結構唔同，唔好用

---

## English

**IDES Nil & Account Report maker for Windows** — fill in a form, let Piggy verify it, download an IDES ZIP, upload to the IRS IDES Gateway. Seven interface languages and a step-by-step beginner assistant.

### What it does

- Nil Report or account reports in FATCA XML Schema v2.0
- Sign → compress → AES-256 encrypt → wrap the key with the IRS public key → IDES ZIP, in the exact required order
- Piggy verifies item by item; a diagram shows your whole report at a glance
- Export history, year management and duplicate-export blocking prevent double filing

### Two editions

| Edition | For | Price |
|---|---|---|
| 🌸 **Nil** | No reportable accounts this year | US$149 / year |
| 🐷 **Full** | Account data (Excel/CSV import, substantial owners, correct/void/amend) | US$299 / year |

One Setup.exe contains both editions; your licence key decides which activates. One key, one PC, bound to your company name, valid one year.

### 2025 reference demo & trial

- Demo mode is a **complete 2025 reference example**: sample company + 5 accounts covering dividends 501 / interest 502 / gross proceeds 503 / other 504, a closed account, and a Passive NFFE with substantial owner
- Free 29-day trial, up to 5 accounts, built-in test certificate — no own certificate needed
- Trial exports an **EXAMPLE** ZIP only — never uploadable; a licence unlocks real filing ZIPs

### Paid features

- 📦 Real IDES filing ZIP
- 🔐 Own-certificate validity check + export public certificate `.cer` / `.pem` for IDES upload
- 📥 Real IDES reply decryption check (NVF = success)
- ☁️ Google Drive sync + password backup export
- 📥 Excel/CSV import of more than 5 accounts

### Free features

- Demo mode, EXAMPLE ZIP, Piggy verify, diagram, XML preview
- Table view editing and 5-account fake-data Excel generator
- Monthly GIIN check reminder (IRS FFI List), beginner assistant, help in seven languages
- Export history, year management, backup import/restore

### Country: Model 1 / Model 2

- **Model 2** (Hong Kong, Japan, Taiwan, Macao, Switzerland…): report directly to IRS IDES, filer category FATCA604
- **Model 1** (Singapore, South Korea, UK, Germany…): report via your local tax authority, not directly to IDES, category FATCA602
- Picking a country preset fills the country code and category automatically; Model 1 shows a warning

### Security: local only

- Everything runs on your computer; other computers cannot connect to it. The certificate password is used in memory only, never stored or sent out
- Company data and records are encrypted on your PC with Windows DPAPI; account data is not stored
- Google Drive sync is opt-in only and encrypts before upload — Google cannot read it
- Never upload your `.p12` or password anywhere; the file you upload to IDES is the public `.cer`

### Download & buy

- Download: get `FATCA-Piggy-Setup.exe` from [Releases](../../releases) and check the SHA-256 before running
- Buy a licence: https://popsoft.gumroad.com/l/ifjuyov
- You need your own GIIN, IDES account, digital certificate (.p12/.pfx) and the latest IRS public key from ides-support.com
- ⚠️ This is a software tool, not tax advice. Sponsored entities / direct-reporting NFFEs have a different structure — do not use this tool

---

## 简体中文

**Windows 版 IDES Nil／账户报告制作工具** — 填表、小猪验证、下载 IDES ZIP、上传 IRS IDES Gateway。界面七种语言，新手助手一步一步带。

### 做什么用

- 按 FATCA XML Schema v2.0 生成 Nil Report 或账户报告
- 签名 → 压缩 → AES-256 加密 → IRS 公钥加密密钥 → IDES ZIP，顺序跟足规格
- 小猪验证逐项检查，结构图一眼看清整份报告
- 导出记录、年份管理、重复导出封锁，不会重复申报

### 两个版本

| 版本 | 适合 | 价格 |
|---|---|---|
| 🌸 **Nil 版** | 那年没有账户要报 | US$149／年 |
| 🐷 **全功能版** | 有账户数据（Excel／CSV 导入、控制人、更正／作废／修订） | US$299／年 |

一个 Setup.exe 包含两个版本，授权码决定用哪版。一码一机，绑定公司名，一年有效。

### 2025 参考范例和试用

- 试玩模式是 **2025 完整参考范例**：范例公司＋5 个账户，齐股息 501／利息 502／卖出 503／其他 504、已关闭账户、Passive NFFE＋控制人
- 免费试用 29 日，最多 5 个账户，内置测试证书，不用自己的证书
- 试用只出 **EXAMPLE** 范例 ZIP，不能真上传；购买后才出真申报 ZIP

### 付费功能

- 📦 真 IDES 申报 ZIP
- 🔐 自己证书有效期检查＋导出公开证书 `.cer`／`.pem` 给 IDES 上传
- 📥 IDES 回复真解密检查（NVF＝成功）
- ☁️ Google Drive 同步＋密码备份导出
- 📥 Excel／CSV 导入超过 5 个账户

### 免费功能

- 试玩模式、EXAMPLE ZIP、小猪验证、结构图、XML 预览
- 表格模式改账户、5 个假资料 Excel 生成
- GIIN 每月查核提醒（IRS FFI List）、新手助手、七语言说明
- 导出记录、年份管理、备份导入恢复

### 国家 Model 1／Model 2

- **Model 2**（香港、日本、台湾、澳门、瑞士等）：直接报 IRS IDES，申报类别 FATCA604
- **Model 1**（新加坡、韩国、英国、德国等）：经本地税局申报，不是直接交 IDES，类别 FATCA602
- 选国家预设会自动填国家代码和类别，Model 1 会出警告

### 安全：只在你的电脑

- 一切都在你的电脑上完成，其他电脑连不进来；证书密码只在内存使用，不会储存或传出去
- 公司资料和记录用 Windows DPAPI 加密存在本机；账户数据不会储存
- Google Drive 同步要自己开才会问，加密后才上传，Google 看不到内容
- 永远不要上传 `.p12` 和密码到任何地方；上传 IDES 的是公开证书 `.cer`

### 下载和购买

- 下载：[Releases](../../releases) 拿 `FATCA-Piggy-Setup.exe`，核对 SHA-256 后再开
- 买授权：https://popsoft.gumroad.com/l/ifjuyov
- 你需要自己的 GIIN、IDES 账户、数字证书（.p12／.pfx）和 ides-support.com 最新 IRS 公钥
- ⚠️ 这是软件工具，不是税务意见；sponsored entity／direct reporting NFFE 结构不同，不要用

---

## 日本語

**Windows 用 IDES Nil／口座報告作成ツール** — フォーム入力、Piggy 検証、IDES ZIP ダウンロード、IRS IDES Gateway へアップロード。7 言語 UI と初心者アシスタント付き。

### できること

- FATCA XML Schema v2.0 で Nil Report または口座報告を作成
- 署名 → 圧縮 → AES-256 暗号化 → IRS 公開鍵で鍵をラップ → IDES ZIP、仕様どおりの順番
- Piggy が項目ごとに検証、構造図で報告全体を一目で確認
- エクスポート履歴・年管理・重複エクスポート防止で二重申告を回避

### 2つの版

| 版 | 対象 | 価格 |
|---|---|---|
| 🌸 **Nil版** | 報告対象口座なし | US$149／年 |
| 🐷 **フル版** | 口座データあり（Excel／CSV 取込、実質的支配者、訂正／無効／修正） | US$299／年 |

Setup.exe 1つに両版入り、ライセンスキーで版が決まります。1キー1PC、会社名に紐付け、1年間有効。

### 2025 参考デモとトライアル

- デモは **2025 完全参考サンプル**：サンプル会社＋5口座、配当 501／利息 502／売却 503／その他 504、閉鎖口座、Passive NFFE＋実質的支配者まで網羅
- 29日間無料トライアル、最大5口座、テスト用証明書内蔵で自分の証明書不要
- トライアルは **EXAMPLE** ZIP のみ（アップロード不可）。本番 ZIP はライセンス後

### 有料機能

- 📦 本番 IDES 申告 ZIP
- 🔐 自社証明書の有効期限チェック＋公開証明書 `.cer`／`.pem` の書き出し（IDES アップロード用）
- 📥 IDES 返信の実復号チェック（NVF＝成功）
- ☁️ Google Drive 同期＋パスワード付きバックアップ書き出し
- 📥 5口座を超える Excel／CSV 取込

### 無料機能

- デモ、EXAMPLE ZIP、Piggy 検証、構造図、XML プレビュー
- 表形式編集、5口座の偽データ Excel 生成
- GIIN 月次確認リマインダー（IRS FFI List）、初心者アシスタント、7言語ヘルプ
- エクスポート履歴、年管理、バックアップ取込／復元

### 国：Model 1／Model 2

- **Model 2**（香港・日本・台湾・マカオ・スイス等）：IRS IDES へ直接申告、区分 FATCA604
- **Model 1**（シンガポール・韓国・英国・ドイツ等）：現地税務当局経由で申告、IDES 直接ではない、区分 FATCA602
- 国プリセットを選ぶと国コードと区分が自動入力され、Model 1 では警告表示

### セキュリティ：ローカルのみ

- すべてこのパソコン内で処理し、他のパソコンからは接続できません。証明書パスワードはメモリ内のみで保存・送信されません
- 会社情報と記録は Windows DPAPI で暗号化して保存。口座データは保存しません
- Google Drive 同期は任意設定、暗号化してからアップロードするので Google は読めません
- `.p12` とパスワードはどこにもアップロードしないこと。IDES へ上げるのは公開証明書 `.cer` です

### ダウンロードと購入

- ダウンロード：[Releases](../../releases) から `FATCA-Piggy-Setup.exe` を入手し、SHA-256 を確認してから実行
- ライセンス購入：https://popsoft.gumroad.com/l/ifjuyov
- 自社の GIIN、IDES アカウント、デジタル証明書（.p12／.pfx）、ides-support.com の最新 IRS 公開鍵が必要です
- ⚠️ ソフトウェアツールであり税務助言ではありません。Sponsored entity／direct reporting NFFE は構造が異なるため使用しないでください

---

## 한국어

**Windows용 IDES Nil/계좌 보고 작성 도구** — 양식 입력, Piggy 검증, IDES ZIP 다운로드, IRS IDES Gateway 업로드. 7개 언어 UI와 초보자 도우미 포함.

### 무엇을 하나요

- FATCA XML Schema v2.0으로 Nil Report 또는 계좌 보고 작성
- 서명 → 압축 → AES-256 암호화 → IRS 공개키로 키 래핑 → IDES ZIP, 규격 순서 그대로
- Piggy가 항목별 검증, 구조도로 보고 전체를 한눈에 확인
- 내보내기 기록, 연도 관리, 중복 내보내기 차단으로 이중 신고 방지

### 두 가지 버전

| 버전 | 대상 | 가격 |
|---|---|---|
| 🌸 **Nil** | 신고할 계좌 없음 | US$149/년 |
| 🐷 **Full** | 계좌 데이터 있음 (Excel/CSV 가져오기, 실질 지배자, 정정/무효/수정) | US$299/년 |

Setup.exe 하나에 두 버전 모두 포함, 라이선스 키로 버전이 결정됩니다. 키 1개 PC 1대, 회사명 연동, 1년 유효.

### 2025 참고 데모와 체험

- 데모는 **2025 완전 참고 예시**: 샘플 회사 + 계좌 5개, 배당 501/이자 502/매각 503/기타 504, 폐쇄 계좌, Passive NFFE + 실질 지배자 포함
- 29일 무료 체험, 최대 5개 계좌, 테스트 인증서 내장으로 본인 인증서 불필요
- 체험은 **EXAMPLE** ZIP만 생성(업로드 불가). 실제 신고 ZIP은 라이선스 후

### 유료 기능

- 📦 실제 IDES 신고 ZIP
- 🔐 자체 인증서 유효기간 확인 + 공개 인증서 `.cer`/`.pem` 내보내기(IDES 업로드용)
- 📥 IDES 회신 실제 복호화 확인 (NVF = 성공)
- ☁️ Google Drive 동기화 + 비밀번호 백업 내보내기
- 📥 5개 초과 Excel/CSV 가져오기

### 무료 기능

- 데모, EXAMPLE ZIP, Piggy 검증, 구조도, XML 미리보기
- 표 보기 편집, 가짜 데이터 5개 Excel 생성
- GIIN 월별 확인 알림(IRS FFI List), 초보자 도우미, 7개 언어 도움말
- 내보내기 기록, 연도 관리, 백업 가져오기/복원

### 국가: Model 1 / Model 2

- **Model 2** (홍콩, 일본, 대만, 마카오, 스위스 등): IRS IDES에 직접 신고, 유형 FATCA604
- **Model 1** (싱가포르, 한국, 영국, 독일 등): 현지 세무당국 경유 신고, IDES 직접 아님, 유형 FATCA602
- 국가 프리셋 선택 시 국가 코드와 유형 자동 입력, Model 1은 경고 표시

### 보안: 로컬 전용

- 모든 작업은 이 컴퓨터에서 처리되며 다른 컴퓨터는 접속할 수 없습니다. 인증서 비밀번호는 메모리에서만 사용되고 저장·전송되지 않습니다
- 회사 정보와 기록은 Windows DPAPI로 암호화해 저장, 계좌 데이터는 저장하지 않습니다
- Google Drive 동기화는 선택 사항이며 암호화 후 업로드되어 Google이 읽을 수 없습니다
- `.p12`와 비밀번호는 어디에도 업로드하지 마세요. IDES에 올리는 것은 공개 인증서 `.cer`입니다

### 다운로드와 구매

- 다운로드: [Releases](../../releases)에서 `FATCA-Piggy-Setup.exe`를 받고 SHA-256 확인 후 실행
- 라이선스 구매: https://popsoft.gumroad.com/l/ifjuyov
- 자체 GIIN, IDES 계정, 디지털 인증서(.p12/.pfx), ides-support.com 최신 IRS 공개키 필요
- ⚠️ 소프트웨어 도구이며 세무 자문이 아닙니다. Sponsored entity/direct reporting NFFE는 구조가 달라 사용하지 마세요

---

## Español

**Creador de informes Nil y de cuentas IDES para Windows** — rellena un formulario, Piggy lo verifica, descarga un ZIP IDES y súbelo al IDES Gateway del IRS. Interfaz en siete idiomas y asistente paso a paso.

### Qué hace

- Informe Nil o de cuentas en FATCA XML Schema v2.0
- Firmar → comprimir → cifrar AES-256 → envolver la clave con la clave pública del IRS → ZIP IDES, en el orden exacto
- Piggy verifica punto por punto; un diagrama muestra todo el informe de un vistazo
- Historial, gestión por años y bloqueo de duplicados evitan declarar dos veces

### Dos ediciones

| Edición | Para | Precio |
|---|---|---|
| 🌸 **Nil** | Sin cuentas declarables este año | US$149 / año |
| 🐷 **Full** | Con datos de cuentas (importar Excel/CSV, titulares sustanciales, corregir/anular) | US$299 / año |

Un solo Setup.exe contiene ambas ediciones; tu clave decide cuál se activa. Una clave, un PC, vinculada a tu empresa, válida un año.

### Demo de referencia 2025 y prueba

- La demo es un **ejemplo completo de referencia 2025**: empresa de ejemplo + 5 cuentas con dividendos 501 / intereses 502 / venta 503 / otros 504, una cuenta cerrada y una Passive NFFE con titular sustancial
- Prueba gratuita de 29 días, hasta 5 cuentas, certificado de prueba integrado, sin certificado propio
- La prueba solo genera un ZIP **EXAMPLE**, no subible; la licencia desbloquea el ZIP real

### Funciones de pago

- 📦 ZIP real de declaración IDES
- 🔐 Comprobación de validez de tu certificado + exportar certificado público `.cer` / `.pem` para IDES
- 📥 Descifrado real de la respuesta IDES (NVF = éxito)
- ☁️ Sincronización con Google Drive + copia de seguridad con contraseña
- 📥 Importar Excel/CSV de más de 5 cuentas

### Funciones gratuitas

- Demo, ZIP EXAMPLE, verificación Piggy, diagrama, vista previa XML
- Vista tabla editable y generador Excel de 5 cuentas falsas
- Recordatorio mensual de GIIN (IRS FFI List), asistente para principiantes, ayuda en siete idiomas
- Historial, gestión por años, importar/restaurar copia

### País: Modelo 1 / Modelo 2

- **Modelo 2** (Hong Kong, Japón, Taiwán, Macao, Suiza…): declara directo al IDES del IRS, categoría FATCA604
- **Modelo 1** (Singapur, Corea del Sur, Reino Unido, Alemania…): declara vía tu autoridad fiscal local, no directo a IDES, categoría FATCA602
- El ajuste de país rellena código y categoría automáticamente; Modelo 1 muestra un aviso

### Seguridad: solo local

- Todo se hace en tu ordenador; otros ordenadores no pueden conectarse. La contraseña del certificado se usa solo en memoria, nunca se guarda ni se envía
- Datos de empresa e historial cifrados con Windows DPAPI; los datos de cuentas no se guardan
- Google Drive es opcional y cifra antes de subir: Google no puede leerlo
- Nunca subas tu `.p12` ni tu contraseña a ningún sitio; lo que se sube a IDES es el `.cer` público

### Descarga y compra

- Descarga: obtén `FATCA-Piggy-Setup.exe` en [Releases](../../releases) y verifica el SHA-256 antes de ejecutarlo
- Comprar licencia: https://popsoft.gumroad.com/l/ifjuyov
- Necesitas tu GIIN, cuenta IDES, certificado digital (.p12/.pfx) y la clave pública IRS más reciente de ides-support.com
- ⚠️ Es una herramienta de software, no asesoramiento fiscal. Entidades patrocinadas / NFFE de declaración directa tienen otra estructura: no la uses

---

## Deutsch

**IDES Nil- & Kontobericht-Ersteller für Windows** — Formular ausfüllen, Piggy prüft, IDES-ZIP herunterladen, zum IRS IDES Gateway hochladen. Oberfläche in sieben Sprachen mit Schritt-für-Schritt-Assistent.

### Was es tut

- Nil Report oder Kontoberichte in FATCA XML Schema v2.0
- Signieren → komprimieren → AES-256 verschlüsseln → Schlüssel mit IRS-Schlüssel verpacken → IDES-ZIP, exakt in der geforderten Reihenfolge
- Piggy prüft Punkt für Punkt; ein Diagramm zeigt den ganzen Bericht auf einen Blick
- Verlauf, Jahresverwaltung und Duplikat-Sperre verhindern doppelte Meldungen

### Zwei Editionen

| Edition | Für | Preis |
|---|---|---|
| 🌸 **Nil** | Keine meldepflichtigen Konten in diesem Jahr | US$149 / Jahr |
| 🐷 **Full** | Mit Kontodaten (Excel/CSV-Import, wesentliche Eigentümer, Korrektur/Storno) | US$299 / Jahr |

Ein Setup.exe enthält beide Editionen; dein Lizenzschlüssel entscheidet. Ein Schlüssel, ein PC, an deine Firma gebunden, ein Jahr gültig.

### 2025-Referenzdemo & Testversion

- Die Demo ist ein **vollständiges 2025-Referenzbeispiel**: Beispielfirma + 5 Konten mit Dividenden 501 / Zinsen 502 / Verkauf 503 / Sonstiges 504, ein geschlossenes Konto und eine Passive NFFE mit wesentlichem Eigentümer
- 29 Tage kostenlos testen, bis 5 Konten, Testzertifikat eingebaut, kein eigenes Zertifikat nötig
- Testversion erstellt nur ein **EXAMPLE**-ZIP (nicht hochladbar); die Lizenz schaltet das echte ZIP frei

### Kostenpflichtige Funktionen

- 📦 Echtes IDES-Melde-ZIP
- 🔐 Gültigkeitsprüfung des eigenen Zertifikats + öffentliches Zertifikat `.cer` / `.pem` für IDES exportieren
- 📥 Echte Entschlüsselung der IDES-Antwort (NVF = Erfolg)
- ☁️ Google-Drive-Sync + Passwort-Backup-Export
- 📥 Excel/CSV-Import von mehr als 5 Konten

### Kostenlose Funktionen

- Demo, EXAMPLE-ZIP, Piggy-Prüfung, Diagramm, XML-Vorschau
- Tabellenansicht zum Bearbeiten und Fake-Excel mit 5 Konten
- Monatliche GIIN-Erinnerung (IRS FFI List), Anfänger-Assistent, Hilfe in sieben Sprachen
- Verlauf, Jahresverwaltung, Backup-Import/Wiederherstellung

### Land: Model 1 / Model 2

- **Model 2** (Hongkong, Japan, Taiwan, Macao, Schweiz…): direkt an IRS IDES melden, Kategorie FATCA604
- **Model 1** (Singapur, Südkorea, UK, Deutschland…): über die lokale Steuerbehörde melden, nicht direkt an IDES, Kategorie FATCA602
- Ländervoreinstellung füllt Ländercode und Kategorie automatisch; Model 1 zeigt eine Warnung

### Sicherheit: nur lokal

- Alles läuft auf deinem Computer; andere Computer können sich nicht verbinden. Das Zertifikat-Passwort wird nur im Speicher verwendet, nie gespeichert oder gesendet
- Firmendaten und Verlauf mit Windows DPAPI verschlüsselt; Kontodaten werden nicht gespeichert
- Google Drive ist optional und verschlüsselt vor dem Upload — Google kann es nicht lesen
- Lade deine `.p12` und dein Passwort niemals hoch; hochgeladen wird das öffentliche `.cer`

### Download & Kauf

- Download: `FATCA-Piggy-Setup.exe` unter [Releases](../../releases) holen und SHA-256 vor dem Start prüfen
- Lizenz kaufen: https://popsoft.gumroad.com/l/ifjuyov
- Du brauchst eigene GIIN, IDES-Konto, digitales Zertifikat (.p12/.pfx) und den neuesten IRS-Schlüssel von ides-support.com
- ⚠️ Software-Tool, keine Steuerberatung. Gesponserte Einheiten / Direct Reporting NFFEs haben eine andere Struktur — nicht verwenden

---
