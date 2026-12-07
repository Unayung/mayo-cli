# mayo

在終端機操作 MayoHR Apollo XE：網頁打卡、查剩餘假別、看請假紀錄、送請假單。
做的事跟 https://apolloxe.mayohr.com/ta?id=webpunch 和請假頁一樣，只是不用開瀏覽器。

單一檔案，Python 3.8 以上，只用標準函式庫，不需要安裝任何套件。

> **非官方工具。** 與 MAYO 人力資源（MAYO Human Capital）無關，也未經授權。
> 使用的 API 沒有公開文件，是從網頁的 JS bundle 和錄下的瀏覽器請求讀出來的，
> 對方改版就可能失效。打卡和請假都會寫進正式出勤紀錄，請只用在自己的帳號上，
> 並先確認公司規定。

## 安裝

```bash
git clone https://github.com/Unayung/mayo-cli.git
cd mayo-cli
chmod +x mayo
ln -s "$PWD/mayo" ~/.local/bin/mayo   # 選用：放進 PATH
```

## 功能

### 登入

```bash
mayo login --user you@company.com     # 互動輸入密碼
mayo whoami
mayo logout
```

- 密碼不會存下來。登入後只保留 session cookie（約 10 天）和 refresh token，
  到期前 CLI 會自動換新。兩週內至少用一次，就不必再登入。
- 狀態檔在 `~/.config/mayo/state.json`，權限 0600。設 `MAYO_HOME` 可以換位置，
  設 `MAYO_COOKIE` 可以直接指定 cookie。

### 打卡

```bash
mayo status                     # 今天的班表，現在可以打哪一種卡
mayo punch in                   # 上班
mayo punch out                  # 下班
mayo punch break                # 休息開始
mayo punch break-end            # 休息結束
mayo punch in --dry-run         # 只印出要送的內容，不打卡
mayo punch out --reason "客戶會議"
mayo log                        # 最近 7 天的打卡紀錄
mayo log --since 2026-10-01 --kind rest   # 休息紀錄（另有 out：外出）
```

- 打卡前會先查網頁當下會顯示哪顆按鈕，網頁不讓按的 CLI 也不送。
  例如還沒打上班就打下班，會直接回錯誤（exit code 2）。
- 公司若有設定「延後下班須填理由」，超過寬限時間才打下班卡時，CLI 會要求加
  `--reason`，以「個人因素」送出，跟網頁的流程相同。提早上班也是一樣。

### 查假、請假

```bash
mayo leave balance                       # 剩餘假別（時數與到期日）
mayo leave list --year 2026              # 請假紀錄與簽核狀態
mayo leave apply 特休 --date 2026-10-16 --reason 家事             # 預覽
mayo leave apply 特休 --date 2026-10-16 --reason 家事 --yes       # 送出
mayo leave apply 事假 --date 2026-10-16 --start 14:00 --reason 看醫生 --yes
mayo leave apply 特休 --date 2026-10-20 --to 2026-10-22 --reason 旅遊 --yes
mayo leave cancel <假單 ID>                        # 預覽要刪除或撤銷
mayo leave cancel <假單 ID> --yes                  # 刪除簽核中的假單
mayo leave cancel <假單 ID> --reason 行程取消 --yes  # 撤銷已核准的假單
```

- 假別可以填名稱（`特休`）或代碼（`H1001`），可用的選項以 `mayo leave balance` 為準。
- 沒給 `--start` / `--end` 時，預設用當天班表的上下班時間。
- 請假時數由伺服器依班表計算，午休會自動扣掉。要自己指定可以用 `--minutes`。
- 代理人預設用你在系統裡設定的代理人，「代理簽核」與「表單類型」也沿用網頁的預設值。
- 沒加 `--yes` 只會預覽，不會送出。送出後會通知代理人和簽核主管。
- `leave cancel` 依假單狀態決定動作，規則跟網頁一樣：還沒有人簽過的「簽核中」假單或被退回的假單
  會直接刪除；「已核准」的假單要填撤銷原因，撤銷本身也要送簽。其他狀態網頁不提供按鈕，CLI 也不做。
  假單 ID 可以用 `mayo leave list` 查。

### 主管簽核

```bash
mayo pending                              # 等你簽的單：假別、期間、理由、代理人、附件數
mayo approve 8decb417 72fd881a            # 預覽要核准的單（FormId 打前幾碼就好）
mayo approve 8decb417 72fd881a --yes      # 核准
mayo approve --all --yes                  # 全部核准，請假以外的單（例如忘打卡）也會一起核准
mayo approve 8decb417 --comment 好 --yes  # 附簽核意見
```

- 用的是網頁「批次簽核」的同一支 API，送出的內容也跟網頁一樣。
- 你這關簽完不代表假單已核准：要多層簽核的單會送到下一位主管，`mayo pending` 就不會再列出來。
- `--all --yes` 會簽掉送出當下所有待簽的單，預覽之後才送進來的單也包括在內。只想簽看過的單，請用 FormId 指定。
- 核准後不能從主管端收回，只能由申請人自己撤銷。

### 給腳本與 agent 用

- 每個指令都支援 `--json`，輸出格式是 `{"ok": true, "data": ...}`。
- Exit code：0 成功、1 錯誤、2 用法錯誤或現在不能做、3 未登入、4 網路錯誤。
- `mayo api-map` 列出目前已知的 endpoint。
- `mayo raw GET pt/api/<path>` 可以呼叫 CLI 還沒包裝的 API。
- `SKILL.md` 是給 Claude Code 這類 agent 讀的使用說明。

## 限制

- **只支援帳號密碼登入。** Microsoft、Google、Okta 這類單一登入的帳號不能用。
  如果登入頁要求 reCAPTCHA（例如連續輸錯密碼後），CLI 會登入失敗，請先到網頁登入一次。
- **只支援單一公司。** 一個帳號掛多家公司、登入後要選公司的情況沒有處理。
- **只有網頁打卡。** 不支援 App 定位打卡和 QR Code 打卡。公司沒開放網頁打卡，
  或限制了打卡 IP，CLI 也一樣打不了，這些都由伺服器判斷。
- **超時打卡只支援「個人因素」。** 網頁上另一個選項「因公（加班）」沒有實作。
- **請假只支援一般假別。** 不支援特殊假別（婚假、喪假、產假等需要另外申請的假）、
  附件上傳、代理他人申請。一張假單只能填一種假別。
- **「撤銷簽核中」的假單不能用 CLI 收回撤銷申請。** 請到網頁操作。
- **休息和外出紀錄的顯示格式是暫定的。** 上下班紀錄會整理成「日期 / 上班 / 下班 / 地點」一天一列。
  休息和外出還沒看過真實資料，欄位名稱對不上時會直接印出所有非空欄位。`--json` 會給完整資料。
- **沒有加班單、忘打卡申請。** 主管可以用 `mayo approve` 簽核別人送來的忘打卡申請，但不能自己送。
- **簽核只能同意。** 退回、轉簽、加簽請到網頁操作。
- **時間以本機時區計算。** 請確認電腦時區跟公司一致（例如 Asia/Taipei）。
- **測試狀態。** 查詢類指令都用真實帳號跑過。上班打卡實際送出過，`mayo log` 也讀得到那筆紀錄
  （IP 打卡）。請假的送出和刪除也實際跑過一次（送一張測試假單後立即刪除）。下班卡和休息卡送的是
  同一個 API，只差打卡類型代碼，還沒實際打過。撤銷已核准假單還沒實際送出過，是照網頁原始碼實作的。

## 測試

```bash
python3 test_mayo.py
```

## 授權

MIT
