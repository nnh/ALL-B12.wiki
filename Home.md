# ALL-B12　定期モニタリングレポート用データ出力手順
## フォルダの作成
1) 以下の、4つのファイル名から該当する時期のフォルダを作成する
precleaning　cleaning　CRFreview  final
2) 1)で作成したフォルダ内に以下の2つのフォルダを作成する
rawdata
output
input（sheet_name.csv, CTCAEv4.0.csv)
3) rawdataの中にダウンロードしたCSV（OKBのものを除く）をコピー
### 逸脱シートのもととなるシートの出力
4) ALL-B12-chemical-deviation.R　を実行
### 逸脱判定式に基づく逸脱一覧の出力
5) rawdataにdeviationsのCSVを入れる
6) ALL-B12_deviationlist.Rの実行




