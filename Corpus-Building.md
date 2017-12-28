## Corpus building procedure

* Download paper(PDF) on the Internet with pyspider and save it in the `./papers/` directory
* Check if the format of paper is correct then remove and record the bad one (use `check_pdf.py`)
* Run `write.py` to generate `p2t.bat` and `parse.bat`

```shell
pdftotext.exe -enc ASCII7 -eol unix -nopgbrk ./papers/a.pdf ./extracted/a.txt
```

```shell
java -cp "stanford-corenlp-full-2016-10-31/*" -Xmx12g edu.stanford.nlp.pipeline.StanfordCoreNLP -props "esl_paper.properties" -filelist tolist.txt -outputDirectory parsed 2> result.txt
```

* Run `p2t.bat` to convert PDF format of papers to TEXT
* Run `refine.py` to refine papers and save them in `./refined/` directory(use Standford CoreNLP Tool)
* Run `parse.bat` to parse papers into sentcens with POS Tagging
* Deal with the words of all the sentcens.Run `tokens.py`, which can extract all the words and count the frequency then put the words into MongoDB(`common.tokens`)
* Deal with the sentences.Run `build.py`, which can creat collection corresponding to each venue and save every sentence into collection

## The visual interface of corpus
The dashboard url is http://host:port/monitor/venue

Or simply use [Mongo 3T (formerly Robomongo)](https://robomongo.org/download) to connect 42 database

## MongoDB database design
```javascript
// 会议、论文、领域
db.esl:
venues {unique key 'dblp'}
papers {unique key '@id'}
fields {_id: 1~9, name: full name, domain: 'computer science'}
// 语料库、上传记录、用户、词表等
db.common:
corpora {_id: $esl.venues.dblp or hash, db: $esl.venues.dblp or cid, user: 1/User.pk, status, name: short/full name, *description, field: $esl.fields._id}
uploads {_id: $esl.papers.@id or hash, file: $files._id, corpus: $corpora._id or UserCorpus.pk, title}
    files {_id: @id or hash, md5, size,  status,  nwords} == papers/ *.pdf  批量更新
users {_id: uid, field: 1~9, pub_corpora: [$corpora.db, ], pri_corpus: $corpora.db}
tokens {_id: 1~N, t: string, tf, df}
poss {_id: 1~45, dt}
deps {_id: 1~4, pt}
// 句子
db.sentences:
$common.corpora.db {p: $common.uploads._id, t: [], d: []}
    t {'i', 'w', 'l', 'pt'} // pt是词性标注
    d {'dt', 'l1', 'i1', 'l2', 'i2'}
// 内部状态定义
Valid status of common.files:
0 - pdf file
1 - extracted
2 - refined
3 - parsed
Valid status of common.corpora:
0 - created
1 - building
2 - ready
-2 - error when building
```