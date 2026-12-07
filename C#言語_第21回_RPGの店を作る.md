[C#言語2026 第21回]

# ロールプレイングゲームの店を作る

## キーポイント

* 
* 
* 
* 
* 

&emsp;1回目: シーン管理システム、タイトル表示、マップ表示、マップ読み込み<br>
&emsp;2回目: NPC表示、テキストウィンドウ、会話スクリプト、マップ遷移命令<br>
&emsp;3回目: 戦闘、コマンドウィンドウ、魔法<br>
&emsp;**今回: レベルアップ、ステータス表示、宿屋、店、武器と防具、メニュー画面**<br>
&emsp;5回目: セーブとロード、フラグ制御、所持金増減命令、アイテム命令、宝箱、NPC移動命令、タイル命令、敵遭遇命令

## 1 レベルアップ

### 1.1 経験値とお金を作る

RPGの勇者はレベルアップするものです。しかし、レベルアップには経験値が必要です。<br>
そこで、勇者とモンスターに経験値と、ついでに所持金を設定しましょう。<br>
`Hero.cs`を開き、次のプログラムを追加してください。

```diff
     public int Vitality = 4;     // バイタリティ(耐久力)
     public int Intelligence = 3; // インテリジェンス(知力)
     public int Agility = 4;      // アジリティ(敏捷性)
+    public int Level = 1;        // レベル
+    public int Experience = 0;   // 経験値
+    public int Money = 100;      // 所持金
     public List<Magic> MagicList = new(); // 魔法リスト
   } // Hero 型ブロックの終わり
```

次に、`MonsterData.cs`を開き、モンスターデータに経験値と所持金を追加してください。

```diff
     public int Attack;   // アタック(攻撃力)
     public int Defense;  // ディフェンス(防御力)
     public int Agility;  // アジリティ(敏捷性)
+    public int Experience; // 経験値
+    public int Money;      // 所持金

     // コンストラクタ
-    public MonsterData(string name, string image, int hp, int mp, int att, int def, int agi)
+    public MonsterData(string name, string image, int hp, int mp, int att, int def, int agi,
+      int exp, int money)
     {
       Name = name;
       Image = image;
       MaxHp = hp;
       MaxMp = mp;
       Attack = att;
       Defense = def;
       Agility = agi;
+      Experience = exp;
+      Money = money;
     }

     // モンスターデータ表
     public static readonly MonsterData[] List =
     {
-      new("スライム", "slime.png", 5, 0, 4, 2, 2),
-      new("バット", "bat.png", 8, 0, 5, 3, 4),
-      new("ゴブリン", "goblin.png", 12, 0, 6, 5, 3),
+      new("スライム", "slime.png", 5, 0, 4, 2, 2, 1, 2),
+      new("バット", "bat.png", 8, 0, 5, 3, 4, 3, 2),
+      new("ゴブリン", "goblin.png", 12, 0, 6, 5, 3, 4, 5),
     };
   } // MonsterData 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

### 1.2 経験値とお金を獲得する

モンスターを倒したら、経験値と所持金を増やしましょう。<br>
`BattleScene.cs`を開き、`Update`メソッドにある`MonsterAction`状態のifブロックに、次のプログラムを追加してください。

```diff
       // モンスターの行動
       if (monster.Hp <= 0)
       {
-        textWindow.SetText(monster.Data.Name + "を倒した！");
+        textWindow.SetText(monster.Data.Name + "を倒した！" +
+          monster.Data.Experience + "の経験値を獲得、" + "銀貨" + monster.Data.Money + "枚を手に入れた");
+        form.Hero.Experience += monster.Data.Experience;
+        form.Hero.Money += monster.Data.Money;
         state = State.End; // 戦闘終了
         return;
       }
```

プログラムが書けたら`FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
モンスターを倒したとき、経験値とお金が手に入ったら成功です。

### 1.3 テキスト制御機能を作る

勝利テキストはかなり長いです。経験値やお金の桁数が増えたら、文字がウィンドウからはみ出てしまうでしょう。<br>
そこで、テキストを途中で改行したり、キー入力を待ったりできる機能を追加しましょう。<br>
`TextWindow.cs`を開き、`Update`メソッドを次のように変更してください。

```diff
     // 最後の文字まで処理済みなら、終了状態にする
     if (CharIndex >= Text.Length) {
       IsFinished = true;
       return;
     }
+
+    // 文字が記号 @ ならテキスト制御コマンド
+    //   @n 改行
+    //   @e Enterを待つ
+    if (Text[CharIndex] == '@' && CharIndex + 1 < Text.Length)
+    {
+      char code = Text[CharIndex + 1];
+      if (code == 'n') {
+        DrawList.Add("");
+        CharIndex += 2;
+        if (DrawList.Count > 4) {
+          DrawList.RemoveAt(0); // 最大4行に制限する
+        }
+        return;
+      }
+      else if (code == 'e')
+      {
+        IsKeyWaiting = true;
+        CharIndex += 2;
+        return;
+      }
+    }

     // 表示する文字をひとつ増やす
     DrawList[DrawList.Count - 1] += Text[CharIndex];
     CharIndex++; // 次の文字を指す
```

次に`BattleScene.cs`を開き、モンスターを倒したときのテキストを次のように変更してください。

```diff
       // モンスターの行動
       if (monster.Hp <= 0)
       {
-        textWindow.SetText(monster.Data.Name + "を倒した！" +
-          monster.Data.Experience + "の経験値を獲得した　銀貨" + monster.Data.Money + "枚を手に入れた");
+        textWindow.SetText(monster.Data.Name + "を倒した！@e@n" +
+          monster.Data.Experience + "の経験値を獲得した@n銀貨" + monster.Data.Money + "枚を手に入れた");
         form.Hero.Experience += monster.Data.Experience;
         form.Hero.Money += monster.Data.Money;
         state = State.End; // 戦闘終了
```

