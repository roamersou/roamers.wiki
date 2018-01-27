# sprocketsを消したかったので
sprocketsを消したかったので`ApplicationHelper`で`image_tag`をモンキーパッチしている

# sprocketsで配信に戻したい場合
1. `ApplicationHelper`の`image_tag`を削除  
https://github.com/roamersou/roamers/commit/ea84c26e7123656eeaf7cbf03fb1e28d221985bd

2. `sprockets`のコメントアウトを外す  
https://github.com/roamersou/roamers/commit/3d1ed449ff1cea1cfb495a6835146c0c9144910c
