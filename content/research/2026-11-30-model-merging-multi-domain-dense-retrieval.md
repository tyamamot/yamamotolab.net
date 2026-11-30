---
title: "モデルマージによるドメイン特化密検索モデルの統合と分析"
image: "/images/2026-11-sasaki-thumbnail.png"
---

#### 概要

本研究では，モデルマージを用いて，複数のドメインに対して高い検索性能を発揮する単一の密検索モデルを構築する手法を検証する．医療・科学・金融など複数のドメインにまたがる文書を検索対象とする状況では，各ドメインの適合性判定データを混合してファインチューニングする方法が考えられるが，データ数の多いドメインに過学習しやすく，全ドメインにバランスよく高性能なモデルを構築することは難しい．そこで本研究では，既存の密検索モデルをドメインごとにファインチューニングしてドメイン特化モデルを個別に構築し，それらをモデルマージによって統合する．BEIRから選んだ医療（NFCorpus），科学（SciFact），金融（FiQA），事実検証（FEVER），多段階推論（HotpotQA）の5つのテストコレクションを用い，e5-base-v2とe5-mistral-7b-instructの2種類の密検索モデルで実験した．nDCG@10による評価の結果，混合データでファインチューニングしたモデルはデータ数の多いFEVERに過学習する傾向が見られた一方，重み平均によるマージモデルはe5-base-v2においてすべてのテストコレクションで既存密検索モデルの性能を有意に上回り，e5-mistral-7b-instructでもファインチューニングしたモデルより全ドメインに対して安定して良い性能を示した．さらに，より高度なマージ手法であるDAREやTIESとも比較したが，単純な重み平均に対する明確な優位性は見られなかった．また，タスクベクトルの符号一致率とマージモデルの検索性能の関係も分析したが，両者の間に相関は見られなかった．

#### 書誌情報

佐々木泰河, 山本岳洋, 大島裕明, 藤田澄男: モデルマージによるドメイン特化密検索モデルの統合と分析, 第18回データ工学と情報マネジメントに関するフォーラム（DEIM 2026）, 1F-03, 2026年3月.

#### スライド

<iframe class="speakerdeck-iframe" src="https://speakerdeck.com/player/4b5a785ae80349af8026ad46e63d0ee3" title="モデルマージによるドメイン特化密検索モデルの統合と分析" allowfullscreen="allowfullscreen" allow="web-share" frameborder="0" style="border:0;width:100%;height:auto;aspect-ratio:560/420" data-ratio="1.3333333333333333"></iframe>

[Speaker Deck で見る](https://speakerdeck.com/yamamotolab/2026-deim-sasaki-moderu-maji-niyoru-domein-tokuka-mitsu-kensaku-moderu-no-tougou-to-bunseki-v4)