プログラムが書けたら`FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
モンスターを倒すとEnterキー待ちになり、経験値とお金のテキストが改行されていたら成功です。

### 1.4 平均値が出やすいランダム

レベルアップするとパラメータが上昇します。<br>
上昇値はランダムにしたいですが、ランダムすぎる運ゲーにはしたくないです。<br>
そこで、「平均値が出やすいランダム」を作ります。簡単な方法は、複数の乱数を合成することです。

例えば、サイコロを２個ふった合計は以下の表になります。

|       | 1 | 2 | 3 | 4 | 5 | 6 |
|:-----:|:-:|:-:|:-:|:-:|:-:|:-:|
| **1** | 2 | 3 | 4 | 5 | 6 | 7 |
| **2** | 3 | 4 | 5 | 6 | 7 | 8 |
| **3** | 4 | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10|
| **5** | 6 | 7 | 8 | 9 | 10| 11|
| **6** | 7 | 8 | 9 | 10| 11| 12|

|  出目  |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 | 12 |
|:------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|**確率**|1/36|2/36|3/36|4/36|5/36|6/36|5/36|4/36|3/36|2/36|1/36|

この表を見ると 7 は 6/36 の確率で、 6 と 8 は 5/36 の確率で出現しています。<br>
しかし、 2 と 12 の確率はわずか 1/36 で、 3 や 11 の確率も 2/36 しかありません。<br>
このように、組み合わせる乱数の数を増やすほど平均値が出やすくなり、最小値や最大値は出にくくなります。

> この「回数を増やすと真ん中が出やすくなる」という法則には、「中心極限定理」という強そうな名前が付けられています。<br>
> 英語にすると「セントラル・リミット・シアラム」です。必殺技の名前みたいですね。

今回作る乱数メソッドは、より平均値が出やすいように、3個の乱数を組み合わせることにします。<br>
メソッド名は`GetRand3`(ゲット・ランド・スリー、「３つの乱数の平均を得る」という意味)とします。<br>
`Form1`を開き、次のプログラムを追加してください。

```diff
     public bool GetKey(int key)
     {
       return keyStateList[key];
     }
+
+    // 平均値が出やすい乱数
+    public int GetRand3(int n)
+    {
+      return (int)((Rand.Next(n) + Rand.Next(n) + Rand.Next(n)) / 3 + 0.5f);
+    }

     // コンストラクタ
     public Form1()
```

`0.5f`を足しているのは四捨五入のためです。<br>
例えば`n = 5`の場合、切り捨てだと`0`になる組み合わせは(0,0,0),(0,0,1),(0,1,1),(0,0,2)の4つです。<br>
しかし、最大値の`4`になる組み合わせは(4,4,4)の1種類しかありません。<br>
この現象は中間の`1`と`3`についても発生し、`1`のほうが出やすくなります。

四捨五入の場合、`0`になる組み合わせは(0,0,0),(0,0,1)の2つに減ります。<br>
そして、最大値の`4`になる組み合わせは(4,4,4),(3,4,4)の2つに増えます。<br>
四捨五入することで、最小値と最大値の出現率を同じにできます。また、中間の値も均等な確率になります。

> 切り捨て(平均値がわずかに小さくなる)を考慮としてゲームバランスを調整できるなら、四捨五入は不要です。
> ただ、数値が直感からずれるので、基本的には四捨五入するほうが調整しやすいです。

### 1.5 レベルアップ

さて、レベルアップを作るためには「必要経験値」と「ステータス上昇量」を決める必要があります。<br>

RPGのモンスターは、強さに応じた経験値を持っています。<br>
ですが、レベル１のスライムの経験値を１として、レベル15のドラゴンの経験値を15にしてしまうと、<br>
スライムを15匹倒せばドラゴンと同じ経験を得られてしまいます。これは納得しにくいです。

TODO: ここにスライムx15とドラゴンの画像を入れる

そのため、多くのRPGではモンスターの経験値は強さの指数関数倍になっています。<br>
例えば、経験値をレベルの２乗にすると、ドラゴンの経験値は225になります。<br>
レベル15のドラゴンが、レベル１のスライム225匹分の強さというのは、まあ納得できる範囲でしょう。

TODO: ここにスライムx225とドラゴンの画像を入れる

得られる経験値が強さの指数関数倍になると、レベルアップに必要な経験値も指数関数倍にする必要があります。<br>
そうしないと、レベルアップに必要な討伐数がどんどん少なくなってしまいます。<br>
むしろ、序盤はレベルを上げやすく、終盤は上げにくくしたいので、レベルに応じて討伐数を増やしたいです。

これらを考慮した結果、本テキストのRPGでは、必要経験値は「目標レベルの３乗」とします。<br>
この計算式では、例えばレベル１から２に上げるには`2 x 2 x 2 = 8`点の経験値が必要です。<br>
また、ステータス上昇量は、クリアレベルを20として、ステータスが100になるように「約`4`～`5`」とします。

それではレベルアップを作りましょう。まず戦闘シーンに「レベルアップ状態」を増やします。<br>
`BattleScene.cs`を開き、`State`列挙型に`LevelUp`(レベルアップ)という名前の状態を追加してください。

```diff
       HeroAction,    // 勇者の行動
       UseMagic,      // 魔法を使う
       MonsterAction, // モンスターの行動
+      LevelUp,       // レベルアップ
       End,           // 戦闘終了
     }
     private State state = State.HeroAction;
```

次に、`Update`メソッドにある`MonsterAction`状態からの遷移先を、レベルアップ状態に変更してください。

```diff
         textWindow.SetText(monster.Data.Name + "を倒した！@e@n" +
           monster.Data.Experience + "の経験値を獲得した@n銀貨" + monster.Data.Money + "枚を手に入れた");
         form.Hero.Experience += monster.Data.Experience;
         form.Hero.Money += monster.Data.Money;
-        state = State.End; // 戦闘終了
+        state = State.LevelUp; // レベルアップ判定
         return;
       }
```

続いて、`MonsterAction`状態のelse ifブロックの下に、レベルアップ状態のプログラムを追加してください。

```diff
       textWindow.SetText(monster.Data.Name + "の攻撃！" +
         form.Hero.Name + "は" + damage + "のダメージを受けた！");
       state = State.HeroAction; // 勇者のターンに戻る
     }
