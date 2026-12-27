[C#言語2026 第20回]

# NPCと会話する

## キーポイント

* マップファイルには、タイルデータ以外のデータを入れられる
* ウィンドウを描くには、背景を`FillRectangle`で塗りつぶし、枠を`DrawRectangle`で描く
* 文章を1文字ずつ表示するには、文章データと、文章表示データを分ける

&emsp;1回目: シーン管理システム、タイトル表示、マップ表示、マップ読み込み<br>
&emsp;**今回: 進入禁止タイル、NPC表示、テキストウィンドウ、会話スクリプト、マップ遷移命令**<br>
&emsp;3回目: 戦闘、コマンドウィンドウ、ステータス表示、レベルアップ、フラグ管理、フラグ分岐命令<br>
&emsp;4回目: 所持金判定命令、所持金増減命令、回復命令、ショップ命令、武器と防具、メニューウィンドウ<br>
&emsp;5回目: セーブとロード、アイテム命令、宝箱、NPC移動命令、タイル命令、敵遭遇命令

## 1 NPC(ノン・プレイヤー・キャラクター)

### 1.1 キャラに移動方向を向かせる

今の勇者は下ばかり向いています。そろそろ、左右や上を向けるようにしてあげましょう。<br>
まず、アニメーション範囲を二次元配列にして、方向ごとに異なるアニメーションを再生させます。<br>
`AnimeRect`配列の型を、一次元配列から二次元配列に変更してください。

```diff
     public float X; // X座標
     public float Y; // Y座標
-    public Rectangle[]? AnimeRect; // アニメーション範囲の配列
+    public Rectangle[,]? AnimeRect;// アニメーション範囲の配列
     public float AnimeTimestep;   // アニメーション間隔(秒)
     public float AnimeTimer;      // アニメーション制御タイマー(秒)

     // コンストラクタ
-    public Character(float x, float y, Rectangle[]? animeRect, float timestep)
+    public Character(float x, float y, Rectangle[,]? animeRect, float timestep)
     {
```

次に「向き」をあらわす列挙型を追加します。名前は`Direction`(ディレクション、「方向」という意味)とします。`Character.cs`を開き、次のプログラムを追加してください。

```diff
     public Rectangle[]? AnimeRect; // アニメーション範囲の配列
     public float AnimeTimestep;   // アニメーション間隔(秒)
     public float AnimeTimer;      // アニメーション制御タイマー(秒)
+
+    // 向き
+    public enum Direction
+    {
+      Down,  // 下
+      Left,  // 左
+      Right, // 右
+      Up,    // 上
+    }
+    public Direction Dir = Direction.Down; // 現在の向き

     // コンストラクタ
     public Character(float x, float y, Rectangle[,]? animeRect, float timestep)
```

続いて、`Update`メソッドにある、アニメーション範囲の最大値の取得を`GetLength(1)`に変えます。<br>
`Update`メソッドを次のように変更してください。

```diff
     if (AnimeRect != null)
     {
       AnimeTimer += AnimeTimestep * deltaTime;
-      if (AnimeTimer >= AnimeRect.Length)
+      if (AnimeTimer >= AnimeRect.GetLength(1))
       {
-        AnimeTimer -= AnimeRect.Length;
+        AnimeTimer -= AnimeRect.GetLength(1);
       }
     }
```

それから、`GetAnimeRect`メソッドは、`Dir`と`AnimeTimer`の両方から範囲を選ぶようにします。<br>
`GetAnimeRect`メソッドを次のように変更してください。

```diff
     public Rectangle GetAnimeRect()
     {
       if (AnimeRect != null)
       {
-        return AnimeRect[(int)AnimeTimer];
+        return AnimeRect[(int)Dir, (int)AnimeTimer];
       }
       return new();
     } // GetAnimeRect メソッドブロックの終わり
```

これで、`Character`クラスが方向を持ち、対応するアニメーションを再生するようになりました。

続いて、キャラに設定するアニメーション範囲のデータを、４方向分に増やします。<br>
`Form1`を開き、`Init`メソッドにある勇者のアニメーション範囲を、次のように変更してください。

```diff
   // ゲーム状態を初期化する
   public void Init()
   {
-    Rectangle[] animeRect = {
-      new(0, 0, 16, 16), new(16, 0, 16, 16), new(32, 0, 16, 16), new(16, 0, 16, 16) };
+    Rectangle[,] animeRect = {
+      { new(0, 0,16,16), new(16, 0,16,16), new(32, 0,16,16), new(16, 0,16,16) }, // 下
+      { new(0,16,16,16), new(16,16,16,16), new(32,16,16,16), new(16,16,16,16) }, // 左
+      { new(0,32,16,16), new(16,32,16,16), new(32,32,16,16), new(16,32,16,16) }, // 右
+      { new(0,48,16,16), new(16,48,16,16), new(32,48,16,16), new(16,48,16,16) }, // 上
+    };
     HeroChara = new(0, 0, animeRect, 6);
```

最後に、入力に対応する方向を設定します。`MapScene.cs`を開き、`Update`メソッドにあるキャラクターを動かす部分に、次のプログラムを追加してください。

```diff
     if (form.GetKey('W'))
     {
       moveY = -1.0f;
+      form.HeroChara.Dir = Character.Direction.Up;
     }
     else if (form.GetKey('S'))
     {
       moveY = 1.0f;
+      form.HeroChara.Dir = Character.Direction.Down;
     }
     if (form.GetKey('A'))
     {
       moveX = -1.0f;
+      form.HeroChara.Dir = Character.Direction.Left;
     }
     else if (form.GetKey('D'))
     {
       moveX = 1.0f;
+      form.HeroChara.Dir = Character.Direction.Right;
     }
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
`WASD`キーで勇者を移動させたとき、移動方向を向いてアニメーションが再生されたら成功です。

<div align="center"><img alt="" width="40%" src="images/19_chara_direction.png" /></div>

### 1.2 通行できないタイルを調べるメソッドを作る

水の上でも山の中でも自由に移動できてしまうと、地形を作る意味が弱くなってしまいます。<br>
そこで、通行できないタイルを作り、地形を考えてルートを決められるようにましょう。

まず、「通行できないタイル番号の配列」を作ります。<br>
名前は`blockingTileList`(ブロッキング・タイル・リスト、「阻止するタイルの一覧」という意味)とします。<br>
`MapScene.cs`を開き、`blockingTileList`変数を追加してください。

```diff
     // 画像用変数
     private Bitmap bmpTileBg = null !;   // 背景
     private Bitmap bmpTileChr  = null !; // キャラクター
+
+    // 通行できないタイル番号
+    private static readonly int[] blockingTileList = {
+      4, 5, 6, 7, 32, 33, 35, 36, 38, 39 };

     // マップシーンを初期化する
     public override void Init(Form1 form)
```

次に、「指定位置が通行できないタイルか調べるメソッド」を作ります。<br>
キャラクターの画像は64x64ドットですが、立体的に考えるとブロックと衝突するのは下半身だけです。<br>
そこで、キャラの衝突範囲は画像中心から(-28, 0)～(27, 31)とします。

> プラス側とマイナス側で数値が違うのは、プラス側の始点が`0`、マイナス側の始点が`-1`だからです。

<div align="center"><img alt="" width="20%" src="images/19_chara_hitbox.png" /></div>

調べる位置は、「調べたい方向の右手側の角、正面、左手側の角」の３点です。<br>
角の丸みを感じさせるため、右手側と左手側の座標は、8ドット内側に縮めます。<br>
例えば、下向きの場合、右手側(-28+8, 31)、正面(0, 31)、左手側(27-8, 31)の座標を調べます。

<div align="center"><img alt="" width="20%" src="images/19_chara_collider.png" /></div>

調べる位置は、向きごとに作る必要があります。<br>
`blockingTileList`配列の下に、次のプログラムを追加してください。

```diff
     // 通行できないタイル番号
     private static readonly int[] blockingTileList = {
       4, 5, 6, 7, 32, 33, 35, 36, 38, 39 };
+
+    // タイルを調べる位置のリスト(キャラの中心からの相対座標、右手側、正面、左手側の順)
+    private static readonly int[,] offsetDown  = {{-28+8, 31}, {  0, 31}, { 27-8, 31}};
+    private static readonly int[,] offsetLeft  = {{-28,  0+8}, {-28, 15}, {-28, 31-8}};
+    private static readonly int[,] offsetRight = {{ 27, 31-8}, { 27, 15}, { 27,  0+8}};
+    private static readonly int[,] offsetUp    = {{ 27-8,  0}, {  0,  0}, {-28+8,  0}};

     // マップシーンを初期化する
     public override void Init(Form1 form)
```

次に、「ある方向に通行できないタイルがあるか調べるメソッド」を作ります。<br>
メソッド名は`CheckBlockingTile`(チェック・ブロッキング・タイル、「通行不可タイルを調べる」という意味)とします。`Draw`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       g.DrawImage(bmpTileChr,
         new RectangleF(Form1.RenderWidth / 2 - 32, Form1.RenderHeight / 2 - 32, 64, 64),
         form.HeroChara.GetAnimeRect(), GraphicsUnit.Pixel);
     } // Draw メソッドブロックの終わり
+
+    // キャラクターが向いている方向にある、通行不可タイルを調べる
+    bool CheckBlockingTile(Map map, Character chara, int[,] offsetList)
+    {
+      return false; // 通行できないタイルはなかった
+    } // CheckBlokingTile メソッドブロックの終わり
   } // MapScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

右手側、正面、左手側の３箇所を調べるので、for文を使います。<br>
`CheckBlockingTile`メソッドに、次のプログラムを追加してください。

```diff
     // キャラクターが向いている方向にある、通行不可タイルを調べる
     bool CheckBlockingTile(Map map, Character chara, int[,] offsetList)
     {
+      for (int a = 0; a < 3; a++)
+      {
+        // 調べるタイル座標を計算
+        int x = (int)MathF.Floor((chara.X + offsetList[a, 0]) / 64);
+        int y = (int)MathF.Floor((chara.Y + offsetList[a, 1]) / 64);
+
+        // マップの範囲外は通行可能
+        if (x < 0 || x >= map.TileMap.GetLength(1) ||
+          y < 0 || y >= map.TileMap.GetLength(0))
+        {
+          continue;
+        }
+
+        // タイル番号が「通行できないタイル番号のリスト」に含まれるか調べる
+        int tile = map.TileMap[y, x];
+        if (Array.IndexOf(blockingTileList, tile) >= 0)
+        {
+          return true; // 通行できないタイルがある
+        }
+      }
       return false; // 通行できないタイルはなかった
     } // CheckBlokingTile メソッドブロックの終わり
```

調べる座標は「ドット単位」ですが、実際に調べたいタイルマップの座標は「タイル単位」です。<br>
そこで、調べる座標をタイルサイズの`64`で割ることで、ドット座標からタイル座標に変換します。

変換の結果「あまり」が出る場合、あまりを捨てて、数値を小さい方に切り下げる必要があります。<br>
数値を切り下げるには`MathF.Floor`(マスエフ・フロア)メソッドを使います。

また，配列の添字は整数しか使えません。そこで`(int)`を付けてキャストしています。<br>
そして、整数化したタイル座標を２次元配列の添字に使い、タイル番号を`tile`変数に代入します。

`tile`が「通行できないタイル番号リスト」に含まれていれば、そのタイルは通行できません。<br>
ある値がリストに含まれているか調べるには、`Array.IndexOf`(アレイ・インデックス・オブ、「配列の何番目か」という意味)メソッドを使います。<br>
`IndexOf`メソッドは、パラメータが配列に含まれる場合はその添字を、含まれない場合は`-1`を返します。

`IndexOf`の結果が`0`以上なら「通行できないタイル」なので、`true`を返してメソッドを終了します。<br>
右手側、正面、左手側の３つのタイルが全て「通行可能」であれば、`false`を返します。

<div style="page-break-after: always"></div>

### 1.3 通行できないタイルに入れないようにする

それでは、`CheckBlockingTile`メソッドを使って、通行できないタイルに入れないようにしましょう。<br>
`Update`メソッドにある、実際に勇者を動かすプログラムの下に、次のプログラムを追加してください。

> ４方向分のプログラムがあります。最初の方向を書いたら、あとはコピペを活用して書くとよいでしょう。

```diff
       float d = MathF.Sqrt(moveX * moveX + moveY * moveY); // ななめ移動対策
       form.HeroChara.X += 320.0f * moveX / d * deltaTime;
       form.HeroChara.Y += 320.0f * moveY / d * deltaTime;
     }
