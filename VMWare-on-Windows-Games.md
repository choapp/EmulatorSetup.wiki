ここはVMWare上でインストールしたゲームに関する情報をまとめる予定

#Memo
-ClassicゲームをVMware上のクライアントで起動する場合にDirectXのエラーが出ることがある
.vmxファイル末尾に以下を追記する
svga.spoof16bppHost = "true”