+    else if (state == State.LevelUp)
+    {
+      // レベルアップ判定
+      int nextLevel = form.Hero.Level + 1;
+      int targetExp = nextLevel * nextLevel * nextLevel; // 次のレベルに必要な経験値
+      if (form.Hero.Experience >= targetExp)
+      {
+        string text = "レベルが" + nextLevel + "に上がった！@n";
+        form.Hero.Level = nextLevel;
+        form.Hero.Strength += form.GetRand3(11); // 平均値=5
+        form.Hero.Intelligence += form.GetRand3(9); // 平均値=4
+        form.Hero.Vitality += form.GetRand3(10); // 平均値=4.5
+        form.Hero.Agility += form.GetRand3(10); // 平均値=4.5
+        form.Hero.MaxHp += form.GetRand3(form.Hero.Vitality / 10 + 9); // 平均値=4～
+        form.Hero.MaxMp += form.GetRand3(form.Hero.Intelligence / 10 + 7); // 平均値=3～
+
+        // 習得レベルに達した魔法があれば、その魔法を覚える
+        Magic? magic = Array.Find(Magic.List, (e) => { return e.Level == form.Hero.Level; });
+        if (magic != null)
+        {
+          text += magic.Name + "の魔法を覚えた！";
+          form.Hero.MagicList.Add(magic);
+        }
+        textWindow.SetText(text);
+      }
+      state = State.End; // 戦闘終了
+    }
     else
     {
       // 戦闘終了
       form.PopScene(); // 元のシーンに戻る
```

レベルアップの確認をしたいので、勇者から魔法を取り上げて、代わりに経験値を与えます。<br>
`Form1`を開き、`Init`メソッドのプログラムを次のように変えてください。

```diff
         { new(0,48, 16, 16), new(16,48, 16, 16), new(32,48, 16, 16), new(16,48, 16, 16) }, // 上
       };
       HeroChara = new(0, 0, animeRect, 6);
-      Hero.MagicList.Add(Magic.List[0]);
-      Hero.MagicList.Add(Magic.List[1]);
+      Hero.Experience = 6;
 
       ChangeScene(new TitleScene());
     } // Init メソッドブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
スライムを１体倒してもレベルアップせず、２体目を倒したときレベルアップしたら成功です。<br>
なお、バットとゴブリンからは逃げることをおすすめします。

### 1.6 ステータスウィンドウ

レベルが上がるとステータスが変化します。<br>
現在のステータスが分かるように、ステータスウィンドウを作りましょう。<br>
クラス名は`StatusWindow`(ステータス・ウィンドウ、「状態ウィンドウ」という意味)とします。

プロジェクトに`StatusWindow.cs`というファイルを追加してください。<br>
追加した`StatusWindow.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // ステータスウィンドウ
   internal class StatusWindow
   {
-  }
-}
+    public int X = 100; // ウィンドウの左上X座標
+    public int Y = 50;  // ウィンドウの左上Y座標
+
+    // 文章を描く
+    private void DrawText(Form1 form, Graphics g, string text, int x, int y)
+    {
+      TextRenderer.DrawText(g, text, form.FontText, new Point(x, y), Color.White);
+    } // DrawText メソッドブロックの終わり
+  } // StatusWindow 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

ステータスウィンドウにはいくつもテキストを描く必要があります。<br>
毎回`TextRenderer.DrawText`と書かなくて済むように、文章を描くメソッドを作っています。

次にステータスウィンドウを描くメソッドを作ります。メソッド名は`Draw`とします。<br>
`DrawText`メソッドブロックの下に、次のプログラムを追加してください。

```diff
     private void DrawText(Form1 form, Graphics g, string text, int x, int y)
     {
       TextRenderer.DrawText(g, text, form.FontText, new Point(x, y), Color.White);
     } // DrawText メソッドブロックの終わり
+
+    // ステータスウィンドウを描く
+    public void Draw(Form1 form, Graphics g)
+    {
+      // ウィンドウを描く
+      Rectangle rect = new(X, Y, 300, 320);
+      g.FillRectangle(new SolidBrush(Color.DarkBlue), rect);
+      g.DrawRectangle(new Pen(Color.LightBlue, 4), rect);
+
+      // 文章を描く
+      int h = 45; // 行の高さ
+      DrawText(form, g, form.Hero.Name, X, Y);
+      DrawText(form, g, "レベル " + form.Hero.Level, X, Y + h * 1);
+      DrawText(form, g, "HP " + form.Hero.Hp + "/" + form.Hero.MaxHp, X, Y + h * 2);
+      DrawText(form, g, "MP " + form.Hero.Mp + "/" + form.Hero.MaxMp, X + 150, Y + h * 2);
+      DrawText(form, g, "筋力 " + form.Hero.Strength, X, Y + h * 3);
+      DrawText(form, g, "体力 " + form.Hero.Vitality, X + 150, Y + h * 3);
+      DrawText(form, g, "知力 " + form.Hero.Intelligence, X, Y + h * 4);
+      DrawText(form, g, "敏捷 " + form.Hero.Agility, X + 150, Y + h * 4);
+      int nextLevel = form.Hero.Level + 1;
+      int nextExp = (nextLevel * nextLevel * nextLevel);
+      DrawText(form, g, "経験 " + form.Hero.Experience + "/" + nextExp, X, Y + h * 5);
+      DrawText(form, g, "所持金 " + form.Hero.Money, X, Y + h * 6);
+    } // Draw メソッドブロックの終わり
   } // StatusWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

`Draw`メソッドでは、ウィンドウの下地を描いて、あとはひたすらステータスを描きます。<br>
ステータスウィンドウはこれで完成です。

それでは、完成したステータスウィンドウを、戦闘シーンに追加しましょう。<br>
`BattleScene.cs`を開き、ステータスウィンドウの変数を追加してください。

```diff
   internal class BattleScene : Scene
   {
     private Monster monster = null !;
     private TextWindow textWindow = null !;
+    private StatusWindow statusWindow = null !;
     private CommandWindow? commandWindow;
     private CommandWindow? magicWindow;
```

次に、`Init`メソッドにステータスウィンドウを作るプログラムを追加してください。

```diff
     public override void Init(Form1 form)
     {
       monster = new(form.Rand.Next(MonsterData.List.Length));
       textWindow = new();
       textWindow.SetText(monster.Data.Name + "があらわれた！");
+      statusWindow = new();
     } // Init メソッドブロックの終わり
```

