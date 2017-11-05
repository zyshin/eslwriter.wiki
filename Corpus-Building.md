## Corpus building procedure

* Download papers(PDF) on the Internet
* Convert PDF format to TEXT(use [pdftotext](http://www.foolabs.com/xpdf/download.html))
* Refine papers and Parse them(use Standford CoreNLP)
* Write into the MongoDB

## The visual interface of corpus

Use [Mongo 3T (formerly Robomongo)](https://robomongo.org/download) to connect 42 database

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
// 句字
db.sentences:
$common.corpora.db {p: $common.uploads._id, t: [], d: []}
    t {'i', 'w', 'l', 'pt'}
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