+
+    // キャラの下側が進入できないタイルの場合、そのタイルの外に押し出す
+    if (CheckBlockingTile(form.Map, form.HeroChara, offsetDown))
+    {
+      // Y座標を、衝突判定の下側が、現在のタイルの下端に接する位置に強制移動する
+      form.HeroChara.Y = MathF.Floor(form.HeroChara.Y / 64) * 64 + 32;
+    }
+
+    // キャラの上側が進入できないタイルの場合、そのタイルの外に押し出す
+    if (CheckBlockingTile(form.Map, form.HeroChara, offsetUp))
+    {
+      // Y座標を、衝突判定の上側が、現在のタイルの下端に接する位置に強制移動する
+      form.HeroChara.Y = MathF.Floor(form.HeroChara.Y / 64) * 64 + 64;
+    }
+
+    // キャラの左側が進入できないタイルの場合、そのタイルの外に押し出す
+    if (CheckBlockingTile(form.Map, form.HeroChara, offsetLeft))
+    {
+      // X座標を、衝突判定の左側が、現在のタイルの左端に接する位置に強制移動する
+      form.HeroChara.X = MathF.Floor(form.HeroChara.X / 64) * 64 + 28;
+    }
+
+    // キャラの右側が進入できないタイルの場合、そのタイルの外に押し出す
+    if (CheckBlockingTile(form.Map, form.HeroChara, offsetRight))
+    {
+      // X座標を、衝突判定の右側が、現在のタイルの右端に接する位置に強制移動する
+      form.HeroChara.X = MathF.Floor(form.HeroChara.X / 64) * 64 + 36;
+    }
   } // Update メソッドブロックの終わり

   // マップシーンを描く
   public override void Draw(Form1 form, Graphics g)