続いて、`Draw`メソッドにステータスウィンドウを描くプログラムを追加してください。

```diff
       g.CompositingMode = CompositingMode.SourceOver; // 透過処理を有効化
       g.DrawImage(monster.Bmp, x, y, monster.Bmp.Width, monster.Bmp.Height);
 
       // ウィンドウを描く
       textWindow.Draw(form, g);
+      statusWindow.Draw(form, g);
       commandWindow?.Draw(form, g);
       magicWindow?.Draw(form, g);
       itemWindow?.Draw(form, g);
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
戦闘シーンに入ったとき、左上に勇者のステータスが表示されていたら成功です。


## 2 ショップ

### 2.1 宿屋(やどや)シーンを作る

レベルアップすれば、バットやゴブリンとも対等に戦えるでしょう。<br>
ですが、戦闘で傷ついた身体を休める場がなくては、やがて負けるときが来ます。<br>
そんな未来は勇者には似合いません。傷を癒せる「宿屋」のシーンを作りましょう。<br>
宿屋シーンには、以下の３つの状態を作ります。

> 1. 選択状態: コマンドウィンドウで「はい」か「いいえ」を選択し、結果によって分岐
>    * 泊まらない場合: さよならテキストを表示し、シーン終了へ
>    * 泊まる場合(所持金が足りている): 所持金を減らし、HPとMPを回復し、宿泊状態へ
>    * 泊まる場合(所持金不足): 金額不足テキストを表示し、シーン終了へ
> 2. 宿泊状態: フェードアウト、フェードイン演出後、シーン終了へ
> 3. 終了状態: 元のシーンに戻る

シーン名は`InnScene`(イン・シーン、「宿屋シーン」という意味)とします。<br>
選択状態は`Choice`(チョイス、「選ぶ」という意味)、宿泊状態は`Stay`(ステイ、「泊まる」という意味)、終了状態は`End`(エンド)という名前にします。

それでは、プロジェクトに`InnScene.cs`というファイルを追加してください。<br>
追加した`InnScene.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // 宿屋シーン
-  internal class InnScene
+  internal class InnScene : Scene
   {
-  }
-}
+    private TextWindow textWindow = null!;
+    private CommandWindow? choiceWindow = null!;
+    private int price;              // 宿泊費
+    private float fadeTimer = 0.0f; // フェードアウト・インのタイマー
+
+    // 宿屋シーンの状態
+    private enum State
+    {
+      Choice, // 泊まる・泊まらないの選択
+      Stay,   // 宿泊演出
+      End,    // シーン終了
+    }
+    private State state = State.Choice;
+
+    // コンストラクタ
+    public InnScene(int p)
+    {
+      price = p;
+    } // コンストラクタブロックの終わり
+  } // InnScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に、宿屋シーンを初期化する`Init`(イニット)メソッドを作ります。<br>
`Init`メソッドではテキストウィンドウを作成し、最初の文章を設定します。<br>
コンストラクタブロックの下に、次のプログラムを追加してください。

```diff
     public InnScene(int p)
     {
       price = p;
     } // コンストラクタブロックの終わり
+
+    // 宿屋シーンを初期化する
+    public override void Init(Form1 form)
+    {
+      textWindow = new();
+      textWindow.SetText("宿屋へようこそ@n一泊銀貨" + price + "枚ですが、お泊りになりますか？");
+    } // Init メソッドブロックの終わり
   } // InnScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

続いて、宿屋シーンを更新する`Update`(アップデート)メソッドを作ります。<br>
`Update`メソッドでは、テキストウィンドウの表示完了を待って、状態に応じた処理を実行します。<br>
`Init`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       textWindow = new();
       textWindow.SetText("宿屋へようこそ@n一泊銀貨" + price + "枚ですが、お泊りになりますか？");
     } // Init メソッドブロックの終わり
+
+    // 宿屋シーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      // テキストが全て表示されるまで待つ
+      textWindow.Update(form, deltaTime);
+      if (textWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      choiceWindow?.Update(form, deltaTime);
+
+      // 状態に応じて処理を変える
+      if (state == State.Choice)
+      {
+        // 泊まる・泊まらないの選択
+      }
+      else if (state == State.Stay)
+      {
+        // 宿泊演出
+      }
+      else
+      {
+        // シーン終了
+        form.PopScene(); // 元のシーンに戻る
+      }
+    } // Update メソッドブロックの終わり
   } // InnScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

「泊まる・泊まらないの選択」では、まず選択ウィンドウを開く必要があります。<br>
`State.Choice`状態のifブロックに、次のプログラムを追加してください。

```diff
       // 状態に応じて処理を変える
       if (state == State.Choice)
       {
         // 泊まる・泊まらないの選択
+        // 選択ウィンドウが開いていなければ、選択ウィンドウを開く
+        if (choiceWindow == null)
+        {
+          choiceWindow = new(200, 400, 200, new string[,] { { "泊まる" }, { "やめておく" } });
+        }
+
+        // 選択されるまで待つ
+        if (choiceWindow.IsFinished == false)
+        {
+          return;
+        }
+        int index = choiceWindow.Index; // 選択された番号を取得
+        choiceWindow = null; // 選択ウィンドウを削除
       }
       else if (state == State.Stay)
```

次に、泊まる・泊まらないが選択されたあとのプログラムを書きます。<br>
選択ウィンドウを削除するプログラムの下に、次のプログラムを追加してください。

```diff
           return;
         }
         int index = choiceWindow.Index; // 選択された番号を取得
         choiceWindow = null; // 選択ウィンドウを削除
+
+        // 「泊まる」が選択された場合
+        if (index == 0)
+        {
+          // 所持金が足りていれば、HPとMPを回復して宿泊演出に進む
+          // 所持金不足ならシーン終了に進む
+          if (form.Hero.Money > price)
+          {
+            form.Hero.Money -= price; // 宿泊費を前払い
+            form.Hero.Hp = form.Hero.MaxHp; // HP全回復
+            form.Hero.Mp = form.Hero.MaxMp; // MP全回復
+            textWindow.SetText("ごゆっくりお休みください");
+            state = State.Stay; // 宿泊演出に進む
+          }
+          else
+          {
+            textWindow.SetText("お金が足りません");
+            state = State.End; // シーン終了に進む
+          }
+        }
+        // 「やめておく」が選択されたか、キャンセルされた場合
+        else
+        {
+          textWindow.SetText("またお越しください");
+          state = State.End; // シーン終了に進む
+        }
       }
       else if (state == State.Stay)
