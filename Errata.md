# 『入門Kubernetes』正誤表および補足

出版後に発見・報告を受けた間違いをまとめています。新しく間違いを見つけた場合、書籍名を添えて japan@oreilly.co.jp にメールするか、[@dblmkt](https://twitter.com/dblmkt)(翻訳者)にお知らせください。

ページ番号は、印刷版あるいはPDF版のページに対応しています。

## 1章

| ページ | 項番 | 誤 | 正 |
--------|------|----|-----
| 12 | 1.4 4段落目 | Namespaceリビューとする<br>コミットという機能を使用します | Namespaceという機能を使用します |

## 5章

| ページ | 項番 | 誤 | 正 |
--------|------|----|-----
| 62 | 5.7.2 | メモリ使用量が256MBを超えると、それ以上のメモリを使用できなくなります（例えば、mallocが失敗します）。 | メモリ使用量が256MBを超えると、それ以上のメモリを使用できなくなります（具体的にはコンテナが終了されます)<br>[動作を検証した記事](https://qiita.com/MahoTakara/items/ef8ce41dfb5bc9308185)<br>[公式ドキュメントの該当箇所](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/#exceed-a-containers-memory-limit) |

## 13章

| ページ | 項番 | 誤 | 正 |
--------|------|----|-----
| 192 | 13.3.5 タイトル | 最後のポイント : Readiness probe | 最後のポイント : Liveness probe |