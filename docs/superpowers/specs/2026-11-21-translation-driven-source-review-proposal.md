# 翻訳を通じた原文改善ワークフロー 改善案

日付: 2026-11-21
ステータス: 提案(未承認、ブレインストーミング前)
出典: App-Greple-tee 2.00_00 のリリース作業(2026-11-20〜21 のセッション)
関連: docs/superpowers/specs/2026-07-06-context-aware-diff-translation-design.md

この文書は、別セッションで改修を設計・実装するための資料である。
経緯、観察された事実、再現手順、改善案と実装箇所をまとめる。
改善案は優先度順に並べてあり、それぞれ独立に着手できる。

## 1. 背景: 行った作業

App-Greple-tee の説明書(POD)を xlate の gpt5 エンジンで日本語・韓国語・
中国語に訳し、その訳を読んで「訳すと誤解される・不自然になる原文」を
探し、原文(英語)を書き直して訳し直す、という作業を 2 周行った。

1. 原文 `lib/App/Greple/tee.pm` の POD を更新してリリース
   (tee リポジトリ a245c07, 2.00_00)。リリースのフック `make -C docs` で
   三言語の訳が作られる
2. 三言語の訳を読み比べ、誤訳・不自然な訳の原因になっている原文を特定
3. 原文を書き直す(e839f55, 4aa1749)
4. 訳し直す(f589c71, 33c0cc2。ユーザーが `make -C docs` を実行)
5. 訳し直した結果を再び読み比べる

tee の `docs/Makefile` が実行する翻訳コマンド(`make -n -C docs` の出力):

```
PERL5LIB=../lib greple -Mperl --nocolor --le :pod ../lib/App/Greple/tee.pm > src/tee.pod
PERL5LIB=../lib${PERL5LIB:+:$PERL5LIB} greple -Mxlate --xlate --xlate-cache=yes \
    --match-podtext --xlate-format=none --all --need=0 \
    --exclude '^=head\d[ ]+(?i:VERSION)\b(?s:.*?)(?=^=|\z)' \
    --exclude '^=head\d[ ]+(?i:AUTHOR)\b(?s:.*?)(?=^=|\z)' \
    --exclude '^=head\d[ ]+(?i:LICENSE)\b(?s:.*?)(?=^=|\z)' \
    --xlate-engine=gpt5 --xlate-to JA src/tee.pod > src/tee.gpt5-JA.pod
pod2markdown src/tee.gpt5-JA.pod > tee.gpt5-JA.md
cp tee.gpt5-JA.md ../README.gpt5-JA.md
```

(KO, ZH も同じ。xlate 自身の `i18n/Makefile` も同じ構成)

## 2. 観察された事実

### 2.1 翻訳で見つかった原文の問題

訳を読み比べることで、書き手には見えない原文の曖昧さが見つかった。
特に「複数の言語で同じように誤解される」箇所は原文の問題である。

| 原文(修正前) | 訳の問題 | 原因 |
|---|---|---|
| `Option -ML 2: retrieves the second to last lines` | JA「後ろから2行目以降」、KO「끝에서 두 번째 줄부터」。意味が逆 | "second to last" が「最後から 2 番目」とも読める |
| `Repeating -Mtee with patterns inside it applies a different filter to each set of patterns.` | ZH「在 -Mtee 中重复指定模式」(-Mtee の中でパターンを繰り返す) | 修飾関係が二通りに読める |
| `With the <--discrete> option, ...` | JA, ZH に `<--discrete>` がそのまま出る | `B<>` の書き忘れ |
| `They can be combined through an alias option.` | 三言語とも何を組み合わせるか不明 | 主語 They が曖昧 |
| `It is like bypassing partial data to the external filter command.` | JA「バイパスするようなイメージ」、ZH「旁路」 | 比喩が直訳される |

修正後の原文と訳は tee リポジトリの e839f55, f589c71 で確認できる。
この種の誤りは翻訳エンジンの品質の問題ではなく、原文の問題である。
英語を母語としない読者も同じように誤読するので、原文を直す価値がある。

一方、翻訳では見つからないものもあった。

- 内容の誤り(FUNCTION CALL の「フォークした子プロセスで実行される」は
  1.05 以降は誤り)。翻訳は誤りを忠実に写す
- 英語の文法の誤り(`convined`, `replace them by`)。翻訳は誤りを黙って補う

### 2.2 原文を書き直しても前の訳の言い回しが残る(最重要)

原文を訳のために書き直したのに、訳がまったく同じ文で返ってきた段落がある。