```

これで選択状態は完成です。次は、宿泊演出状態のプログラムを書きます。<br>
宿泊演出では、フェードアウト・フェードインを制御するタイマーを進めます。<br>
タイマーが1秒を超えたらシーンを終了します。<br>
`State.Stay`状態のelse ifブロックに、次のプログラムを追加してください。

```diff
           state = State.End; // シーン終了に進む
         }
       }
       else if (state == State.Stay)
       {
         // 宿泊演出
+        // フェードアウト・フェードインのタイマーを進める
+        fadeTimer += deltaTime;
+
+        // 1秒を超えたらテキストを表示して、シーンを終了する
+        if (fadeTimer >= 1.0f)
+        {
+          textWindow.SetText("またお越しください");
+          state = State.End; // シーン終了
+        }
       }
       else
```

最後に、宿屋シーンを描く`Draw`(ドロー)メソッドを作ります。<br>
ドローメソッドではウィンドウと、宿泊演出のフェードアウト・フェードインを描きます。<br>
`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
         form.PopScene(); // 元のシーンに戻る
       }
     } // Update メソッドブロックの終わり
+
+    // 宿屋シーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+      // ウィンドウを描く
+      textWindow.Draw(form, g);
+      choiceWindow?.Draw(form, g);
+
+      // フェードアウト
+      if (fadeTimer > 0.0f && fadeTimer <= 0.5f)
+      {
+        SolidBrush sb = new(Color.FromArgb((int)(fadeTimer * 2 * 255), Color.Black));
+        g.FillRectangle(sb, new Rectangle(0, 0, Form1.RenderWidth, Form1.RenderHeight));
+      }
+      // フェードイン
+      else if (fadeTimer > 0.5f && fadeTimer <= 1.0f)
+      {
+        SolidBrush sb = new(Color.FromArgb((int)(255 - (fadeTimer - 0.5f) * 2 * 255), Color.Black));
+        g.FillRectangle(sb, new Rectangle(0, 0, Form1.RenderWidth, Form1.RenderHeight));
+      }
+    } // Draw メソッドブロックの終わり
   } // InnScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

フェードアウト・フェードインは、画面全体を黒く塗りつぶすことで再現します。<br>
このとき、アルファ値(透明度)を徐々に変化させて、少しずつ暗くなるようにしています。<br>
今回の描画に使っている **GDI+** の場合、アルファ値`0`が完全透明、アルファ値`255`が完全不透明です。<br>
タイマーは`0.0`～`1.0`なので、計算で`0`～`255`に変換してアルファ値にしています。

これで宿屋シーンは完成です。

### 2.2 スクリプトに宿屋命令を追加する

完成した宿屋シーンですが、どこで宿屋シーンに切り替えるべきでしょう？<br>
多くのRPGでは宿屋の入口に店員や主人がいて、彼らNPCに話しかけることで宿屋シーンになります。<br>
となると、会話を制御する`ScriptRunner`クラスで宿屋シーンに切り替えるのがよさそうです。

そこで、スクリプト命令として「宿屋命令」を追加します。今回作成する宿屋命令は、以下のようになります。

&emsp;**@inn 宿泊費;**

`ScriptRunner.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
             form.Map = new Map(command[1]);
             form.HeroChara.X = int.Parse(command[2]) * 64 + 32;
             form.HeroChara.Y = int.Parse(command[3]) * 64 + 32;
           }
+          // @inn 宿泊費;
+          else if (command[0] == "inn")
+          {
+            int price = int.Parse(command[1]);
+            form.PushScene(new InnScene(price));
+          }
         } // コマンドを処理するifブロックの終わり
       } // スクリプトを解析するforブロックの終わり
```

`town_00.csv`を開き、NPCデータとスクリプトに、次のテキストを追加してください。

```diff
 npc
 7,6,man,TestNpc1,talk,0
 6,17,woman,TestNpc2,talk,1
 1,11,none,TestNpc3,contact,2
 1,12,none,TestNpc4,contact,2
+15,5,oldman,Innkeeper,talk,3
 endnpc
 script
 0,"こんにちは。"
 1,"いらっしゃいませ。"
 2,@map overworld_small.csv 30 30;
+3,@inn 8;
 endscript
```

> `Innkeeper`(イン・キーバー)は「宿屋の主人」という意味です。

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街の右上の建物にいる老人に話しかけたとき、宿屋シーンが起動したら成功です。



### 2.3 アイテムを作る

現在の勇者がやっているのは「普段着のまま素手でモンスターを殴り倒す」ことです。<br>
格闘家ならともかく、いわゆる「勇者」の戦い方ではありません。<br>
いまなら、 ~~少々ぼったくりでも~~ 武器や防具を買ってもらえそうです。<br>
そこで、店(みせ)シーンを作って武器と防具を売り出しましょう。

最初に、売り物である武器と防具のデータを作りましょう。<br>
武器と防具は、まとめて`Item`(アイテム)クラスとして扱うことにします。<br>
そして、「アイテムの種類」という列挙型を作り、武器、鎧、盾を分類します。

プロジェクトに`Item.cs`というファイルを追加してください。<br>
追加した`Item.cs`を開き、`ItemType`(アイテム・タイプ、「アイテムの種類」という意味)という列挙型を追加してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
 
 namespace FantasyRPG
 {
+  // アイテムの種類
+  public enum ItemType
+  {
+    Weapon, // 武器
+    Armor,  // 鎧
+    Shield, // 盾
+  }
+
+  // アイテム
   internal class Item
   {
-  }
-}
+  } // Item 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に、アイテムの変数とコンストラクタを書きます。<br>
アイテムには「種類」「名前」「性能値」「販売価格」の４つの変数を持たせます。<br>
`Item`クラスブロックに、次のプログラムを追加してください。

