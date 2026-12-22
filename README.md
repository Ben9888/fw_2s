# 20261223 099C by Leon
- signal log 的 scode／sno 濾掉逗號
# 20261126 099C by Leon
# 20260915 099C by Leon
- 工程APP顯示調整
# 20260604 098C by Leon
- 智慧插做重啟日誌紀錄
- MQTT感次測器Loop異常過濾
- HB.log的全時紀錄
# 20260401 097C by Leon
- 修正異常退出鐵捲門占線問題
# 20260323 097C by Leon
- flash write read 更新
- 單一鐵捲門、鐵捲門優先(調整)
- HB六次失敗，重開智慧插座(每天一次)(調整)
- HB失敗CA下載(每天一次)(調整)
# 20260211 097C by Leon
- 單一鐵捲門、鐵捲門優先
- HB六次失敗，重開智慧插座(每天一次)
- HB失敗CA下載(每天一次)
- NTP時間校正改固定IP
# 20260206 096C by Leon
095C同步096C
# 20251224 095C by Leon
取消單一連線(096C上線)
# 20251210 095C by Leon
- Log分類
- 時間是否校正確認（網路時間）
- 系統時間錯誤導致重複開機的偵測與紀錄
- HB 失敗四次後執行 DHCP 重置
- 每小時紀錄 CPU、記憶體使用
- 網路供應商相關紀錄
- 攝影機單一連線紀錄
- 鐵捲門操作紀錄

# 20250225 091C by Ben
## 減少CONSOLE DEBUG 訊號
## 重整上傳log 格式為時間+訊息

# 20250307 091C by Ben
## 解決 console 出現/bin/sh: pipe call failed及/bin/sh: can't load library 'libc.so.0'

# 20250313 091C by Ben
## 有DHCP IP HB測試網路不通,執行指令,網路初始化
## 若網路初始化,HB測試網路還是不通,2小時後重開機.

# 20250325 091c by Ben
## 若網路初始化,HB測試網路還是不通,設定與漢唐相同五次

# 20250326 091c by Ben
## HB測試網路還是不通,第五次重新DHCP 重新更新保全機端網址,第六次HB不通重新開機 以避免機動員過度出勤
## 修改 HB HTTPS傳送時發生403 不需重新下載憑證

# 20250514 091C by Ben
## 解決上傳log過多換行狀況


#20250625 092C by Ben
