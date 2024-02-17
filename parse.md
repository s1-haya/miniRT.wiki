## 基本

1. ft ファイルを一行ずつ読み取りt_hashmapに格納する（入力 ftファイル, 出力 t_hashmap *）
2. key, valueのvalidation（入力 t_hashmap *, 出力 boolean）
3. miniRT用の構造体を作成する（入力 t_hashmap *, 出力 t_scene *）

```
typedef struct s_hashmap {
     char             *key;
     char             **value;
     struct s_hashmap next;
}    t_hashmap;
```