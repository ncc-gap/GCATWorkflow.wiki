Welcome to the GCATWorkflow wiki!

# はじめに
このページでは G-CAT Workflow について、 G-CAT Workflow の将来の開発者に対する使い方とワークフローの作成方法を記述するものです。

## G-CAT Workflow とは
[GenomonPipeline](https://github.com/Genomon-Project/GenomonPipeline) と（ある程度の）互換性を持つゲノム解析パイプラインです。  
GenomonPipeline ではパイプライン制御パッケージとして [Ruffus](http://www.ruffus.org.uk/) を使用していましたが、G-CAT Workflow では [Snakemake](https://snakemake.readthedocs.io/en/stable/) を使用しています。  

## G-CAT Workflow のワークフロー
2020/4/2 現在で G-CAT Workflow には以下3つのワークフローが実装されています。

 1. dna パイプライン
GenomonPipeline dna ラインと同格を目指していますが、pmsingnature, post_analysis, paplot は未搭載です。  
[sv] および [mutation] はステージだけありますが、中身がダミーですので、別途作成する必要があります。
[fastq], [bam_tofastq], [bam_import], [qc] はちゃんと作りました。

![](images/dag_dna.png)

 2. rna パイプライン
GenomonPipeline rna ラインとは別物です。SRA iravプロジェクトで使用していた STAR(2.7.3a) と expression を搭載しています。
入力にシングルリードを許可していることが特徴です。

![](images/dag_rna.png)

 3. germ パイプライン
[parabrics 互換スクリプト](https://github.com/kyamamot/module_box/tree/master/compat-parabricks) を使用したパイプライン。  
アラインメントステージで cram を作成します。

![](images/dag_germ.png)

## 使い方

### インストール方法

shirokane もしくは DDBJ スパコンで動作させることを想定していますが、 dryrun だけならローカルマシンにインストールすることも可能です。

```
git clone https://github.com/ncc-ccat-gap/GCATWorkflow.git
cd GCATWorkflow
python setup.py install
```

注意：今回からパッケージ管理ライブラリを dstutils から setuptools に変更しました。前世代のgenomon_pipeline がインストールされているとうまく動きませんので、手動で削除してからインストールしてください。

インストール先の確認方法
```
$ which genomon_pipeline
$HOME/.local/bin/genomon_pipeline
```

上記よりインストール先は `$HOME/.local/` と分かりましたので、その配下の以下ファイルおよびディレクトリを削除します。  
※ lib のパスはPYTHON環境によって変わる可能性があります。
```
 - bin/genomon_pipeline
 - lib/python${PYTHON-VERSION}/site-packages/genomon_pipeline*
```

### サンプルシート (.csv) の記入方法
基本的には GenomonPipeline と同じです。  
解析ステージは各パイプラインによって多少異なります。  
サンプルは以下にありますので、参考にしてください。

```
GCATWorkflow/tests/
 - dna_sample.csv
 - rna_sample.csv
 - germ_sample.csv
```

※ rna パイプラインではシングルリードの入力を許可していますので、従来の [bam_tofastq] を分割して [bam_tofastq_pair], [bam_tofastq_single] と変更しています。

### 設定ファイル (.cfg) の記入方法
GenomonPipeline よりは GenomonPipeline_cloud に近いです。
サンプルは以下にありますので、参考にしてください。

```
GCATWorkflow/tests/
 - dna_genomon.cfg
 - rna_genomon.cfg
 - germ_genomon.cfg
```

### 実行方法

１．必要なコンテナイメージを singularity pull しておきます。
２．必要なライブラリを用意します。
３．必要なシーケンスデータを用意します。
４．サンプルシートを設定ファイルを作成します。
５．genomon_pipeline コマンドを実行します。
```
genomon_pipeline dna ./test/5929_sample.csv ${output_dir} ./test/dna_genomon.cfg
```

**※ 現在は configure の役割しか果たしません。**  
**パイプラインを実行するためには次の snakemake コマンドを実行する必要があります。**  

６．出力先ディレクトリに移動して snakemake コマンドを実行します。
```
cd ${output_dir}
# 10並列での実行例
snakemake --cores 10
```

dry-run するとき
```
snakemake -n
```

再実行するとき
```
snakemake --forceall
```

※1 より詳しいオプションは [snakemake 公式](https://snakemake.readthedocs.io/en/stable/executing/cli.html) を参照してください。  
※2 将来的には snakemake コマンドを genomon_pipeline コマンドに入れ込むことも可能です。
詳しいオプションは [snakemake 公式](https://snakemake.readthedocs.io/en/stable/api_reference/snakemake.html) を参照してください。 

Pythonソースコード例
```
import snakemake
success = snakemake.snakemake(wdir + '/snakefile', workdir = wdir, dryrun = True) 
```