```diff
   // アイテム
   internal class Item
   {
+    public ItemType Type; // 種類
+    public string Name;   // 名前
+    public int Value;     // 効果値(武器なら攻撃力、鎧と盾なら守備力など)
+    public int Price;     // 販売価格
+
+    // コンストラクタ
+    public Item(ItemType type, string name, int value, int price)
+    {
+      Type = type;
+      Name = name;
+      Value = value;
+      Price = price;
+    } // コンストラクタブロックの終わり
   } // Item 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

続いて、アイテムの一覧を作ります。コンストラクタブロックの下に、次のプログラムを追加してください。

```diff
       Value = value;
       Price = price;
     } // コンストラクタブロックの終わり
+
+    // アイテム一覧
+    public static readonly Item[] List =
+    {
+      new(ItemType.Weapon, "棍棒", 2, 30),
+      new(ItemType.Weapon, "短剣", 4, 80),
+      new(ItemType.Weapon, "長剣", 10, 1000),
+
+      new(ItemType.Armor, "革の鎧", 2, 80),
+      new(ItemType.Armor, "鎖の鎧", 4, 500),
+
+      new(ItemType.Shield, "小型の盾", 1, 40),
+      new(ItemType.Shield, "木の盾", 2, 100),
+    };
   } // Item 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

それから、勇者クラスにアイテムリストを追加しておきます。<br>
アイテムリストがないと、購入したアイテムを管理できないからです。<br>
`Hero.cs`を開き、次のプログラムを追加してください。

```diff
     public int Experience = 0;   // 経験値
     public int Money = 100;      // 所持金
     public List<Magic> MagicList = new(); // 魔法リスト
+    public List<Item> ItemList = new();   // 道具リスト
   } // Hero 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

これで、アイテムを持ち運べるようになりました。

### 2.4 店(みせ)シーンを作る

今度は、アイテムを販売する「店シーン」を作りましょう。<br>
店シーンには、以下の３つの状態を作ります。

> 1. 商品選択状態: コマンドウィンドウで商品を選択
> 2. 購入確認状態: コマンドウィンドウで買う・買わないを選択し、結果によって分岐
>    * 買う場合(所持金が足りている): 所持金を減らし、商品をアイテムリストに追加してシーン終了へ
>    * 買う場合(所持金不足): 金額不足テキストを表示し、シーン終了へ
>    * 買わない場合: さよならテキストを表示し、シーン終了へ
> 3. 終了状態: 元のシーンに戻る

シーンクラスの名前は`ShopScene`(ショップ・シーン、「店のシーン」という意味)とします。<br>
商品選択状態は`ItemList`(アイテムリスト)、購入確認状態は`Choice`(チョイス、「選ぶ」という意味)、終了状態は`End`(エンド)という名前にします。

プロジェクトに`ShopScene.cs`という名前のファイルを追加してください。<br>
追加した`ShopScene.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // 店シーン
-  internal class ShopScene
+  internal class ShopScene : Scene
   {
-  }
-}
+    private TextWindow textWindow = null !;
+    private CommandWindow? itemWindow = null;
+    private CommandWindow? choiceWindow = null;
+    private Item[] itemList = null !; // 販売アイテムリスト
+
+    // 店シーンの状態
+    private enum State
+    {
+      ItemList, // 商品選択
+      Choice,   // 購入確認
+      End,      // シーン終了
+    }
+    private State state = State.ItemList;
+  } // ShopScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に、コンストラクタと初期化メソッドを書きます。<br>
`state`変数の宣言の下に、コンストラクタと`Init`メソッドを追加してください。

```diff
       Choice,   // 買う・買わないの選択
       End,      // シーン終了
     }
     private State state = State.ItemList;
+
+    // コンストラクタ
+    public ShopScene(Item[] list)
+    {
+      itemList = list;
+    } // コンストラクタブロックの終わり
+
+    // 店シーンを初期化する
+    public override void Init(Form1 form)
+    {
+      textWindow = new();
+      textWindow.SetText("いらっしゃい！@nいい商品が揃っているよ！");
+    } // Init メソッドブロックの終わり
   } // ShopScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

コンストラクタでは、パラメータで渡された商品リストを、後から使えるようにクラスの変数に保存します。<br>
`Init`メソッドでは、テキストウィンドウを作成し、最初のテキストを設定します。

続いて、状態を扱う`Update`メソッドを作ります。<br>
`Init`メソッドブロックの下に、次のプログラムを追加してください。

```diff
       textWindow = new();
       textWindow.SetText("いらっしゃい！@nいい商品が揃っているよ！");
     } // Init メソッドブロックの終わり
+
+    // 店シーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      // テキストが全て表示されるまで待つ
+      textWindow.Update(form, deltaTime);
+      if (textWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      itemWindow?.Update(form, deltaTime);
+      choiceWindow?.Update(form, deltaTime);
+
+      // 状態に応じて処理を変える
+      if (state == State.ItemList)
+      {
+        // 商品選択
+      }
+      else if (state == State.Choice)
+      {
+        // 購入確認
+      }
+      else
+      {
+        // シーン終了
+        form.PopScene(); // 元のシーンに戻る
+      }
+    } // Update メソッドブロックの終わり
   } // ShopScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

「商品選択」状態では、まず商品選択ウィンドウを開き、商品が選択されるのを待ちます。<br>
`State.ItemList`状態のifブロックに、次のプログラムを追加してください。

```diff
       // 状態に応じて処理を変える
       if (state == State.ItemList)
       {
         // 商品選択
+        // 商品ウィンドウが開いていなければ、商品ウィンドウを開く
+        if (itemWindow == null)
+        {
+          // アイテムリストから商品名のテーブルを作成
+          string[,] table = new string[itemList.Length, 1];
+          for (int a = 0; a < itemList.Length; a++)
+          {
+            table[a, 0] = itemList[a].Name + "  " + itemList[a].Price;
+          }
+          itemWindow = new(200, 100, 300, table); // 商品選択ウインドウを作成
+          itemWindow.CanCancel = true; // BSキーでキャンセル可能にする
+        }
+
+        // 商品が選ばれるのを待つ
+        if (itemWindow.IsFinished == false)
+        {
+          return;
+        }
+
+        textWindow.SetText(itemList[itemWindow.Index].Name + "を買うかい？@f");
+        state = State.Choice; // 購入確認
       }
       else if (state == State.Choice)
       {
```

