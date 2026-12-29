# Security / 安全 / セキュリティ / 보안 / Seguridad / Sicherheit

**Current release / 目前版本：** `FATCA-Piggy-Setup.exe`  
**SHA-256:** `8bba3cf4daca36cc726b19e86712e236dbd02937d1766fcfa0b887d31bbdf13c`

[繁體中文](#繁體中文) · [English](#english) · [简体中文](#简体中文) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español) · [Deutsch](#deutsch)

---

## 繁體中文

- **本機處理：** FATCA Piggy 在您的 Windows 電腦本機運行，介面只連接 `127.0.0.1` 隨機連接埠，並使用每次啟動產生的權杖。帳戶資料、證書及證書密碼不會傳送給開發者。
- **不使用雲端處理申報資料：** 程式沒有開發者雲端帳戶，亦不會把申報資料上載至開發者伺服器。產生的 IDES ZIP 由您自行檢查，並透過您自己的 IDES 帳戶上載。
- **本機紀錄加密：** `fatca-records.json` 使用 Windows DPAPI 加密，綁定該電腦上的 Windows 使用者帳戶；複製到另一部電腦或另一帳戶不能直接讀取。
- **本機登入：** 可設定本機密碼及驗證器應用程式雙重驗證（TOTP），閒置後自動鎖定。密碼只用於本機保護，不會傳送給開發者。
- **備份加密：** 選用備份使用 Argon2id 衍生金鑰及 AES-256-GCM 加密。即使您自行把加密備份放進自己的 Google Drive，Google 亦不能讀取內容；此功能預設關閉，必須由您主動啟用。
- **授權驗證：** 啟用或重新驗證授權時，程式只會聯絡 Polar 或 Gumroad 核對授權碼。授權綁定 GIIN 及一部電腦；公司名稱只作顯示，不作綁定條件。
- **其他網絡連接：** 購買、官方網站及 IDES 連結只會在您按下後以瀏覽器開啟。程式不會自動下載 IRS 證書；請自行從官方 IDES 網站取得最新 IRS 公開證書。
- **試用保護：** 試用版只產生標示 EXAMPLE 的示範 ZIP；產生真實申報 ZIP 必須具備有效授權。
- **未簽署執行檔：** Windows 可能顯示 SmartScreen 提示。執行前請核對上方 SHA-256；如雜湊值不符，請勿執行。
- **報告問題：** 請透過 GitHub Issues 報告。切勿公開證書、私人金鑰、密碼、授權碼或真實帳戶資料。

## English

- **Local processing:** FATCA Piggy runs locally on your Windows PC. Its interface listens only on `127.0.0.1` with a random port and a per-run token. Account data, your certificate, and its password are not sent to the developer.
- **No cloud processing of reporting data:** There is no developer cloud account, and reporting data is not uploaded to a developer server. You review the generated IDES ZIP and upload it yourself through your own IDES account.
- **Encrypted local records:** `fatca-records.json` is encrypted with Windows DPAPI and bound to your Windows user account on that PC. It cannot be read directly under another account or on another PC.
- **Local sign-in:** You can set a local password and authenticator-app two-factor authentication (TOTP), with automatic locking after inactivity. The password protects local access only and is not sent to the developer.
- **Encrypted backup:** Optional backups use Argon2id key derivation and AES-256-GCM encryption. If you choose to place an encrypted backup in your own Google Drive, Google cannot read its contents. This feature is off by default and must be enabled by you.
- **Licence verification:** When you activate or revalidate a licence, the app contacts Polar or Gumroad only to verify the key. A licence is bound to one GIIN and one PC; the company name is display-only and is not a binding condition.
- **Other network access:** Purchase, website, and IDES links open in your browser only when you click them. The app does not automatically download the IRS certificate; obtain the latest IRS public certificate yourself from the official IDES website.
- **Trial protection:** The trial produces EXAMPLE-marked demo ZIPs only. A valid licence is required to generate a real filing ZIP.
- **Unsigned executable:** Windows may show a SmartScreen warning. Verify the SHA-256 above before running the file; do not run it if the hash does not match.
- **Reporting issues:** Report issues through GitHub Issues. Never publish your certificate, private key, password, licence key, or real account data.

## 简体中文

- **本地处理：** FATCA Piggy 在您的 Windows 电脑本地运行，界面只连接 `127.0.0.1` 随机端口，并使用每次启动生成的令牌。账户数据、证书及证书密码不会发送给开发者。
- **不使用云端处理申报数据：** 程序没有开发者云端账户，也不会把申报数据上传至开发者服务器。生成的 IDES ZIP 由您自行检查，并通过您自己的 IDES 账户上传。
- **本地记录加密：** `fatca-records.json` 使用 Windows DPAPI 加密，绑定该电脑上的 Windows 用户账户；复制到另一台电脑或另一账户不能直接读取。
- **本地登录：** 可设置本地密码及验证器应用双重验证（TOTP），闲置后自动锁定。密码只用于本地保护，不会发送给开发者。
- **备份加密：** 可选备份使用 Argon2id 派生密钥及 AES-256-GCM 加密。即使您自行把加密备份放进自己的 Google Drive，Google 也不能读取内容；此功能默认关闭，必须由您主动启用。
- **授权验证：** 激活或重新验证授权时，程序只会联系 Polar 或 Gumroad 核对授权码。授权绑定 GIIN 及一台电脑；公司名称只作显示，不作绑定条件。
- **其他网络连接：** 购买、官方网站及 IDES 链接只会在您点击后以浏览器打开。程序不会自动下载 IRS 证书；请自行从官方 IDES 网站取得最新 IRS 公开证书。
- **试用保护：** 试用版只生成标示 EXAMPLE 的示范 ZIP；生成真实申报 ZIP 必须具备有效授权。
- **未签名可执行文件：** Windows 可能显示 SmartScreen 提示。运行前请核对上方 SHA-256；如哈希值不符，请勿运行。
- **报告问题：** 请通过 GitHub Issues 报告。切勿公开证书、私钥、密码、授权码或真实账户数据。

## 日本語

- **ローカル処理：** FATCA Piggy は Windows PC 上でローカルに動作します。画面はランダムポートの `127.0.0.1` のみに接続し、起動ごとのトークンを使用します。口座データ、証明書、証明書パスワードが開発者へ送信されることはありません。
- **申告データのクラウド処理なし：** 開発者のクラウドアカウントはなく、申告データが開発者サーバーへアップロードされることもありません。生成された IDES ZIP はご自身で確認し、ご自身の IDES アカウントからアップロードしてください。
- **ローカル記録の暗号化：** `fatca-records.json` は Windows DPAPI で暗号化され、その PC の Windows ユーザーアカウントに結び付けられます。別アカウントや別 PC では直接読み取れません。
- **ローカルサインイン：** ローカルパスワードと認証アプリによる二要素認証（TOTP）を設定でき、一定時間操作がないと自動ロックします。パスワードはローカル保護専用で、開発者へ送信されません。
- **暗号化バックアップ：** 任意のバックアップは Argon2id による鍵導出と AES-256-GCM 暗号化を使用します。暗号化バックアップをご自身の Google Drive に置いても、Google は内容を読めません。この機能は既定で無効であり、ご自身で有効化する必要があります。
- **ライセンス確認：** ライセンスの有効化または再確認時に、アプリはキー確認のためだけに Polar または Gumroad へ接続します。ライセンスは 1 つの GIIN と 1 台の PC に結び付けられ、会社名は表示専用で結び付け条件ではありません。
- **その他のネットワーク接続：** 購入、公式サイト、IDES のリンクはクリックした場合のみブラウザで開きます。アプリが IRS 証明書を自動ダウンロードすることはありません。最新の IRS 公開証明書は公式 IDES サイトからご自身で取得してください。
- **試用版の保護：** 試用版は EXAMPLE と表示されたデモ ZIP のみを生成します。実際の申告 ZIP の生成には有効なライセンスが必要です。
- **未署名の実行ファイル：** Windows が SmartScreen 警告を表示する場合があります。実行前に上記の SHA-256 を確認し、一致しない場合は実行しないでください。
- **問題の報告：** GitHub Issues から報告してください。証明書、秘密鍵、パスワード、ライセンスキー、実際の口座データを公開しないでください。

## 한국어

- **로컬 처리:** FATCA Piggy는 Windows PC에서 로컬로 실행됩니다. 인터페이스는 임의 포트의 `127.0.0.1`에만 연결되며 실행마다 생성되는 토큰을 사용합니다. 계좌 데이터, 인증서 및 인증서 비밀번호는 개발자에게 전송되지 않습니다.
- **신고 데이터 클라우드 처리 없음:** 개발자 클라우드 계정이 없으며 신고 데이터가 개발자 서버에 업로드되지 않습니다. 생성된 IDES ZIP은 직접 확인한 후 본인의 IDES 계정으로 업로드해야 합니다.
- **로컬 기록 암호화:** `fatca-records.json`은 Windows DPAPI로 암호화되어 해당 PC의 Windows 사용자 계정에 연결됩니다. 다른 계정이나 다른 PC에서는 직접 읽을 수 없습니다.
- **로컬 로그인:** 로컬 비밀번호와 인증 앱 2단계 인증(TOTP)을 설정할 수 있으며, 일정 시간 사용하지 않으면 자동으로 잠깁니다. 비밀번호는 로컬 보호 전용이며 개발자에게 전송되지 않습니다.
- **암호화 백업:** 선택적 백업은 Argon2id 키 파생과 AES-256-GCM 암호화를 사용합니다. 암호화 백업을 본인의 Google Drive에 저장해도 Google은 내용을 읽을 수 없습니다. 이 기능은 기본적으로 꺼져 있으며 직접 활성화해야 합니다.
- **라이선스 확인:** 라이선스를 활성화하거나 다시 확인할 때 앱은 키 확인을 위해서만 Polar 또는 Gumroad에 연결합니다. 라이선스는 GIIN 1개와 PC 1대에 연결되며, 회사명은 표시 전용이고 연결 조건이 아닙니다.
- **기타 네트워크 연결:** 구매, 공식 웹사이트 및 IDES 링크는 클릭할 때만 브라우저에서 열립니다. 앱은 IRS 인증서를 자동으로 다운로드하지 않습니다. 최신 IRS 공개 인증서는 공식 IDES 웹사이트에서 직접 받으십시오.
- **체험판 보호:** 체험판은 EXAMPLE로 표시된 데모 ZIP만 생성합니다. 실제 신고 ZIP을 생성하려면 유효한 라이선스가 필요합니다.
- **서명되지 않은 실행 파일:** Windows에서 SmartScreen 경고가 표시될 수 있습니다. 실행 전에 위 SHA-256을 확인하고, 일치하지 않으면 실행하지 마십시오.
- **문제 보고:** GitHub Issues를 통해 보고하십시오. 인증서, 개인 키, 비밀번호, 라이선스 키 또는 실제 계좌 데이터를 공개하지 마십시오.

## Español

- **Procesamiento local:** FATCA Piggy se ejecuta localmente en su PC con Windows. Su interfaz escucha solo en `127.0.0.1` con un puerto aleatorio y un token generado en cada ejecución. Los datos de cuentas, su certificado y su contraseña no se envían al desarrollador.
- **Sin procesamiento en la nube de los datos de reporte:** No existe una cuenta en la nube del desarrollador y los datos de reporte no se suben a un servidor del desarrollador. Usted revisa el ZIP de IDES generado y lo sube mediante su propia cuenta de IDES.
- **Registros locales cifrados:** `fatca-records.json` se cifra con Windows DPAPI y queda vinculado a su cuenta de usuario de Windows en ese PC. No puede leerse directamente desde otra cuenta u otro PC.
- **Inicio de sesión local:** Puede establecer una contraseña local y autenticación de dos factores mediante una aplicación autenticadora (TOTP), con bloqueo automático por inactividad. La contraseña protege solo el acceso local y no se envía al desarrollador.
- **Copia de seguridad cifrada:** Las copias opcionales usan derivación de clave Argon2id y cifrado AES-256-GCM. Si decide guardar una copia cifrada en su propio Google Drive, Google no podrá leer su contenido. Esta función está desactivada de forma predeterminada y debe activarla usted.
- **Verificación de licencia:** Al activar o revalidar una licencia, la aplicación contacta con Polar o Gumroad solo para verificar la clave. La licencia está vinculada a un GIIN y a un PC; el nombre de la empresa es solo informativo y no es una condición de vinculación.
- **Otro acceso a la red:** Los enlaces de compra, sitio web e IDES se abren en el navegador solo cuando hace clic en ellos. La aplicación no descarga automáticamente el certificado del IRS; obtenga usted mismo el certificado público más reciente del IRS desde el sitio oficial de IDES.
- **Protección de la versión de prueba:** La versión de prueba solo genera ZIP de demostración marcados como EXAMPLE. Se requiere una licencia válida para generar un ZIP de presentación real.
- **Ejecutable sin firmar:** Windows puede mostrar una advertencia de SmartScreen. Verifique el SHA-256 anterior antes de ejecutar el archivo; no lo ejecute si el hash no coincide.
- **Informe de problemas:** Informe de los problemas mediante GitHub Issues. Nunca publique su certificado, clave privada, contraseña, clave de licencia ni datos reales de cuentas.

## Deutsch

- **Lokale Verarbeitung:** FATCA Piggy läuft lokal auf Ihrem Windows-PC. Die Oberfläche ist nur über `127.0.0.1` mit einem zufälligen Port und einem bei jedem Start erzeugten Token erreichbar. Kontodaten, Ihr Zertifikat und dessen Passwort werden nicht an den Entwickler gesendet.
- **Keine Cloud-Verarbeitung der Meldedaten:** Es gibt kein Cloud-Konto des Entwicklers, und Meldedaten werden nicht auf einen Entwicklerserver hochgeladen. Sie prüfen die erzeugte IDES-ZIP-Datei selbst und laden sie über Ihr eigenes IDES-Konto hoch.
- **Verschlüsselte lokale Datensätze:** `fatca-records.json` wird mit Windows DPAPI verschlüsselt und an Ihr Windows-Benutzerkonto auf diesem PC gebunden. Sie kann unter einem anderen Konto oder auf einem anderen PC nicht direkt gelesen werden.
- **Lokale Anmeldung:** Sie können ein lokales Passwort und eine Zwei-Faktor-Authentifizierung per Authenticator-App (TOTP) einrichten, mit automatischer Sperrung bei Inaktivität. Das Passwort schützt nur den lokalen Zugriff und wird nicht an den Entwickler gesendet.
- **Verschlüsselte Sicherung:** Optionale Sicherungen verwenden Argon2id-Schlüsselableitung und AES-256-GCM-Verschlüsselung. Wenn Sie eine verschlüsselte Sicherung in Ihrem eigenen Google Drive ablegen, kann Google deren Inhalt nicht lesen. Diese Funktion ist standardmäßig deaktiviert und muss von Ihnen aktiviert werden.
- **Lizenzprüfung:** Bei Aktivierung oder erneuter Prüfung einer Lizenz kontaktiert die App Polar oder Gumroad nur zur Überprüfung des Schlüssels. Eine Lizenz ist an eine GIIN und einen PC gebunden; der Firmenname dient nur zur Anzeige und ist keine Bindungsbedingung.
- **Sonstiger Netzwerkzugriff:** Kauf-, Website- und IDES-Links öffnen sich nur nach Ihrem Klick im Browser. Die App lädt das IRS-Zertifikat nicht automatisch herunter; beziehen Sie das aktuelle öffentliche IRS-Zertifikat selbst von der offiziellen IDES-Website.
- **Schutz der Testversion:** Die Testversion erzeugt nur als EXAMPLE gekennzeichnete Demo-ZIP-Dateien. Für eine echte Einreichungs-ZIP-Datei ist eine gültige Lizenz erforderlich.
- **Nicht signierte ausführbare Datei:** Windows kann eine SmartScreen-Warnung anzeigen. Prüfen Sie vor dem Ausführen die oben angegebene SHA-256; führen Sie die Datei bei abweichendem Hash nicht aus.
- **Probleme melden:** Melden Sie Probleme über GitHub Issues. Veröffentlichen Sie niemals Ihr Zertifikat, Ihren privaten Schlüssel, Ihr Passwort, Ihren Lizenzschlüssel oder echte Kontodaten.
