## はじめてのFPGA
- PYNQ-Z1 

### プロジェクト作成
- http://yuki-sato.com/wordpress/2014/12/30/zynq4/
 - https://reference.digilentinc.com/reference/programmable-logic/pynq-z1/start
  - 下記二つをダウンロード
  - Master XDC
  - Zynq Presets
 - チップは`XC7Z020-1CLG400C`
- http://yuki-sato.com/wordpress/2014/12/31/zynq6/
- Presets->Apply configuration -> .tcl

### Bitstreamをつくるまで
- Verilog書く
- Pin assign
 - RTLAnalysis -> Elaborated Design
 - LVCMOSx.xとかいうのは電圧なので、そのポートに合わせたものにすればよい？
  - たとえばスイッチやLEDならLVCMOS33
- Run Synthesis
- Run Implementation
- Generate Bitstream

### 書き出し&読み込ませる
- `.bit`ファイルと`.tcl`ファイルが必要。
 - File -> Export -> Export Bitstream file...
  - たとえば`test.bit`として書き出し
 - Open Block Design -> Export -> Export Block Design
  - たとえば`test.tcl`として書き出し

- PYNQに配置
 - smb://192.168.2.99/xilinx
  - `pynq/bitstream/`に`test.bit`と`test.tcl`を書き出し
- PYNQでFPGAに読み込ませる
  - http://192.168.2.99:9090
   - 適当なnotebookを作成して以下を実行
````
from pynq import Overlay

Overlay("test.bit").download()
````

### 問題点
- `Overlay("test.bit").download()`するとjupyter notebookやsmbが応答しなくなる。
 - でもFPGA部分は動作している
 - どうすればいいんだろう

### 参考URL
- http://www.pynq.io/
- http://pynq.readthedocs.io/en/latest/
- http://192.168.2.99:9090
- http://yuki-sato.com/wordpress/2014/12/30/zynq4/
- http://yuki-sato.com/wordpress/2014/12/31/zynq6/
- https://reference.digilentinc.com/reference/programmable-logic/pynq-z1/reference-manual#basic_io
 - スイッチ・LEDのIOピン配置が書かれている。