```

各タイルの原点は「タイルの左上隅」です。キャラ座標をタイル原点に配置すると表示がずれてしまいます。<br>
そこで、衝突判定から逆算した移動量を足して、キャラがタイルとぴったり接触する位置に設定します。

<div style="page-break-after: always"></div>

数値の根拠は以下の図を参照してください。

<div align="center"><img alt="" width="40%" src="images/19_chara_offset.png" /></div>

最後に、勇者の初期座標を変更します。左上は海に囲まれていて移動できないためです。<br>
`Init`メソッドに次のプログラムを追加してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr  = new Bitmap("assets/images/tile_character.png");
       form.Map = new Map("sample_overworld_64.csv");
+      form.HeroChara.X = 32 * 64;
+      form.HeroChara.Y = 30 * 64;
     } // Init メソッドブロックの終わり

     // マップシーンを更新する
     public override void Update(Form1 form, float deltaTime)
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
勇者が水色タイル、青色タイル、山タイルなどに入れなくなっていたら成功です。

<pre class="tnmai_assignment">
<strong>【課題01 マップを変更する】</strong>
現在のマップファイル<code>sample_overworld_64.csv</code>を、冬休み課題で作成した
地上マップのファイル名に変更しなさい。勇者の初期座標も、マップに合わせて変更すること。
</pre>

### 1.4 NPCクラスを作る

ロールプレイングゲームの街には、住人たちが暮らしているものです。街の住人のような「プレイヤーが操作しない<br>
キャラクター」のことを、 **NPC**(ノン・プレイヤー・キャラクター、「プレイヤーではない人物」という意味)といいます。<br>
街マップにNPCを配置して、会話できるようにしましょう。

まずマップを街に変更します。<br>
`MapScene.cs`を開き、`Init`メソッドにあるマップを作成するプログラムを、次のように変更してください。

```diff
     public override void Init(Form1 form)
     {
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr  = new Bitmap("assets/images/tile_character.png");
-      form.Map = new Map("sample_overworld_64.csv");
-      form.HeroChara.X = 32 * 64;
-      form.HeroChara.Y = 30 * 64;
+      form.Map = new Map("sample_town.csv");
+      form.HeroChara.X = 3 * 64;
+      form.HeroChara.Y = 12 * 64;
     } // Init メソッドブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
ゲームを開始したとき、街のマップに変わっていたら成功です。

<div align="center"><img alt="" width="40%" src="images/19_sample_town.png" /></div>

次にNPCクラスを作ります。プロジェクトに`Npc.cs`という名前のファイルを追加してください。<br>
追加したファイルを開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // ノンプレイヤーキャラクター
   internal class Npc
   {
-  }
-}
+  } // Npc 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

<div style="page-break-after: always"></div>

最初に、変数とコンストラクタを書きます。`Npc`クラスに次のプログラムを追加してください。

```diff
   // ノンプレイヤーキャラクター
   internal class Npc
   {
+    public Character Chara; // 表示用キャラデータ
+    public string Name;     // 名前
+    public int ScriptIndex; // スクリプト番号
+
+    // 方向別アニメーション範囲の配列
+    private static readonly Rectangle[,] animeMan = {
+      {new(48,0,16,16)}, {new(48,0,16,16)}, {new(48,0,16,16)}, {new(48,0,16,16)} };
+
+    // コンストラクタ
+    public Npc(int x, int y, string name, int script)
+    {
+      Chara = new(x, y, animeMan, 0);
+      Name = name;
+      ScriptIndex = script;
+    } // コンストラクタブロックの終わり
   } // Npc 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

「スクリプト番号」は、あとで会話機能を組み込むときに使います。<br>
スクリプトは「台本」や「脚本」という意味です。

NPCの人数や配置は、マップによって違います。そこで、NPCはマップデータの一部として扱うことにします。<br>
`Map.cs`を開き、次のプログラムを追加してください。

```diff
   // マップの情報を管理するクラス
   internal class Map
   {
     public int[,] TileMap = null!;  // タイルマップ
+    public List<Npc> NpcList = new(); // NPC

     // コンストラクタ
     public Map(string filename)
```

<div style="page-break-after: always"></div>

NPCのデータは`Map`クラスにありますが、そのデータを使うのは`MapScene`クラスです。<br>
`MapScene.cs`を開き、`Update`メソッドブロックに、NPCの状態を更新するプログラムを追加してください。

```diff
       if (CheckBlockingTile(form.Map, form.HeroChara, offsetRight))
       {
         // X座標を、衝突判定の右側が、現在のタイルの右端に接する位置に強制移動する
         form.HeroChara.X = MathF.Floor(form.HeroChara.X / 64) * 64 + 36;
       }
+
+      // NPCを更新する
+      for (int a = 0; a < form.Map.NpcList.Count; a++)
+      {
+        form.Map.NpcList[a].Chara.Update(deltaTime);
+      }
     } // Update メソッドブロックの終わり

     // マップシーンを描く
     public override void Draw(Form1 form, Graphics g)
```

次にNPCを描きます。`Draw`メソッドに次のプログラムを追加してください。

```diff
           g.DrawImage(bmpTileBg, destRect, srcRect, GraphicsUnit.Pixel);
         }
       }
       g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
+
+      // NPCを描く
+      for (int a = 0; a < form.Map.NpcList.Count; a++)
+      {
+        Character chara = form.Map.NpcList[a].Chara;
+        if (chara.AnimeRect != null)
+        {
+          g.DrawImage(bmpTileChr,
+            new RectangleF(basePosX + chara.X - 32, basePosY + chara.Y - 32, 64, 64),
+            chara.GetAnimeRect(), GraphicsUnit.Pixel);
+        }
+      } // NPCを描くforブロックの終わり

       // 勇者を描く
       g.DrawImage(bmpTileChr,
         new RectangleF(Form1.RenderWidth / 2 - 32, Form1.RenderHeight / 2 - 32, 64, 64),
         form.HeroChara.GetAnimeRect(), GraphicsUnit.Pixel);
```

<div style="page-break-after: always"></div>

これでNPCを表示する準備は整いました。動作確認のため、NPCをひとり追加しましょう。<br>
`MapScene`クラスの`Init`メソッドに、次のプログラムを追加してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr = new Bitmap("assets/images/tile_character.png");
       form.Map = new Map("sample_town.csv");
+      form.Map.NpcList.Add(new(7 * 64 + 32, 6 * 64 + 32, "TestMan", 0));
       form.HeroChara.X = 3 * 64;
       form.HeroChara.Y = 12 * 64;
     } // Init メソッドブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街の中に、ひとりの金髪の男性キャラが表示されていたら成功です。

<div align="center"><img alt="" width="40%" src="images/19_npc_0.png" /></div>

### 1.5 NPCの画像を選べるようにする

街にはさまざまな人が暮らしていることでしょう。全員が金髪の若い男性の街は、少ないはずです。<br>
そこで、NPCの画像を選べるようにしましょう。<br>
`Npc.cs`を開き、次のようにアニメーション範囲の配列を増やしてください。

```diff
     // 方向別アニメーション範囲の配列
     private static readonly Rectangle[,] animeMan = {
       {new(48,0,16,16) }, {new(48,0,16,16)}, {new(48,0,16,16)}, {new(48,0,16,16)} };
+    private static readonly Rectangle[,] animeOldMan = {
+      {new(96,0,16,16) }, {new(96,0,16,16)}, {new(96,0,16,16)}, {new(96,0,16,16)} };
+    private static readonly Rectangle[,] animeWoman = {
+      {new(144,0,16,16) }, {new(144,0,16,16)}, {new(144,0,16,16)}, {new(144,0,16,16)} };
+    private static readonly Rectangle[,] animeOldWoman = {
+      {new(192,0,16,16) }, {new(192,0,16,16)}, {new(192,0,16,16)}, {new(192,0,16,16)} };
+    private static readonly Rectangle[][,] animeList = {
+      animeMan, animeOldMan, animeWoman, animeOldWoman };

     // コンストラクタ
     public Npc(int x, int y, string name, int script)
```

次に、コンストラクタを次のように書き換えてください。

```diff
     // コンストラクタ
