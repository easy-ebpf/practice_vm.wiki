因為你剛拿到一個新的ISO時，未必會知道它的開機流程、延遲長怎樣，所以視覺上看到VM build的過程的反饋就變得很重要了。

# 本地Debug
- 基本上什麼都不用做，他視窗就會自己跳出來了。
- (如果source中有headless的選項，記得改false)


# SSH Debug
- 建議使用qemu的source，然後把headless選項改true。
- 它會自己開一個vnc，然後在你指令執行的下方給你port跟vnc密碼，你只要用個VNC client連進去，然後打密碼就可以。
- vnc host記得設成你有連線的介面的ip:
  - e.g. 如果你有用VPN連線到你的機器，就要用你機器在VPN界面上取得的IP(假設是`192.168.x.x`)。
  - 不然不管你是設127.0.0.1或是其它介面的ip(e.g. 172.23.x.x)，你都是連不到的。