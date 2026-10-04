# CLI Reference

`vtotp` はクロスプラットフォーム（Windows / Linux / macOS）で動作する、**安全な Vault への鍵分離型 TOTP CLI 認証ツール**です。  
コマンド逆引き早見表から、各サブコマンドの仕様・オプション・導入バージョン・実行例を確認できます。

---

## 📘 サブコマンド一覧（逆引き早見表）

日常的な TOTP 生成は、サブコマンドを省略して **`vtotp <service>`** のみで実行可能です。

| コマンド | エイリアス | 主な用途 | 主なオプション | 導入Ver |
| :--- | :---: | :--- | :--- | :---: |
| [`init`](#init) | - | マスターキー作成・ストレージ初期化 | `--key`, `--lang` | v0.1.0 |
| [`generate`](#generate) | `get`, `-g` | TOTP コード生成 | `--key`, `--storage`, `--lang` | v0.1.0 |
| *(省略形)* | *(なし)* | `vtotp SERVICE` で `generate` と同等 | - | v0.1.0 |
| [`add`](#add) | - | 新規サービス登録 | `--issuer`, `--stdin`, `--lang` | v0.1.0 |
| [`list`](#list) | `ls` | 登録サービス一覧表示 | `--key`, `--storage`, `--lang` | v0.1.0 |
| [`remove`](#remove) | `rm` | サービス削除 | `--force` | v0.1.0 |
| [`rekey`](#rekey) | - | マスターキー更新・再暗号化 | `--key`, `--storage` | v0.1.0 |
| [`config`](#config) | - | 設定確認・言語更新 | `--lang`, `set language` | v0.2.0 |

---

## ⚙️ CLI の基本ルール

### 1. Strict Syntax（引数順序の規則）
誤認や機密漏洩を防ぐため、引数の順序が厳格に定義されています。
* **SERVICE は必ずサブコマンド直後に配置**
* **オプションフラグ（`-l` や `-k` など）は SERVICE の後ろに配置**

```powershell
vtotp get github -l ja    # 正しい指定
vtotp get -l ja github    # 構文エラー（終了コード 2）
```

### 2. 出力ストリームの分離
UNIX 哲学に基づき、パイプライン連携を考慮して出力が分離されています。
* **標準出力 (`stdout`)**: TOTP コード、一覧テーブル、設定内容
* **標準エラー出力 (`stderr`)**: プログレスバー、警告、対話プロンプト  
→ `vtotp github | Set-Clipboard` を実行すると、**6 桁コードのみ**がクリップボードに渡ります。

### 3. パスの自動正規化
Windows の「パスのコピー」などで混入する前後の引用符（`"` や `'`）および不要な空白は自動的に除去されます。

### 4. パラメータの解決優先順位
1. CLI 引数（`-k`, `-l` 等）
2. 環境変数（`VTOTP_KEY_PATH`, `VTOTP_LANG`）
3. 設定ファイル（`~/.vtotp/config.json`）
4. OS ロケール
5. 既定値（`en`）

---

## 🧭 グローバルオプション

| オプション | 短縮形 | 説明 | 導入Ver |
| :--- | :---: | :--- | :---: |
| `--help` | `-h` | ヘルプ表示（引数なし実行時も自動表示） | v0.1.0 |
| `--version` | - | バージョン情報の表示 | v0.1.0 |

---

## 🛠 サブコマンド詳細

<a id="init"></a>
### `init` — マスターキー作成・ストレージ初期化

新しいマスターキー（AES-256 用 32 バイト）と暗号化ストレージを作成し、初期設定を行います。

#### 構文
```text
vtotp init [-k KEY] [-l {en,ja}]
```

#### オプション
| オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `--key` | `-k` | Path | 新規作成する鍵ファイルの保存先（省略時は対話入力） | v0.1.0 |
| `--lang` | `-l` | `en`/`ja` | 初期設定言語（省略時は対話入力） | v0.2.0 |

#### 実行例
```powershell
vtotp init
vtotp init --key "C:\Vault\master.key" -l ja
```

---

<a id="generate"></a>
### `generate` / `get` / `-g` — TOTP コード生成

登録済みサービスに対応する現在の TOTP ワンタイムパスワード（6 桁）を生成します。

#### 構文
```text
vtotp generate SERVICE [-k KEY] [--storage STORAGE] [-l {en,ja}]
vtotp get SERVICE ...
vtotp -g SERVICE ...
vtotp SERVICE ...       # 省略形（日常利用推奨）
```

#### オプション
| 引数 / オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `SERVICE` | - | 文字列 | 登録済みサービス名（**必須・サブコマンド直後**） | v0.1.0 |
| `--key` | `-k` | Path | マスターキーのパス | v0.1.0 |
| `--storage` | - | Path | 暗号化ストレージのパス | v0.1.0 |
| `--lang` | `-l` | `en`/`ja` | 一時的な表示言語 | v0.2.0 |

#### 実行例
```powershell
# 画面にコードを表示
vtotp github

# クリップボードへコピー（プログレスバーは画面に残り、コードのみコピー）
vtotp github | Set-Clipboard   # PowerShell
vtotp github | clip            # CMD
vtotp github | pbcopy          # macOS
vtotp github | xclip -sel clip # Linux
```

---

<a id="add"></a>
### `add` — 新規サービス登録

新しいサービス名と TOTP シークレット（Base32）を暗号化ストレージに登録します。

#### 構文
```text
vtotp add SERVICE [--issuer ISSUER] [--stdin] [-k KEY] [--storage STORAGE] [-l {en,ja}]
```

#### オプション
| 引数 / オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `SERVICE` | - | 文字列 | 登録サービス名（**必須・サブコマンド直後**） | v0.1.0 |
| `--issuer` | - | 文字列 | サービスの発行者名（例: `Amazon`, `Google`） | v0.1.0 |
| `--stdin` | - | フラグ | 標準入力からシークレットを読み込む（パイプ用） | **v0.3.0** |
| `--key` | `-k` | Path | マスターキーのパス | v0.1.0 |
| `--storage` | - | Path | 暗号化ストレージのパス | v0.1.0 |
| `--lang` | `-l` | `en`/`ja` | 一時的な表示言語 | v0.2.0 |

> [!WARNING]
> **廃止オプション**: `--secret` / `-s` は **v0.3.0 で完全に廃止**されました。  
> シェル履歴やプロセス一覧への機密露出を防ぐため、指定された場合は安全な固定エラー（終了コード 2）で即座に拒否されます。

#### 実行例
```powershell
# 対話入力（マスキングされ画面や履歴に残らない）
vtotp add github

# 発行者を指定して対話入力
vtotp add aws --issuer Amazon

# パイプ経由で流し込み
Get-Content secret.txt | vtotp add google --stdin
```

---

<a id="list"></a>
### `list` / `ls` — 登録サービス一覧表示

登録されているすべてのサービス名および発行者をテーブル形式で表示します。

#### 構文
```text
vtotp list [-k KEY] [--storage STORAGE] [-l {en,ja}]
vtotp ls ...
```

#### オプション
| オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `--lang` | `-l` | `en`/`ja` | 表示言語（ヘッダー行に反映） | v0.2.0 |
| `--key` | `-k` | Path | マスターキーのパス | v0.1.0 |
| `--storage` | - | Path | 暗号化ストレージのパス | v0.1.0 |

> [!NOTE]
> 登録サービスが 0 件の場合は何も出力されず、正常終了（終了コード 0）となります。

#### 実行例
```powershell
vtotp list -l ja
vtotp ls -l en
```

---

<a id="remove"></a>
### `remove` / `rm` — サービス削除

指定したサービスを暗号化ストレージから削除します。

#### 構文
```text
vtotp remove SERVICE [-f] [-k KEY] [--storage STORAGE] [-l {en,ja}]
vtotp rm SERVICE [-f] ...
```

#### オプション
| 引数 / オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `SERVICE` | - | 文字列 | 削除対象のサービス名（**必須・サブコマンド直後**） | v0.1.0 |
| `--force` | `-f` | フラグ | 削除前の確認プロンプトをスキップして即座に削除 | v0.1.0 |
| `--key` | `-k` | Path | マスターキーのパス | v0.1.0 |
| `--storage` | - | Path | 暗号化ストレージのパス | v0.1.0 |
| `--lang` | `-l` | `en`/`ja` | 一時的な表示言語 | v0.2.0 |

#### 実行例
```powershell
# 確認プロンプトを経て削除
vtotp remove old-service

# 確認なしで即座に削除
vtotp rm old-service --force
```

---

<a id="rekey"></a>
### `rekey` — マスターキー更新・再暗号化

マスターキーを新しく生成し直し、既存のデータを再暗号化します。

#### 構文
```text
vtotp rekey [-k KEY] [--storage STORAGE] [-l {en,ja}]
```

#### オプション
| オプション | 短縮形 | 引数型 | 説明 | 導入Ver |
| :--- | :---: | :---: | :--- | :---: |
| `--key` | `-k` | Path | 更新対象のマスターキーパス | v0.1.0 |
| `--storage` | - | Path | 暗号化ストレージのパス | v0.1.0 |
| `--lang` | `-l` | `en`/`ja` | 一時的な表示言語 | v0.2.0 |

> [!NOTE]
> **世代管理とローテーション警告**:  
> 旧鍵は `<key>.1`, `<key>.2`, `<key>.3` として順次退避されます。すでに 3 世代が存在する場合は、最古の `<key>.3` が削除される旨の確認プロンプトが表示されます。

#### 実行例
```powershell
vtotp rekey
```

---

<a id="config"></a>
### `config` — 設定確認・言語更新

解決された現在の設定（鍵やストレージのパス、言語）の確認、または言語設定の恒久保存を行います。

#### 構文
```text
# 設定確認
vtotp config

# 言語設定の更新（ショートカット）
vtotp config -l {en,ja}

# 言語設定の更新（標準構文）
vtotp config set language {en,ja}
```

#### オプション
| オプション / 引数 | 説明 | 導入Ver |
| :--- | :--- | :---: |
| `-l`, `--lang` | `config.json` に保存する言語コード | v0.2.0 |
| `set language <lang>` | 標準構文での言語設定更新 | v0.2.0 |

#### 実行例
```powershell
# 設定確認
vtotp config

# 言語設定を恒久的に更新
vtotp config -l ja
vtotp config set language en
```

---

## 🔚 終了コード一覧 (Exit Codes)

スクリプトやパイプライン処理での判定に使用できます。

| コード | 意味 | 主な原因 |
| :---: | :--- | :--- |
| **`0`** | 正常終了 | コマンドが期待通り完了した |
| **`1`** | 一般エラー | ファイル I/O 失敗、アクセス権限エラー、二重登録など |
| **`2`** | 引数エラー | 引数順序違反、廃止オプション使用、非 TTY で `--stdin` 未指定 |
| **`3`** | 鍵エラー | 鍵ファイルが見つからない、または破損（サイズ不正など） |
| **`4`** | ストレージ破損 | ストレージの復号失敗（鍵不一致、データ破損など） |
| **`5`** | 未登録サービス | 指定されたサービスが存在しない（`generate` / `remove`） |
| **`6`** | シークレット不正 | Base32 形式として無効・空 |
| **`7`** | キャンセル | 確認プロンプトで `n`（いいえ）を入力、対話入力時の空入力（中断）、Ctrl+C 中断 |