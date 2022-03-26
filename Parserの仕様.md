# Parserの仕様

`Parser`は以下に示す順序で`DVIInstruction`を出力する．なお，特に断りのない限り，命令は先頭から順番に出力される．

1. `PRE`を出力
1. `POST_POST`を出力
1. `POST`を出力
1. DVIファイルにおいて（`POST`と`POST_POST`を**除く**）`POST`と`POST_POST`の間にある命令をすべて出力
1. 指定されたページの（`BOP`と`EOP`を**含む**）`BOP`と`EOP`の間にある命令をすべて出力

上記の仕様から，`eop`と`bop`，および`eop`と`post`の間にある命令は読み飛ばされうる．これによって読み飛ばされうるのは`fnt_def#`と`nop`だけなので，`Loader`と`Reducer`が「`fnt_def#`は必ず2回入力される」と仮定して実装されていない限り，問題は生じない．