-    public Npc(int x, int y, string name, int script)
+    public Npc(int x, int y, int image, string name, int script)
     {
+      Rectangle[,]? anime = null;
+      if (image >= 0)
+      {
+        anime = animeList[image];
+      }
-      Chara = new(x, y, animeMan, 0);
+      Chara = new(x, y, anime, 0);
       Name = name;
       ScriptIndex = script;
```

次に、NPCを追加するプログラムを変更します。<br>
`MapScene.cs`を開き、`Init`メソッドあるNPCを追加するプログラムを、次のように変更してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr = new Bitmap("assets/images/tile_character.png");
       form.Map = new Map("sample_town.csv");
-      form.Map.NpcList.Add(new(7 * 64 + 32, 6 * 64 + 32, "TestMan", 0));
+      form.Map.NpcList.Add(new(7 * 64 + 32, 6 * 64 + 32, 0, "TestMan", 0));
+      form.Map.NpcList.Add(new(8 * 64 + 32, 10 * 64 + 32, 1, "TestOldMan", 0));
+      form.Map.NpcList.Add(new(6 * 64 + 32, 8 * 64 + 32, 2, "TestWoman", 0));
       form.HeroChara.X = 3 * 64;
       form.HeroChara.Y = 12 * 64;
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街の中に、画像の異なる３種類のキャラが表示されていたら成功です。

<pre class="tnmai_assignment">
<strong>【課題02 NPCを追加する】</strong>
<code>Init</code>メソッドに、おばあさんのNPCを表示するプログラムを追加しなさい。
おばあさんのデータは次のとおりです。
  タイル座標=(8,8)  画像番号=3  NPC名="TestOldwoman"  スクリプト番号=0
</pre>

<div align="center"><img alt="" width="33%" src="images/19_npc_1.png" /></div>

### 1.6 NPCをマップファイルから読み込む

NPCの配置はマップごとに違うはずです。そうなると、マップファイルにNPC配置を書けると便利です。<br>
タイル配置は`map`～`endmap`の間に書きました。NPC配置は`npc`～`endnpc`の間に書くことにします。<br>
NPCデータは以下の形式とします。

&emsp;**X座標, Y座標, 画像の種類, 名前, スクリプト番号**

X座標とY座標はタイル単位で指定します。ドット単位だと、マップとの対応関係が分かりにくいからです。<br>
「画像の種類」は分かりやすさのために以下の名称で指定し、読み込んだときに画像番号に変換します。

| 画像の種類 | 画像番号 |
|:---------|:-:|
| man      | 0 |
| oldman   | 1 |
| woman    | 2 |
| oldwoman | 3 |

`assets/map`フォルダにある`sample_town.csv`ファイルを開き、`endmap`の下に次のテキストを追加してください。

```diff
 0,0,0,0,0,0,0,0,0,0,1,1,1,1,0,0,0,0,0,0,0,0,0,0
 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
 endmap
+npc
+7,6,man,TestNpc1,0
+11,10,woman,TestNpc2,0
+endnpc
```

次に、NPCデータを読み込むプログラムを書きます。<br>
`Map.cs`を開き、コンストラクタに次のプログラムを追加してください。

```diff
             TileMap[y, x] = int.Parse(tileList[x]);
           }
         } // タイル番号を読み込むforブロックの終わり
       } // マップデータのifブロックの終わり
+      // 先頭が npc で始まる行を見つけたら、そこから endnpc までがNPCデータ
+      else if (v[0] == "npc")
+      {
+      } // NPCデータのelse ifブロックの終わり
     } // ファイルを読み込むforブロックの終わり
     sr.Close(); // ファイルを閉じる
   } // コンストラクタブロックの終わり
```

続いて、NPCデータを読み込むfor文を追加してください。

```diff
       // 先頭が npc で始まる行を見つけたら、そこから endnpc までがNPCデータ
       else if (v[0] == "npc")
       {
+        for (; ; )
+        {
+          s = sr.ReadLine(); // 1行読み込む
+          if (s == null)
+          {
+            break; // 読み込む行が無くなったら終了
+          }
+          string[] data = s.Split(','); // カンマで区切る
+          if (data[0] == "endnpc")
+          {
+            break; // 先頭が endnpc なら、NPCの読み込みを終了
+          }
+
+          // NPCのタイル座標を読み取り、キャラの座標に変換
+          int x = int.Parse(data[0]) * 64 + 32;
+          int y = int.Parse(data[1]) * 64 + 32;
+
+          // NPCの画像の種類を読み取り、画像番号に変換
+          string[] imageNameList = { "man", "oldman", "woman", "oldwoman" };
+          int image = Array.IndexOf(imageNameList, data[2]);
+
+          // NPCの名前とスクリプト番号を読み取る
+          string name = data[3];
+          int scriptIndex = int.Parse(data[4]);
+
+          // NPCデータをリストに追加
+          NpcList.Add(new(x, y, image, name, scriptIndex));
+        }
       } // NPCデータのelse ifブロックの終わり
     } // ファイルを読み込むforブロックの終わり
```

動作確認用のNPC追加プログラムは削除しましょう。<br>
`MapScene.cs`を開き、`Init`メソッドあるNPCを追加するプログラムを削除してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr = new Bitmap("assets/images/tile_character.png");
       form.Map = new Map("sample_town.csv");
-      form.Map.NpcList.Add(new(8 * 64 + 32, 6 * 64 + 32, 0, "TestMan", 0));
-      form.Map.NpcList.Add(new(7 * 64 + 32, 6 * 64 + 32, 1, "TestOldMan", 0));
-      form.Map.NpcList.Add(new(6 * 64 + 32, 8 * 64 + 32, 2, "TestWoman", 0));
-      form.Map.NpcList.Add(new(9 * 64 + 32, 8 * 64 + 32, 3, "TestOldWoman", 0));
       form.HeroChara.X = 3 * 64;
       form.HeroChara.Y = 12 * 64;
     } // Init メソッドブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街の中に、男性キャラと女性キャラがひとりずつ表示されていたら成功です。

<div align="center"><img alt="" width="35%" src="images/19_npc_2.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題03 NPCを増やす】</strong>
マップファイルに以下の２人のNPCを追加しなさい。
  - タイル座標=(6,17) 画像の種類=oldman NPC名=TestOldman スクリプト番号=1
  - タイル座標=(15,5) 画像の種類=oldwoman NPC名=TestOldwoman スクリプト番号=1
</pre>

<div style="page-break-after: always"></div>

## 2 NPCと会話する

### 2.1 会話データを読み込む

次は、NPCと会話する機能を作ります。NPCとの会話を可能にするには以下の機能が必要です。

> 1. 会話データ
> 2. テキスト表示用のフォント
> 3. 会話を表示するテキストウィンドウ
> 4. 会話を実行するクラス
> 5. キーが押されたら正面のNPCと会話する機能

会話データは、NPCと同様にCSVファイルに追加し、`script`～`endscript`の間に書くようにします。<br>
会話データは以下のように、スクリプト番号と、会話の文章を`"`で囲んだデータの２つで構成します。

&emsp;**スクリプト番号, "文章"**

`assets/map`フォルダにある`sample_town.csv`ファイルを開き、`endmap`の下に次のテキストを追加してください。

```diff
 npc
 7,6,man,TestNpc1,0
 11,10,woman,TestNpc2,0
 6,17,oldman,TestOldman,1
 15,5,oldwoman,TestOldwoman,1
 endnpc
+script
+0,"いらっしゃいませ。"
+1,"こんにちは。いい天気ですね。"
+endscript
```

若い男性と女性のNPCのスクリプト番号は`0`なので、`0`番の「いらっしゃいませ。」を話します。<br>
おじいさんとおばあさんのスクリプト番号は`1`なので、`1`番の「こんにちは。いい天気ですね。」を話します。

次に、会話データ用の変数を用意し、会話データを読み込むプログラムを書きます。<br>
会話データ用の変数名は`ScriptList`(スクリプト・リスト、「台本リスト」という意味)とします。

<div style="page-break-after: always"></div>

今回は`List`クラスではなく、`Dictionary`(ディクショナリ、「辞書」という意味)クラスを使います。<br>
`Map.cs`を開き、会話データ用の変数を追加してください。

```diff
   internal class Map
   {
     public int[,] TileMap = null!;  // タイルマップ
     public List<Npc> NpcList = new(); // NPCのリスト
+    public Dictionary<int, string> ScriptList = new(); // 会話スクリプトのリスト

     // コンストラクタ
     public Map(string filename)
```