- ZH: DESCRIPTION の第 1 段落。原文の 2 文を書き直したが、訳は
  「它就像把部分数据旁路到外部过滤命令。」を含めて一字一句同じ
- JA: teip の例の最後の段落。`However, there is no problem with the result
  obtained.` を `..., although the output itself is correct.` に変えたが、
  訳は「ただし、得られる結果自体に問題はありません。」のまま

原文が変わった 41 段落のうち、訳が以前のいずれかの訳と完全に同じだった
段落の数(再現手順は 2.6):

| 言語 | 変わった段落 | 訳が以前と同じ |
|---|---|---|
| JA | 41 | 17 |
| KO | 41 | 13 |
| ZH | 41 | 18 |

**注意**: 同じだった段落の大半は正当である。冠詞の補い(`Read matched
text` → `Read the matched text`)のように、英語だけの修正で訳が変わらない
ものが多い。問題は、訳を良くするための書き直しまで同じ扱いになることで
ある。したがって、前の訳を保つ今の動作はデフォルトとして正しく、
書き直しのときだけ切り替えられればよい。

原因(コードからの判断): 変わった段落を訳し直すとき、
`region_context()`(lib/App/Greple/xlate.pm)がキャッシュから前の版の
原文と訳を `old_pairs` として集め、llm バックエンドがそれを
`previous_versions` と `revision` として渡す。プロンプト
(lib/App/Greple/xlate/llm.pm の `translation_prompt()`)には次の指示がある。

```
For a one-to-one "revision", identify what the source change actually requires.
Where the current source is unchanged from a previous version, keep the previous translation's wording exactly.
Change only what the source changes require.
```

モデルは「意味は変わっていない」と判断し、前の訳を保った。指示どおりの
動作である。実際に送られたデータは記録していないので、この段落で
`revision` が渡ったことは確認していない(未確認)。

### 2.3 最初の翻訳には文書の文脈が渡らない

`cache_update` に文脈を付けるかどうかは次の条件で決まる
(lib/App/Greple/xlate.pm、`with_context` の判定):

```perl
my $with_context = $engine_supports_context
    && $context_window > 0
    && grep { $_->{hit} } @blocks;
```

キャッシュに一つも当たりがない(最初の翻訳)ときは文脈なしの一括バッチに
なる(既存設計書の「全段落ミス時は従来の一括バッチへ自動フォールバック」)。
また `--match-podtext` は散文の段落しか対象にしないので、字下げされた
コマンド例はモデルに見えない。2.1 の誤訳はどちらもコマンドの書き方に
関わるもの(`-ML 2:` の範囲、`-Mtee` を繰り返す書き方)で、SYNOPSIS や例が
見えていれば避けられた可能性がある。これは推測で、確かめていない。

### 2.4 ドキュメント用 Makefile の問題

各プロジェクトの `docs/Makefile`(xlate では `i18n/Makefile`)は
プロジェクトごとの複製で、修正が行き渡らない。

- **PERL5LIB が落ちる不具合**: `$(eval ...)` の中で `$(PODIFY)` を展開
  すると、`${PERL5LIB:+:$PERL5LIB}` が make の変数として空に展開される。
  POD を取り出す greple が利用者のライブラリを見つけられず失敗する。
  xlate の `i18n/Makefile` は `$$(PODIFY)` で修正済み、tee も修正済み
  (tee の 2.00_00 リリースコミットに含まれる)。
  **stripe の `docs/Makefile` はまだ不具合がある**
  (Greple/public/stripe/docs/Makefile)。subst、App-cat-v、optex は
  make の `$(if $(PERL5LIB),...)` を使う別の書き方で、問題ない
- **管理対象のファイルが消える**: `.DELETE_ON_ERROR` のため、POD を
  取り出すコマンドが失敗すると、git で管理している `src/tee.pod` が消える。
  その後の `minil release` は「Can't open 'docs/src/tee.pod'」という
  分かりにくいエラーで止まった
- **`--xlate-review` を使えない**: `share/XLATE.mk` には `XLATE_REVIEW` が
  あるが、POD 用の Makefile にはない。今回の訳の確認は git diff で行った

### 2.5 その他

- `=item B<Legacy form>` のような項目見出しは `--match-podtext` の対象外で
  英語のまま残り、本文の「旧形式」と言語が混ざる。見出しは `L</...>` の
  リンク先なので、すべて訳すのは危険
- xlate の `i18n/CONTEXT.md` はエンジンを「GPT-3.5, GPT-4, GPT-4o」と
  書いていて古い。tee には CONTEXT.md がない

### 2.6 再現手順

tee リポジトリ(Greple/public/tee)で、キャッシュの変化を比べる。