次に「購入確認」状態を書きます。<br>
商品選択と同様に、まず購入確認ウィンドウを開いて、購入確認が終わるのを待ちます。<br>
State.Choice`のelse ifブロックに、次のプログラムを追加してください。

```diff
       else if (state == State.Choice)
       {
         // 購入確認
+        // 購入確認ウィンドウが開いていなければ、購入確認ウィンドウを開く
+        if (choiceWindow == null)
+        {
+          choiceWindow = new(200, 400, 200, new string[,] { { "買う" }, { "やめておく" } });
+        }
+
+        // 購入確認が終わるのを待つ
+        if (!choiceWindow.IsFinished)
+        {
+          return;
+        }
+        int index = choiceWindow.Index; // 選択結果を取得
+        choiceWindow = null; // 購入確認ウィンドウを削除
       }
       else
       {
         // シーン終了
```

購入確認が終わったら、if文で結果を調べて処理を分けます。<br>
選択された番号が`0`、つまり「買う」の場合、勇者の所持金が足りていれば、商品をアイテムリストに追加します。<br>
所持金が足りなければ、「お金が足りない」という文章を表示します。<br>
購入確認ウィンドウを削除するプログラムの下に、次のプログラムを追加してください。

```diff
           return;
         }
         int index = choiceWindow.Index; // 選択結果を取得
         choiceWindow = null; // 購入確認ウィンドウを削除
+
+        // 「買う」が選択された場合
+        if (index == 0)
+        {
+          Item item = itemList[itemWindow.Index];
+          if (form.Hero.Money > item.Price)
+          {
+            // 所持金が足りていれば、商品をアイテムリストに追加してシーン終了に進む
+            // 所持金不足ならシーン終了に進む
+            form.Hero.Money -= item.Price;
+            form.Hero.ItemList.Add(item);
+            textWindow.SetText("毎度あり！");
+            state = State.End; // シーン終了に進む
+          }
+          else
+          {
+            textWindow.SetText("お金が足りないようだね");
+            state = State.End; // シーン終了に進む
+          }
+        }
+        // 「やめておく」が選択された場合
+        else
+        {
+          textWindow.SetText("また来てくれよな");
+          state = State.End; // シーン終了に進む
+        }
       }
       else
       {
         // シーン終了
```

続いて、店シーンを描く`Draw`メソッドを作ります。`Draw`メソッドは、全てのウィンドウを描くだけです。<br>
`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
         form.PopScene(); // 元のシーンに戻る
       }
     } // Update メソッドブロックの終わり
+
+    // 店シーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+      textWindow.Draw(form, g);
+      itemWindow?.Draw(form, g);
+      choiceWindow?.Draw(form, g);
+    } // Draw メソッドブロックの終わり
   } // ShopScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

### 2.5 スクリプトに店命令を追加する

「店(みせ)シーンを実行するスクリプト命令」を作りましょう。店命令は、以下のようになります。

&emsp;**@shop 商品名1 商品名2 ...;**

つまり`@shop`に続けて、必要なだけ商品名を並べる構造です。<br>
`ScriptRunner.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
           else if (command[0] == "inn")
           {
             int price = int.Parse(command[1]);
             form.PushScene(new InnScene(price));
           }
+          // @shop 商品名1 商品名2 ...;
+          else if (command[0] == "shop")
+          {
+            // 商品名を Item クラスに変換
+            List<Item> itemList = new();
+            for (int a = 1; a < command.Length; a++)
+            {
+              // Array.Find メソッドで Item.List から「商品名が一致する道具」を見つける
+              Item? item = Array.Find(Item.List, (e) => { return e.Name == command[a]; });
+              if (item != null)
+              {
+                itemList.Add(item); // 見つかったのでリストに追加
+              }
+            }
+            form.PushScene(new ShopScene(itemList.ToArray()));
+          }
         } // コマンドを処理するifブロックの終わり
       } // スクリプトを解析するforブロックの終わり
```

`ShopScene`コンストラクタのパラメータは「`Item`の配列」です。<br>
そのため、「商品名」を`Item.List`から探して、見つかった場合だけリストに追加します。<br>
配列から「特定の条件を満たす要素を探す」には、`Array.Find`(アレイ・ファインド、「配列から見つける」という意味)メソッドを使います。

&emsp;**Array.Find(配列, 条件);**

次に、スクリプトに店命令を追加します。<br>
`town_00.csv`を開き、スクリプトを次のように変更してください。

```diff
 1,12,none,TestNpc4,contact,2
 15,5,oldman,Innkeeper,talk,3
 endnpc
 script
-0,"こんにちは。"
+0,@shop 棍棒 短剣 革の鎧 小型の盾 木の盾;
 1,"いらっしゃいませ。"
 2,@map overworld_small.csv 30 30;
 3,@inn 8;
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
街の左上の建物にいる男性に話しかけたとき、店シーンが起動したら成功です。


### 2.6 武器、防具を装備する

購入した武器や防具を装備するために「メニューシーン」を作りましょう。<br>
シーンを作る前に、勇者に武器、鎧、盾の装備欄を追加します。<br>
`Hero.cs`を開き、次のプログラムを追加してください。

```diff
     public int Money = 100;      // 所持金
     public List<Magic> MagicList = new(); // 魔法リスト
     public List<Item> ItemList = new(); // 道具リスト
+    public Item? Weapon; // 武器
+    public Item? Armor;  // 鎧
+    public Item? Shield; // 盾
   } // Hero 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

それではシーンを作りましょう。シーン名は`MenuScene`(メニュー・シーン)とします。<br>
プロジェクトに`MenuScene.cs`というファイルを追加してください。<br>
追加した`MenuScene.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // メニューシーン
-  internal class MenuScene
+  internal class MenuScene : Scene
   {
-  }
-}
+    private CommandWindow menuWindow = null !;
+    private StatusWindow statusWindow = null !;
+    private CommandWindow? itemWindow;
+    private TextWindow? textWindow;
+
+    // メニューシーンの状態
+    private enum State
+    {
+      MainMenu,      // メインメニュー
+      EquipmentList, // 装備品の選択
+    }
+    private State state = State.MainMenu;
+  } // MenuScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

メニューシーンのテキストウィンドウは必要なときだけ表示したいので、`?`を付けています。<br>
状態は`MainMenu`(メインメニュー)と`EquipmentList`(イクイップメント・リスト、「装備のリスト」という意味)の２つです。

次に、`Init`メソッドを書きます。`Init`メソッドではメインメニューを作成します。<br>
`state`変数の定義の下に、次のプログラムを追加してください。

```diff
       EquipmentList, // 装備品の選択
     }
     private State state = State.MainMenu;