`Dictionary`クラスを使うには、次のように変数を宣言します。

&emsp;**Dictionary<番号の型, データの型> 変数名;**

配列や`List`クラスは、データを連続的に管理します。<br>
そのため、例えば「3番目と20番目にだけデータを入れたい」という場合に無駄が生じます。<br>
この例の場合、0,1番目と4～19番目には「何もない」というデータを入れておく必要があります。<br>

これに対して、`Dictionary`クラスは「指定した番号にだけデータを入れる」ようになっています。<br>
「何もない」データを入れる部分が作られないので、データを効率的に扱えます。<br>
ただし、「連続した番号を全て利用する」場合は、仕組みが単純な配列やリストのほうが効率的になります。

今回`Dictionary`を選んだのは、スクリプト番号を管理するときに便利だからです。<br>
例えば、店の会話は`0`番から、通常の会話は`10`番からというように、目的別に番号を分けるて管理します。

それでは、CSVファイルからスクリプトデータを読み込みましょう。<br>
コンストラクタのNPCデータを読み込むelse if文の下に、次のプログラムを追加してください。

```diff
           int scriptIndex = int.Parse(data[4]);
           NpcList.Add(new(x, y, image, name, scriptIndex));
         }
       } // NPCデータのelse ifブロックの終わり
+      // 先頭が script で始まる行を見つけたら、そこから endscript までが会話データ
+      else if (v[0] == "script")
+      {
+      } // スクリプトデータのelse ifブロックの終わり
      } // ファイルを読み込むforブロックの終わり
      sr.Close(); // ファイルを閉じる
    } // コンストラクタブロックの終わり
```

<div style="page-break-after: always"></div>

スクリプトデータは番号と文章の２要素だけなので、読み込みは簡単です。<br>
スクリプトデータを読み込むelse if文に、次のプログラムを追加してください。

```diff
       // 先頭が script で始まる行を見つけたら、そこから endscript までが会話データ
       else if (v[0] == "script")
       {
+        for (; ; )
+        {
+          s = sr.ReadLine(); // 1行読み込む
+          if (s == null)
+          {
+            break; // 読み込む行が無くなったら終了
+          }
+          string[] data = s.Split(','); // カンマで区切る
+          if (data[0] == "endscript")
+          {
+            break; // 先頭が endscript なら、スクリプトの読み込みを終了
+          }
+
+          // スクリプトデータをリストに追加
+          ScriptList.Add(int.Parse(data[0]), data[1]);
+        }
       } // スクリプトデータのelse ifブロックの終わり
      } // ファイルを読み込むforブロックの終わり
```

`Dictionary`にデータを追加するには`Add`(アド)メソッドを使います。<br>
パラメータには、番号とデータを指定します。

### 2.2 テキスト用フォントを追加する

次に、フォントを作成しましょう。文章の表示にはフォントが必要だからです。<br>
このフォントは、会話だけでなく、コマンド選択やステータス表示でも使いたいので、`Form1`に追加します。

テキスト表示用のフォントなので、変数名は`FontText`(フォント・テキスト)としましょう。<br>
`Form1`を開き、乱数の変数の下に、テキストフォント用の変数を追加してください。

```diff
     public const int vkReturn = 13; // Enterキー
     public const int vkEscape = 27; // ESCキー
     public const int vkSpace = 32;  // スペースバー
+
+    public Font FontText = null !; // 文章用フォント

     internal Character HeroChara; // 勇者キャラクター
     internal Map Map = null !;    // マップデータ
```

次に、`Init`メソッドにフォントを読み込むプログラムを追加してください。

```diff
   // ゲーム状態を初期化する
   public void Init()
   {
+    // フォントを読み込む
+    float dpiScale = 96.0f / DeviceDpi;
+    FontText = new("Segoe UI", 24.0f * dpiScale);
+
     Rectangle[,] animeRect = {
       { new(0, 0,16,16), new(16, 0,16,16), new(32, 0,16,16), new(16, 0,16,16) }, // 下
       { new(0,16,16,16), new(16,16,16,16), new(32,16,16,16), new(16,16,16,16) }, // 左
```

### 2.3 テキストウィンドウを作る

フォントを用意できたので、テキストウィンドウを作成しましょう。<br>
クラス名は`TextWindow`(テキスト・ウィンドウ、「文章ウィンドウ」という意味)とします。<br>
1.2節を参考に、プロジェクトに`TextWindow.cs`というファイルを追加してください。<br>
追加した`TextWindow.cs`を開き、プログラムを次のように変更してください。

```diff
 using System;
 using System.Collections.Generic;
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
+using System.Drawing.Drawing2D;

 namespace FantasyRPG
 {
+  // テキスト表示ウィンドウ
   internal class TextWIndow
   {
-  }
-}
+  } // TextWindow 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に、変数を追加します。まずウィンドウの位置と大きさが必要です。<br>
それと、多くのRPGでは、会話の雰囲気を出すために、文章を１文字ずつ表示しています。<br>
この機能を実現するために、「最終的に表示する文章」と「現在表示中の文章」の２つを分けて持ちます。

<div style="page-break-after: always"></div>

`TextWindow`クラスに、次のプログラムを追加してください。

```diff
   // テキスト表示ウィンドウ
   internal class TextWIndow
   {
+    public int X = (int)(Form1.RenderWidth * 0.175);      // ウィンドウ左上のX座標
+    public int Y = (int)(Form1.RenderHeight * 0.7);       // ウィンドウ左上のY座標
+    public int Width = (int)(Form1.RenderWidth * 0.65);   // ウィンドウの幅
+    public int Height = (int)(Form1.RenderHeight * 0.25); // ウィンドウの高さ
+    public bool IsKeyWaiting = false; // true=キー入力待ち false=何もしない
+    public bool IsFinished = true;    // true=全ての文字を処理した false=未処理の文字がある
+    public string Text = null !;      // 処理する文字列
+    public int CharIndex = 0;         // 次に処理する文字の位置
+    public List<string> DrawList = new(); // 表示する文章のリスト 
   } // TextWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

「ウィンドウの位置」は変数`X`と`Y`、「大きさ」は変数`Width`(ウィス)と`Height`(ハイト)です。<br>
ウィンドウの位置と大きさは、**画面サイズに対する比率** で決めています。<br>
直接ドット単位で決めてしまうと、もし画面サイズを変えたくなったときにいちいち調整が必要だからです。

`IsKeyWaiting`(イズ・キー・ウェイティング、「キーを待っている？」という意味)は、キー入力待ちを判定します。<br>
`IsFinished`(イズ・フィニッシュド、「完了した？」という意味)は、すべての文字が表示されたかを判定します。

`Text`(テキスト)は「表示する文章」、`DrawList`(ドロー・リスト)は「実際に表示中の文章」をあらわします。<br>
`CharIndex`(キャラ・インデックス、「文字の位置」という意味)は「どの文字まで表示したか」をあらわします。

### 2.4 文章を設定するメソッドを作る

変数の次はメソッドを作ります。テキストウィンドウに必要なメソッドは、以下の３つです。

> 1. 表示する文章を設定するメソッド
> 2. 表示する文章を１文字ずつ増やすメソッド
> 3. ウィンドウと文章を描くメソッド

まずは「文章を設定するメソッド」から作りましょう。<br>
名前は`SetText`(セット・テキスト、「文章を設定する」という意味)とします。

<div style="page-break-after: always"></div>

`TextWindow`クラスに次のプログラムを追加してください。

