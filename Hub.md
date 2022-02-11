# Hub

外部プログラム([tetsimu2_hub](https://github.com/cuboktahedron/tetsimu2_hub))を通して[solution-finder](https://github.com/knewjade/solution-finder/)によるPerfectClearの探索や、AI([cold-clear](https://github.com/MinusKelvin/cold-clear))によるTutor機能といったパワフルな機能が利用できます。

利用するには事前に、必要な設定やファイルをDLして起動しておく必要があります。  
参照：[External](https://github.com/cuboktahedron/tetsimu2/wiki/Simu#external)

## Analyze

solution-finderを使用して現在のフィールドとネクストからPerfectClearの探索が行えます。  
Analyzeボタンを押すと以下で指定した設定でPerfectClearの探索を行います。  
※結果はsolution-finderをインストール先のoutput ディレクトリの配下に出力されます。

- Clear line

  PerfectClearのライン数を指定します。  
  0を指定した場合は現在のフィールドから自動判別します。

- Use hold

  ホールドの使用有無を指定します。チェックを外すとホールドを使用しません。

- Drop type

  ミノの設置方法について指定します。  
  この指定はsolution-finderの「path --drop」コマンドの5つの設定(softdrop, harddrop, tss, tsd, tst)に対応しています。

## Tutor

  Startボタンを押すと、Tutorとの連携が始まり、現在のフィールド、ネクストを元に次の手が示されます。  
  連携を止めるときは、Stopボタンを押してください。