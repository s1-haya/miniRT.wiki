## 基本
1. ft ファイルを一行ずつ読み取りt_hashmapに格納する（入力 ftファイル, 出力 t_minirt_list *）
2. key, valueのvalidation（入力 t_minirt_list  出力 boolean）
3. miniRT用の構造体を作成する（入力 t_minirt_list, 出力 t_scene *）

```
typedef struct s_minirt_list {
     char             *identifer;
     char             **value;
     struct s_minirt_list next;
}    t_minirt_list;
```

## 1. ftファイルを一行ずつ読み取り、t_minirt_listに格納する（入力 ftファイル, 出力 t_minirt_list *）
1. ftファイルかどうかチェックする
2. ftファイルの末尾(EOF)を読み込むまで以下をループ(失敗場合はfreeして抜ける。)
   1. ftファイルをreadして一行ずつ読み取る（char *get_next_line()）
   2. 読み取った文字列をt_hashmapに格納し、リストに追加する。

## 2. key, valueのvalidation（入力 t_minirt_list  出力 boolean）
1. key
2. value

## miniRT用の構造体を作成する（入力 t_minirt_list, 出力 t_scene *）