```diff
     public string Text = null !;   // 処理する文字列
     public int CharIndex = 0;      // 次に処理する文字の位置
     public List<string> DrawList = new(); // 表示する文章のリスト 
+
+    // 文章を設定する
+    public void SetText(string text)
+    {
+      IsKeyWaiting = false; // キー入力待ちを解除
+      IsFinished = false;   // 終了状態を解除
+      Text = text;          // 表示する文章を設定
+      CharIndex = 0;        // 処理する文字の位置を先頭に戻す
+      DrawList.Clear();     // 以前の文章を消去
+      DrawList.Add("");     // 最初の行を作成
+    } // SetText メソッドブロックの終わり
   } // TextWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

新しい文章を設定すると、前の文章は消去され、新しく設定された文章の表示が開始されます。

### 2.5 表示する文章を１文字ずつ増やすメソッドを作る

次に、状態を更新するメソッドを作ります。名前は`Update`(アップデート)とします。<br>
`Update`メソッドでは、`Text`変数の`CharIndex`番目の文字を、`DrawList`にコピーします。<br>
`SetText`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       DrawList.Clear();   // 表示する文章を消去
       DrawList.Add("");   // 最初の行を作成
     } // SetText メソッドブロックの終わり
+
+    // テキストウィンドウを更新する
+    public void Update(Form1 form, float deltaTime)
+    {
+      // すべての文字が処理済みなら何もしない
+      if (IsFinished)
+      {
+        return;
+      }
+
+      // キー入力待ち
+      if (IsKeyWaiting)
+      {
+        // キーが押されたら、キー入力待ちを解除
+        if (form.GetKeyDown(Form1.vkReturn))
+        {
+          IsKeyWaiting = false;
+        }
+        return;
+      }
+
+      // 最後の文字まで処理済みなら、終了状態にする
+      if (CharIndex >= Text.Length) {
+        IsFinished = true;
+        return;
+      }
+
+      // 表示する文字をひとつ増やす
+      DrawList[DrawList.Count - 1] += Text[CharIndex];
+      CharIndex++; // 次の文字を指す
+
+      // 最後の文字まで処理したら、キー入力待ちにする
+      if (CharIndex >= Text.Length)
+      {
+        IsKeyWaiting = true;
+      }
+    } // Update メソッドブロックの終わり
   } // TextWindow 型ブロックの終わり
} // FantasyRPG 名前空間ブロックの終わり
```

この`Update`メソッドを実行するたびに、表示する文字が１文字ずつ増えます。<br>
すべての文字を表示し終えたら、`IsKeyWaiting`が`true`になり、入力待ちに切り替わります。<br>
Enterキーが押されると`IsFinished`が`true`になり、表示完了となります。

### 2.6 文章を表示するメソッドを作る

続いて、ウィンドウを描いて、その中に文章を表示するメソッドを作ります。名前は`Draw`(ドロー)とします。<br>
ウィンドウを描くには、`Graphics`クラスの以下のメソッドを使います。

* `FillRectangle`(フィル・レクタングル、「四角形を塗りつぶす」という意味)
* `DrawRectangle`(ドロー・レクタングル、「四角形を描く」という意味)

`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
         IsFinished = true;
       }
     } // Update メソッドブロックの終わり
+
+    // テキストウィンドウを描く
+    public void Draw(Form1 form, Graphics g)
+    {
+      // ウィンドウを描く
+      Rectangle rect = new(X, Y, Width, Height); // ウィンドウの位置と大きさ
+      g.FillRectangle(new SolidBrush(Color.DarkBlue), rect); // 四角形を塗りつぶす
+      g.DrawRectangle(new Pen(Color.LightBlue, 4), rect); // 四角形の枠を描く
+
+      // 文章を描く
+      Point pt = new(X, Y);
+      for (int a = 0; a < DrawList.Count; a++)
+      {
+        TextRenderer.DrawText(g, DrawList[a], form.FontText, pt, Color.White);
+        pt.Y += form.FontText.Height;
+      }
+    } // Draw メソッドブロックの終わり
   } // TextWindow 型ブロックの終わり
} // FantasyRPG 名前空間ブロックの終わり
```

メソッドによって、塗りつぶす色の指定方法が違う点に注意してください。<br>
`FillRectangle`メソッドは`SolidBrush`(ソリッド・ブラシ)クラスで指定します。
`DrawRectangle`メソッドは`Pen`(ペン)クラスで指定します。

### 2.7 会話を実行するクラスを作る

次に、NPCとの会話を実行するクラスを作ります。<br>
会話などのイベント(出来事)を制御するテキストは **スクリプト** (「台本、脚本」という意味)」と呼ばれます。<br>
そこで、クラス名は`ScriptRunner`(スクリプト・ランナー、「スクリプト実行者」という意味)とします。

プロジェクトに`ScriptRunner.cs`という名前のファイルを追加してください。<br>
追加した`ScriptRunner.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // スクリプトを実行するクラス
   internal class ScriptRunner
   {
-  }
-}
+    private int scriptIndex = -1; // 実行するスクリプト番号
+    private int charIndex = 0;    // 次に処理する文字の位置
+    private TextWindow textWindow = new(); // 会話ウィンドウ
+
+  } // ScriptRunner 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に、実行状態を判定するメソッド、スクリプトを指定するメソッドを書きます。<br>
名前はそれぞれ`IsRunning`(イズ・ランニング、「動いている？」という意味)、`SetScript`(セット・スクリプト、「スクリプトを設定する」という意味)とします。`ScriptRunner`クラスに次のプログラムを追加してください。

```diff
   // スクリプトを実行するクラス
   internal class ScriptRunner
   {
+    // スクリプトが実行中なら true、実行していなければ false
+    public bool IsRunning()
+    {
+      return scriptIndex >= 0;
+    } // IsRunning メソッドブロックの終わり
+
+    // 実行するスクリプトを設定する
+    public void SetScript(int index)
+    {
+      scriptIndex = index;
+      charIndex = 0;
+    } // SetScript メソッドブロックの終わり
   } // ScriptRunner 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

次に、スクリプトを解析して会話ウィンドウを開く、`Update`メソッドを作ります。<br>
`SetScript`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       scriptIndex = index;
       charIndex = 0;
     } // SetScript メソッドブロックの終わり
+
+    // スクリプトを実行する
+    public void Update(Form1 form, float deltaTime)
+    {
+      // スクリプト番号が未指定なら何もしない
+      if (scriptIndex < 0)
+      {
+        return;
+      }
+
+      // テキスト表示が終わるまで何もしない
+      textWindow.Update(form, deltaTime);
+      if (textWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      // スクリプトを解析し、実行する
+      string script = form.Map.ScriptList[scriptIndex];     
+      for (; charIndex < script.Length; charIndex++)
+      {
+        // 記号 " は会話の開始記号
+        if (script[charIndex] == '"')
+        {
+          // 次の記号 " までをテキストとして表示
+          charIndex++; // 開始記号を飛ばす
+          int endOfText = script.IndexOf('"', charIndex); // 終わりの記号"の位置を取得
+          textWindow.SetText(script.Substring(charIndex, endOfText - charIndex));
+          charIndex = endOfText + 1; // 終了記号の次の文字を指す
+          return;
+        }
+      } // スクリプトを解析するforブロックの終わり
+
+      // 実行完了したので、スクリプト番号をリセット
+      scriptIndex = -1;
+    } // Update メソッドブロックの終わり
   } // ScriptRunner 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

`Substring`(サブストリング、「部分文字列」という意味)は、「第1パラメータで指定された位置から、第2パラメータ個の文字を取り出す」メソッドです。