+
+    // メニューシーンを初期化する
+    public override void Init(Form1 form)
+    {
+      // メインメニューとステータスウィンドウを作成
+      menuWindow = new(450, 100, 200, new string[,] { { "道具", "魔法" }, { "装備", "セーブ" } });
+      menuWindow.CanCancel = true; // BSキーでキャンセル可能にする
+      statusWindow = new();
+    } // Init メソッドブロックの終わり
   } // MenuScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

メインメニューには４つのコマンドを書いていますが、今回作成するのは「装備」だけです。<br>
続いて、シーンを更新する`Update`メソッドを書きます。<br>
`Init`メソッドブロックの下に、次のプログラムを追加してください。

```diff
+    // メニューシーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      // テキストウィンドウが表示されている場合、テキストの表示完了を待つ
+      if (textWindow != null)
+      {
+        textWindow.Update(form, deltaTime);
+        if (textWindow.IsFinished == false)
+        {
+          return;
+        }
+        textWindow = null; // テキストウィンドウを削除
+        menuWindow.IsFinished = false; // メインメニューを再開
+      }
+
+      menuWindow.Update(form, deltaTime);
+      itemWindow?.Update(form, deltaTime);
+
+      // 状態に応じて処理を変える
+      if (state == State.MainMenu)
+      {
+        // メインメニュー
+      }
+      else if (state == State.EquipmentList)
+      {
+        // 装備選択
+      }
+    } // Update メソッドブロックの終わり
   } // MenuScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

テキストウィンドウは`null`の場合があるので、if文を使って`null`ではない場合だけ表示完了を待ちます。

メインメニュー状態では、キャンセルされたらシーンを終了します。<br>
キャンセルされなかったら、選ばれたコマンド番号に応じて処理を変えます。<br>
今回は「装備」が選ばれた場合だけ書きます。<br>
`State.MainMenu`状態のifブロックに、次のプログラムを追加してください。

```diff
       if (state == State.MainMenu)
       {
         // メインメニュー
+        // メインメニューが選択されるのを待つ
+        if (menuWindow.IsFinished)
+        {
+          // メインメニューがキャンセルされた
+          if (menuWindow.Index < 0)
+          {
+            form.PopScene(); // 元のシーンに戻る
+          }
+          // 「装備」が選択された
+          else if (menuWindow.Index == 2)
+          {
+            if (form.Hero.ItemList.Count == 0)
+            {
+              textWindow = new();
+              textWindow.SetText("装備できる道具を持っていない");
+              return;
+            }
+
+            // Itemクラスの名前をテーブルにする
+            string[,] table = new string[form.Hero.ItemList.Count, 1];
+            for (int a = 0; a < form.Hero.ItemList.Count; a++)
+            {
+              table[a, 0] = form.Hero.ItemList[a].Name;
+            }
+
+            // 装備選択ウィンドウを開く
+            itemWindow = new(450, 300, 200, table);
+            itemWindow.CanCancel = true; // BSキーでキャンセル可能にする
+            state = State.EquipmentList; // 装備品の選択に進む
+            return;
+          }
+          menuWindow.IsFinished = false; // メインメニューを再開
+        }
       }
       else if (state == State.EquipmentList)
```

「装備品の選択」状態では、選ばれた装備の種類を調べて、適切な変数に設定します。<br>
`State.EquipmentList`状態のifブロックに、次のプログラムを追加してください。

```diff
       else if (state == State.EquipmentList)
       {
         // 装備品の選択
+        // 装備が選択されるのを待つ
+        if (itemWindow.IsFinished)
+        {
+          int index = itemWindow.Index;
+          itemWindow = null; // 装備選択ウィンドウを削除
+
+          // キャンセルされた場合はメインメニューに戻る
+          if (index < 0)
+          {
+            menuWindow.IsFinished = false; // メインメニューを再開
+            state = State.MainMenu; // メインメニューに戻る
+            return;
+          }
+
+          // 道具の種類によって装備先を切り替える
+          Item item = form.Hero.ItemList[index];
+          if (item.Type == ItemType.Weapon)
+          {
+            form.Hero.Weapon = item;
+          }
+          if (item.Type == ItemType.Armor)
+          {
+            form.Hero.Armor = item;
+          }
+          if (item.Type == ItemType.Shield)
+          {
+            form.Hero.Shield = item;
+          }
+
+          // テキストウィンドウを開き、装備したことをテキストウィンドウに表示
+          textWindow = new();
+          textWindow.SetText(item.Name + "を装備した");
+          state = State.MainMenu; // メインメニューに戻る
+        }
       }
     } // Update メソッドブロックの終わり
   } // MenuScene 型ブロックの終わり
```

最後に、メニューシーンを描く`Draw`メソッドを書きます。<br>
`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
           state = State.MainMenu; // メインメニューに戻る
         }
       }
     } // Update メソッドブロックの終わり
+
+    // メニューシーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+      // ウィンドウを描く
+      menuWindow.Draw(form, g);
+      statusWindow.Draw(form, g);
+      itemWindow?.Draw(form, g);
+      textWindow?.Draw(form, g);
+    } // Draw メソッドブロックの終わり
   } // MenuScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

それでは、メニューシーンを呼び出しましょう。<br>
`MapScene.cs`を開き、`Update`メソッドに次のプログラムを追加してください。

```diff
       // 勇者キャラを更新
       form.HeroChara.Update(deltaTime);
+
+      // メニューを開く
+      if (form.GetKeyDown(Form1.vkBack))
+      {
+        form.PushScene(new MenuScene());
+        return;
+      }
+
       // キャラクターを動かす
       float moveY = 0.0f; // Y方向の移動
       float moveX = 0.0f; // X方向の移動
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
マップシーンで`backspace`キーを押すと、メニューが表示されたら成功です。














