#Pear PC

https://pearpc.sourceforge.net/getstart.html

#簡易版ですがConfigファイルとBatファイルを作成する補助プログラムを作成しました

https://choapp.github.io/Tools/2PearPC.html

#起動バッチファイル作成
##任意のファイル名.bat

.\ppc.exe 作成したConfigファイル名.cfg

#起動Configファイルの作成
##任意のファイル名.cfg

ppc_start_resolution = "1024x768x32" 
ppc_start_full_screen = 0
redraw_interval_msec = 10
key_compose_dialog = "F11"
key_change_cd_0 = "none"
key_toggle_mouse_grab = "F12"
key_toggle_full_screen = "Alt+Return"
prom_bootmethod = "select"
prom_env_bootargs = ""
prom_env_machargs = ""
prom_driver_graphic = "video.x"
page_table_pa = 0x00300000
cpu_pvr = 0x00088302
memory_size = 0x10000000
pci_ide0_master_installed = 1
pci_ide0_master_image = "任意のディスク名"
pci_ide0_master_type = "hd"
pci_ide0_slave_installed = 1
pci_ide0_slave_image = "任意のインストールディスク名"
pci_ide0_slave_type = "cdrom"
pci_3c90x_installed = 0
pci_3c90x_mac = "11:22:33:44:55:66"
pci_rtl8139_installed = 0
pci_rtl8139_mac = "AA:BB:CC:00:11:22"
pci_usb_installed = 0
pci_serial_installed = 0
nvram_file = "nvram"

#メモ

##Mac OS X 10.0では起動しない

https://www.emaculation.com/forum/viewtopic.php?t=1383