続いて、テキストウィンドウを描く`Draw`メソッドを作ります。<br>
`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       // 実行完了したので、スクリプト番号をリセット
       scriptIndex = -1;
     } // Update メソッドブロックの終わり
+
+    // ウィンドウを描く
+    public void Draw(Form1 form, Graphics g)
+    {
+      if (IsRunning() && textWindow.IsFinished == false)
+      {
+        textWindow.Draw(form, g);
+      }
+    } // Draw メソッドブロックの終わり
   } // ScriptRunner 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

これで`ScriptRunner`クラスは完成です。

<div style="page-break-after: always"></div>

### 2.8 スクリプトランナーを組み込む

`ScriptRunner`クラスをマップシーンに組み込みます。<br>
`MapScene.cs`を開き、`ScriptRunner`型の変数を追加してください。

```diff
     // 画像用変数
     private Bitmap bmpTileBg = null !;   // 背景
     private Bitmap bmpTileChr  = null !; // キャラクター
+
+    // スクリプト実行用の変数
+    private ScriptRunner scriptRunner = null !;

     // 通行できないタイル番号
     private static readonly int[] blockingTileList = {
```

次に、スクリプトランナーを作成します。`Init`メソッドに次のプログラムを追加してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr  = new Bitmap("assets/images/tile_character.png");
+      scriptRunner = new();
       form.Map = new Map("sample_town.csv");
       form.HeroChara.X = 3 * 64;
```

続いて、スクリプトランナーを実行します。`Update`メソッドに次のプログラムを追加してください。

```diff
       // 一時停止中は何もしない
       if (IsPause)
       {
         return;
       }
+
+      // スクリプト実行中は、他のことをしない
+      scriptRunner.Update(form, deltaTime);
+      if (scriptRunner.IsRunning())
+      {
+        return;
+      }

       // 勇者キャラを更新
       form.HeroChara.Update(deltaTime);
```

<div style="page-break-after: always"></div>

それから、スクリプトランナーを描きます。`Draw`メソッドに次のプログラムを追加してください。

```diff
       // 勇者を描く
       g.DrawImage(bmpTileChr,
         new RectangleF(Form1.RenderWidth / 2 - 32, Form1.RenderHeight / 2 - 32, 64, 64),
         form.HeroChara.GetAnimeRect(), GraphicsUnit.Pixel);
+
+      // スクリプトを描く
+      scriptRunner.Draw(form, g);
     } // Draw メソッドブロックの終わり

     // キャラクターが向いている方向にある、通行不可タイルを調べる
```

これで、マップシーンにスクリプトランナーが組み込まれました。

### 2.9 NPCと会話する

勇者の正面にNPCがいるときEnterキーが押されたら、会話が始まるようにしましょう。<br>
まずNPCの衝突範囲を決めます。`Character.cs`を開き、次のプログラムを追加してください。

```diff
   internal class Character
   {
+    // キャラクターの衝突範囲
+    public const int Left = -28;
+    public const int Right = 27;
+    public const int Top = -8;
+    public const int Bottom = 31;
 
     public float X; // X座標
     public float Y; // Y座標
```

次に`MapScene.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
     // NPCを更新する
     for (int a = 0; a < form.Map.NpcList.Count; a++)
     {
       form.Map.NpcList[a].Chara.Update(deltaTime);
     }

+    // Enterキーが押されたら、正面にいるNPCと会話する
+    if (form.GetKeyDown(Form1.vkReturn))
+    {
+      // 勇者の眼の前の座標を計算
+      float[,] frontOffset = { { 0, 64 }, { -64, 0 }, { 64, 0 }, { 0, -64 } };
+      float frontX = form.HeroChara.X + frontOffset[(int)form.HeroChara.Dir, 0];
+      float frontY = form.HeroChara.Y + frontOffset[(int)form.HeroChara.Dir, 1];
+
+      // 正面のタイルが「テーブル(タイル番号36)」の場合、テーブルの向こう側を調べる
+      int frontId = form.Map.TileMap[(int)(frontY / 64), (int)(frontX / 64)];
+      if (frontId == 36)
+      {
+        frontX += frontOffset[(int)form.HeroChara.Dir, 0];
+        frontY += frontOffset[(int)form.HeroChara.Dir, 1];
+      }
+
+      // 眼の前にNPCがいれば、そのNPCと会話する
+      for (int a = 0; a < form.Map.NpcList.Count; a++)
+      {
+        Npc npc = form.Map.NpcList[a];
+        float dx = npc.Chara.X - frontX;
+        float dy = npc.Chara.Y - frontY;
+        if (dx >= Character.Left - 4 && dx <= Character.Right + 4 &&
+          dy >= Character.Top - 4 && dy <= Character.Bottom + 4)
+        {
+          scriptRunner.SetScript(npc.scriptIndex);
+          return;
+        }
+      }
+    } // NPCと会話するifブロックの終わり
   } // Update メソッドブロックの終わり

   // マップシーンを描く
   public override void Draw(Form1 form, Graphics g)
```

少し離れていても会話できるように、会話可能な範囲は、衝突判定より4ドット広くしています。<br>
プログラムが書けたら`FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
NPCの前に立ってEnterキーを押したとき、会話が始まったら成功です。

<div align="center"><img alt="" width="40%" src="images/19_script_runner.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題04 会話スクリプトを増やす】</strong>
<code>sample_town.csv</code>に以下の変更を加えて、会話の種類を増やしなさい。
  - NPC名が<code>TestNpc2</code>のスクリプト番号を<code>2</code>にする
  - NPC名が<code>TestOldwoman</code>のスクリプト番号を<code>3</code>にする
  - スクリプトを追加: 番号<code>2</code>、文章 "悪魔が復活したとか。恐ろしい。"
  - スクリプトを追加: 番号<code>3</code>、文章 "ここは宿屋だよ。"
</pre>

<div style="page-break-after: always"></div>

## 3 スクリプト・コマンド

### 3.1 接触すると自動的にスクリプトが起動するNPCを作る

多くのRPGでは、ワールドマップ上の街や洞窟に入ったり、階段を昇り降りすると、別のマップに移動します。<br>
この機能は、 **見えないNPCに触れると起動するスクリプト** として作成できます。<br>
起動方法を選べるように、NPCごとにスクリプトの起動方法を指定できるようにします。

起動方法は列挙型で、名前は`EventTrigger`(イベント・トリガー、「出来事の引き金」という意味)とします。<br>
列挙型のメンバは、会話タイプの`Talk`(トーク)と、接触タイプの`Contact`(コンタクト)とします。
`Npc.cs`を開き、起動方法の列挙型と変数を追加してください。

```diff
     public Character Chara; // 表示用キャラデータ
     public string Name;     // 名前
     public int ScriptIndex; // スクリプト番号
+
+    // イベントの引き金
+    public enum EventTrigger
+    {
+      Talk,    // 会話操作で起動
+      Contact, // 接触で起動
+    }
+    public EventTrigger Trigger;

     // 方向別アニメーション範囲の配列
     private static Rectangle[,] animeMan = {
```

次に、コンストラクタにイベントトリガーのパラメータを追加してください。

```diff
     // コンストラクタ
-    public Npc(int x, int y, int image, string name, int script)
+    public Npc(int x, int y, int image, string name, EventTrigger t, int script)
     {
       Rectangle[,]? anime = null;
       if (image >= 0)
       {
         anime = animeList[image];
       }
       Chara = new(x, y, anime, 0);
       Name = name;
       ScriptIndex = script;
+      Trigger = t;
     } // コンストラクタブロックの終わり
   } // Npc 型ブロックの終わり
```

次に、NPCデータにトリガーの種類を追加します。追加位置は、スクリプト番号の手前にします。

&emsp;**X座標, Y座標, 画像, 名前, <font color="red">トリガー</font>, スクリプト番号**

トリガー部分には、会話なら`talk`、接触なら`contact`と書くことにします。<br>
`sample_town.csv`を開き、`npc`データを次のように変更してください。

```diff
 endmap
 npc
-7,6,man,TestNpc1,0
-11,10,woman,TestNpc2,2
-6,17,oldman,TestOldman,1
-15,5,oldwoman,TestOldwoman,3
+7,6,man,TestNpc1,talk,0
+11,10,woman,TestNpc2,talk,2
+6,17,oldman,TestOldman,talk,1
+15,5,oldwoman,TestOldwoman,talk,3
+1,11,man,TestContact,contact,0
 endnpc
 script
 0,"いらっしゃいませ。"
```

変更したNPCデータを読み込みます。<br>
`Map.cs`を開き、コンストラクタに次のプログラムを追加してください。

```diff
           string[] imageNameList = { "man", "oldman", "woman", "oldwoman" };
           int image = Array.IndexOf(imageNameList, data[2]);

           // NPCの名前とスクリプト番号を読み取る
           string name = data[3];
+          Npc.EventTrigger trigger = Npc.EventTrigger.Talk;
+          if (data[4] == "contact")
+          {
+            trigger = Npc.EventTrigger.Contact;
+          }
-          int scriptIndex = int.Parse(data[4]);
+          int scriptIndex = int.Parse(data[5]);

           // NPCデータをリストに追加
-          NpcList.Add(new(x, y, image, name, scriptIndex));
+          NpcList.Add(new(x, y, image, name, trigger, scriptIndex));
         }
       } // NPCデータのelse ifブロックの終わり