```sh
cd Greple/public/tee
cat > /tmp/same.pl <<'EOF'
use v5.24; use JSON; use utf8; binmode STDOUT, ':utf8';
my($old, $new) = map { my %h = map { $_->[0] => $_->[1] } @{ decode_json($_) }; \%h }
                 map { scalar `git show $_` } @ARGV;
my %oldval = map { $_ => 1 } values %$old;
my($changed, $same) = (0, 0);
for my $k (sort keys %$new) {
    next if exists $old->{$k};
    $changed++;
    if ($oldval{$new->{$k}}) { $same++; say "  SAME: ", substr($k, 0, 70) }
}
say "changed: $changed, identical translation: $same";
EOF
for L in JA KO ZH; do
    perl /tmp/same.pl a245c07:docs/src/tee.pod.xlate-gpt5-$L.json \
                      f589c71:docs/src/tee.pod.xlate-gpt5-$L.json
done
git show f589c71 -- docs/src/tee.gpt5-ZH.pod     # 旁路 が残った差分
```

## 3. 改善案

### 案 1: 前の訳を見せずに訳し直す(優先度: 高)

**目的**: 訳を良くするために原文を書き直したとき、前の訳の言い回しに
引きずられずに訳し直す。

**対象の作業(コマンド)**:

```sh
# 原文を書き直した後、変わった段落だけを前の訳を見せずに訳し直す
make -C docs XLATE_FRESH=1                 # POD 用 Makefile(案 2 で追加)
xlate -M ... XLATE_FRESH=1                 # share/XLATE.mk
greple -Mxlate --xlate --xlate-fresh ...   # 直接
```

オプション名 `--xlate-fresh` は仮。

**仕様案**:

- 変わった段落の訳し直しで、前の版の原文と訳(`previous_versions`)と
  `revision` をエンジンに渡さない
- 周りの段落の訳(`reference_translations`)と前後の原文
  (`surrounding_source`)は今までどおり渡す。訳語と文体の一貫性のため
- 変わっていない段落はキャッシュから使う(訳し直さない)
- `--xlate-review` は今までどおり働く。`old_pairs` は計算し、エンジンに
  渡す文脈からだけ外す
- デフォルトは今の動作のまま(2.2 の注意を参照)
- プロンプトは変えない。前の版に関する指示は「データがあれば」という
  条件付きなので、データを外せば効かなくなる

**実装箇所**:

- `lib/App/Greple/xlate.pm`: `%opt` に項目を追加し、`builtin` 行を追加
  (`builtin xlate-context-window=i` の並び)
- `cache_update()`: エンジンに渡す `$masked_context`(`local $call_context`
  の値)から `old_pairs` を外す。`$context` 自体は `--xlate-review` のために
  残す。匿名化のために `clone_context` している箇所と整合させる
- `lib/App/Greple/xlate/llm.pm` の `context_payload()` は `@old` が空なら
  `previous_versions` を出さず、`revision` も `@old == 1` のときしか
  出さないので、変更は不要(`$show_change = @old == 1 && @new == 1`)
- `share/XLATE.mk`: `XLATE_FRESH` 変数を追加し、ヘッダーの説明に足す
- POD: `--xlate-fresh` の項目、`--xlate-context-window` の項目から参照

**テスト**: `t/11_llm_context.t` に、オプションを付けたとき
`previous_versions` と `revision` が要求に含まれず、
`reference_translations` は含まれることを確かめるケースを足す。
`--xlate-review` が引き続き出力されることも確かめる。

**未決事項**:

- 一回の実行の中で、変わった段落のすべてに効く。文法だけの修正と
  訳のための書き直しが混ざると、文法だけの段落も訳し直される。
  段落ごとの指定が必要か(多くの場合は不要と考える)
- 名前(`--xlate-fresh`, `--xlate-no-previous` など)

### 案 2: ドキュメント用 Makefile の共通化と修正(優先度: 高)

**目的**: 2.4 の不具合を直し、修正が全プロジェクトに行き渡るようにする。

**対象の作業(コマンド)**:

```sh
make -C docs                               # 通常(minil release のフック)
make -C docs XLATE_REVIEW=1                # 変わった部分を確認しながら
make -C docs XLATE_FRESH=1 XLATE_REVIEW=1  # 原文を書き直した後
```

**仕様案**:

- POD 用 Makefile を xlate の `share/` に共通ファイルとして置き、
  各プロジェクトは言語・エンジンの設定だけを書いて `include` する
  (`share/XLATE.mk` と同じ配り方。パスの解決方法は要検討)
- POD の取り出しは一時ファイルに書いて `mv` する。失敗しても管理対象の
  `src/*.pod` が消えない