```

NPCに接触したら、会話が始まるようにします。<br>
`MapScene.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
     // NPCを更新する
     for (int a = 0; a < form.Map.NpcList.Count; a++)
     {
       form.Map.NpcList[a].Chara.Update(deltaTime);
     }
+
+    // 接触型NPCと接触したらスクリプトを実行する
+    for (int a = 0; a < form.Map.NpcList.Count; a++)
+    {
+      // トリガーが「接触ではない」NPCは無視する
+      Npc npc = form.Map.NpcList[a];
+      if (npc.Trigger != Npc.EventTrigger.Contact)
+      {
+        continue;
+      }
+
+      // NPCとの接触判定
+      float dx = npc.Chara.X - form.HeroChara.X;
+      float dy = npc.Chara.Y - form.HeroChara.Y;
+      if (dx > Character.Left - Character.Right &&
+        dx < Character.Right - Character.Left &&
+        dy > Character.Top - Character.Bottom &&
+        dy < Character.Bottom - Character.Top)
+      {
+        scriptRunner.SetScript(npc.ScriptIndex);
+        return;
+      }
+    } // 接触型NPCを判定するforブロック終わり

     // Enterキーが押されたら、正面にいるNPCと会話する
     if (form.GetKeyDown(Form1.vkReturn))
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
左にいる青年に触れたとき、すぐに会話が始まったら成功です。

<div align="center"><img alt="" width="40%" src="images/19_npc_contact.png" /></div>

### 3.2 スクリプト命令

スクリプトに、NPCに触れるとマップを切り替える機能を追加しましょう。<br>
この機能は、スクリプトに以下のテキストを書かれていたら発動することにします。

&emsp;**@map マップファイル名 X座標 Y座標;**

プログラムでは、実行中のスクリプトに`@map`という単語を見つけたら、マップを切り替えます。<br>
`sample_town.csv`を開き、NPCデータとスクリプトを次のように変更してください。

```diff
 6,17,oldman,TestOldman,talk,1
 15,5,oldwoman,TestOldwoman,talk,3
-1,11,man,TestContact,contact,0
+1,11,none,TestContact,contact,100
+1,12,none,TestContact2,contact,100
 endnpc
 script
 0,"いらっしゃいませ。"
 1,"こんにちは。いい天気ですね。"
 2,"ここは道具屋だよ。何か買うかね？"
 3,"この街の宿屋はうちだけだよ。泊まっていくかい？"
+100,@map sample_overworld_64.csv 30 30;
 endscript
```

> スクリプト番号を`100`にしたのは、あとで会話スクリプトを増やすとき、会話とマップ変更のスクリプトが混ざらないようにするためです。

次に、スクリプト命令を扱うプログラムを書きます。スクリプト命令は次の書式になります。

* 命令の範囲: `@`を見つけたら「命令の始まり」、直後の`;`が「命令の終わり」
* 命令: `@`の直後の単語が「命令」
* パラメータ: 命令の後ろには「空白区切り」でパラメータが並ぶ

`ScriptRunner.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
           int endOfText = script.IndexOf('"', charIndex); // 終わりの記号"の位置を取得
           textWindow.SetText(script.Substring(charIndex, endOfText - charIndex));
           charIndex = endOfText + 1; // 終了記号の次の文字を指す
           return;
         }
+
+        // コマンド(機能)は記号@で始まる
+        if (script[charIndex] == '@')
+        {
+          // 記号;までをコマンドとして、空白区切りで分解
+          charIndex++; // 開始記号を飛ばす
+          int endOfCommand = script.IndexOf(';', charIndex); // コマンド終了位置を調べる
+          string[] command =
+            script.Substring(charIndex, endOfCommand - charIndex).Split(' ');
+          charIndex = endOfCommand; // コマンドの終わりを指す
+
+          // @map マップファイル名 X座標 Y座標;
+          if (command[0] == "map")
+          {
+            form.Map = new Map(command[1]);
+            form.HeroChara.X = int.Parse(command[2]) * 64 + 32;
+            form.HeroChara.Y = int.Parse(command[3]) * 64 + 32;
+          }
+        } // コマンドを処理するifブロックの終わり
       } // スクリプトを解析するforブロックの終わり

       // 実行完了したので、スクリプト番号をリセット
       scriptIndex = -1;
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
左に移動して街から出ようとしたとき、地上マップに切り替わったら成功です。

<div align="center"><img alt="" width="40%" src="images/19_script_command_map.png" /></div>

### 3.3 街に入る

地上マップから街に入れるようにしましょう。<br>
`sample_overworld_64.csv`を開き、`npc`ブロックと`script`ブロックを追加してください。

```diff
 6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,...
 6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,6,...
 endmap
+npc
+29,29,none,SampleTown,contact,100
+endnpc
+script
+100,@map sample_town.csv 2 11;
+endscript
```

`npc`と`script`を追加したら、`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街から地上マップに出て、地上マップの街タイルに触れたとき、街マップに切り替わったら成功です。

<pre class="tnmai_assignment">
<strong>【課題05 街と地上マップの切り替えを作る】</strong>
<code>@map</code>コマンドの移動先マップ名を、自分で作成した地上マップと街マップの名前に変更しなさい。
移動先のタイル座標を、適切な座標に変更すること。
</pre>

<pre class="tnmai_assignment">
<strong>【課題06 @mapコマンドでマップをつなぐ】</strong>
全てのCSVファイルにNPCと<code>@map</code>コマンドのスクリプトを追加して、
地上マップと全ての街マップ、およびダンジョンマップの間を、相互に移動できるようにしなさい。
</pre>

<pre class="tnmai_assignment">
<strong>【課題07 NPCを増やす】</strong>
以下の手順を参考に、すべての街に数人のNPCを配置し、会話スクリプトを設定しなさい。

  1. 武器と防具の店、道具屋、宿屋の会話を設定する。

  2. ボスの名前、倒すべき理由、倒すための手順(必要な道具やマップを巡る順序)を決める。
     - 「蘇った悪のボスを倒す」くらい単純なストーリーがよい。複雑な話は書くのに時間がかかる。

  3. NPCにストーリーの断片を語らせる。以下のような会話が考えられる。
     - 最初の街: ボス復活の噂、物資の遅延の噂、ボスを倒す手順のヒント、次に行くべき街の方角
     - 中盤の街: ボスを倒す手順のヒント(秘密の洞窟の場所、必要な道具等)、次の街のヒント
     - 終盤の街: 具体的なボスの弱点、各地の街や洞窟に隠された場所や装備品のヒント
</pre>