- `PERL5LIB` は make の `$(if $(PERL5LIB),:$(PERL5LIB))` に統一する
- `XLATE_REVIEW`、`XLATE_FRESH` を受け付ける

**当面の作業**: stripe の `docs/Makefile` を tee と同じく `$$(PODIFY)` に直す
(共通化とは独立に、すぐできる)。

### 案 3: 最初の翻訳に文書の要約を渡す(優先度: 中)

**目的**: 2.3 の問題。最初の翻訳でもモデルが文書の主題とコマンドの書き方を
知っているようにする。

**仕様案(候補)**:

- a. 文書の要約(POD なら NAME の一文と SYNOPSIS)を、文脈として
  すべての呼び出しに付ける。費用は小さい
- b. 最初の翻訳でも、バッチごとに前後の原文(コード例を含む)を渡す。
  費用が増えるので選んで使う形にする
- c. CONTEXT.md がないとき、NAME の行から最低限の文脈を自動で作る

**検証方法**: tee の a245c07 の原文(修正前)を、キャッシュなしで a と
なしの両方で訳し、2.1 の誤訳(`-ML 2:`、`-Mtee` の繰り返し)が減るかを
比べる。

```sh
cd Greple/public/tee
git show a245c07:docs/src/tee.pod > /tmp/tee-old.pod
greple -Mxlate --xlate --xlate-cache=never --match-podtext \
    --xlate-format=none --all --need=0 --xlate-engine=gpt5 \
    --xlate-to JA /tmp/tee-old.pod > /tmp/tee-old.JA.pod
```

(`--xlate-cache=never` はキャッシュを読みも書きもしないので、
既存の訳の影響を受けない)

### 案 4: 文書全体のレビュー(優先度: 中、設計が必要)

**目的**: 今回手作業で行った「訳を読み比べて原文の問題を探す」作業を
機械的に行う。

翻訳とは目的も出力も違うので、翻訳の実行とは別の作業として扱う。

**仕様案(大枠)**:

- 入力: 原文とキャッシュにある訳の組(複数言語あれば複数)
- 出力: 訳文ではなく問題点の報告。段落、種類(誤訳 / 不自然 /
  原文が二通りに読める / 原文の誤り)、説明、原文の書き直し案
- キャッシュは書き換えない
- 複数言語で同じように誤解されている箇所を「原文の問題」として優先する
- 別の方法として、訳を英語に訳し戻して原文と比べる方法もある

**対象の作業(コマンド、案)**:

```sh
make -C docs review          # 全言語の訳をレビューして報告を出す
```

案 1 を使ってみてから設計するのがよい。

### 案 5: 細かい改善(優先度: 低)

- `=item` のうち、オプション名でない見出し(`=item B<Legacy form>` など)
  を訳す設定を、選んで使える形で用意する。`L</...>` のリンク先になって
  いないことを確かめる必要がある
- `i18n/CONTEXT.md` のエンジンの記述を今のもの(gpt5)に直す
- `reasoning_effort` を `low` から `medium` にすると 2.1 のような読み違いが
  減るか、案 3 と同じ方法で試す(効果は未確認)

### 案 6: 翻訳と原文の修正を繰り返すサイクル(優先度: 中、案 1 と案 4 の後)

**目的**: 今回行った「訳す → 訳を読んで原文を直す → 訳し直す」を、
問題がなくなるまで繰り返せる手順にする。xlate には変わった段落だけを
訳し直し、差分を示す機能がすでにあるので、それを軸にする。

**今回の実績**:

| 周回 | 原文の修正 | 内容 |
|------|-----------|------|
| 1 | 22 か所(ほかに英文の手直し 23 か所) | e839f55 |
| 2 | 2 か所 | 4aa1749 |
| 3 | なし | 直すべき問題が残らなかった |

2〜3 周で収束するのが普通と考えてよい。

**一周の流れ**:

1. 翻訳: 全言語に訳す。二周目からは変わった段落だけを訳し直す
2. レビュー: 原文と各言語の訳を読み比べて問題を挙げる(案 4)。
   二周目からは変わった段落とその前後だけを見る
3. 選別: 挙がった問題のうち、原文を直すものを決める
4. 原文の修正: 原文を直し、英文として自然かを確かめる
5. 評価: 訳し直した結果、問題が解消したか、新しい問題が出ていないかを
   見る。止める条件を満たしていなければ 2 に戻る

**レビューでの問題の重み付け**:

- 複数の言語で同じように誤解される箇所: 原文の問題なので必ず直す
- 一つの言語だけで誤訳される箇所: 原文が二通りに読めるなら直す
- 一つの言語だけで不自然な箇所: その言語の訳語の問題であることが多い
  ので、原則として直さない

翻訳とレビューは別のモデルで行う(今回は gpt5 が訳し、Claude が
レビューした)。同じモデルだと、自分の訳しかたの癖を問題と見なさない
おそれがある。

**選別と原文の修正の決まり**(作者の基準をそのまま使う):

- 意味が誤解なく伝わるなら、多少の違和感は許す
- 原文がおかしな英語になるなら直さない

そのため、原文を直すたびに英文としての自然さを確かめる。今回、
最後に原文を読み直して 23 か所を直したのがこの作業にあたる。

**訳し直しの方法**:

- 訳を良くするために書き直した段落は、前の訳を見せずに訳し直す
  (案 1)。そうしないと 2.2 のように前の言い回しが残り、サイクルが
  進まない
- 文法だけ直した段落は、前の訳を保つほうがよい(通常の訳し直し)
- どちらで訳すかは段落ごとに決まるので、修正の記録に理由を残しておく

**評価のしかた**:

訳し直すたびに言い回しは多少揺れる。そのため「訳が変わったか」では
なく、「挙げた問題が解消したか」で評価する。`--xlate-review` で
変わった部分を示せば、評価する量は少なくなる。

**止める条件**:

- 直すべき問題(複数の言語で起きる誤解、または一つの言語の誤訳)が
  残っていない
- 同じ段落を二度直しても解消しない場合は、そこで止めて人が判断する
  (行ったり来たりを防ぐため)
- 周回の上限を 3 回程度に決めておく

**サイクルを壊すもの**:

- 同じ指摘の繰り返し: 許すと決めた不自然さを、毎回レビューが挙げ直す。
  段落ごとに「確認済み、許容」を記録し、次の周回では挙げないように
  する。キャッシュが段落単位なので、同じ単位で記録するのが自然
- 一つのモデルへの合わせ込み: gpt5 の癖に合わせた原文は、モデルが
  変わると意味を失う。複数の言語で起きる問題を優先すること自体が
  これを防ぐ。必要なら DeepL など別のエンジンで確かめる
- 翻訳では見つからない問題: 内容の誤り(今回の nofork の記述)と
  英文の文法の誤りは、このサイクルでは見つからない。サイクルとは別に、
  内容と英文の点検が一度は必要

**xlate に必要なもの**:

- 前の訳を見せずに訳し直す機能(案 1)
- 原文と訳の組を読んで問題を報告するレビュー機能(案 4)
- 許容した指摘の記録と、二周目からは変わった段落だけをレビューする仕組み
- 一周を一つのコマンドで回せる Makefile の目標

**対象の作業(コマンド、案)**:

```sh
make -C docs cycle           # 訳し直し → レビュー → 報告
# 報告を見て原文を直す(人が承認する)
make -C docs cycle           # 変わった段落だけを訳し直してレビュー
```

**人の役割**: 原文の書き直しを承認することと、止めるかどうかを
判断することに限る。原文は作者の文章なので、ここは自動にしない。

## 4. 作業順序の提案

1. 案 2 の当面の作業(stripe の修正)。すぐできる
2. 案 1。データを一つ外す変更で、2.2 の問題を直接解決する
3. 案 2 の共通化(`XLATE_FRESH`、`XLATE_REVIEW` を含む)
4. 案 3 の検証と実装
5. 案 4 の設計
6. 案 6(案 1 と案 4 ができてから)

## 5. 参照

- xlate
  - lib/App/Greple/xlate.pm: `%opt`、`builtin` 行、`with_context` の判定、
    `region_context()`、`cache_update()`、`review_change()`、
    `option --match-podtext`
  - lib/App/Greple/xlate/llm.pm: `translation_prompt()`、`build_system()`、
    `context_payload()`、`xlate_each()`
  - lib/App/Greple/xlate/llm/gpt5.pm: モデルと `reasoning_effort`
  - share/XLATE.mk、i18n/Makefile、i18n/CONTEXT.md
  - t/11_llm_context.t
  - docs/superpowers/specs/2026-07-06-context-aware-diff-translation-design.md
- tee(Greple/public/tee)
  - a245c07: 2.00_00 リリース(修正前の原文の訳)
  - e839f55: 原文の書き直し(翻訳のための修正、--nofork の説明)
  - f589c71: 訳し直し
  - 4aa1749, 33c0cc2: 二回目の修正と訳し直し
  - docs/Makefile、docs/src/tee.pod.xlate-gpt5-{JA,KO,ZH}.json
