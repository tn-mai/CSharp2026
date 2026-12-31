[C#言語2026 第20回]

# ロールプレイングゲームの戦闘を作る

## キーポイント

* リストに前のシーンを残しておくと、簡単に前のシーンに戻れる
* 戦闘中だけ必要なデータは、戦闘専用のクラスに分ける
* シーン内部の「進行状態」は、`enum`で表現するとよい
* `変数名?.メソッド名()`のように書くと、「変数が`null`ではない場合だけメソッドを実行」できる

&emsp;1回目: シーン管理システム、タイトル表示、マップ表示、マップ読み込み<br>
&emsp;2回目: 進入禁止タイル、NPC表示、テキストウィンドウ、会話スクリプト、マップ遷移命令<br>
&emsp;**今回: 戦闘、コマンドウィンドウ、魔法、道具**<br>
&emsp;4回目: 所持金判定命令、所持金増減命令、回復命令、ショップ命令、武器と防具、メニューウィンドウ<br>
&emsp;5回目: レベルアップ、ステータス表示、フラグ制御、セーブとロード、NPC移動命令、タイル命令、敵遭遇命令

## 1 戦闘シーンを作る

### 1.1 別のシーンを実行し、元のシーンに戻る機能を作る

ロールプレイングゲームといえば、マップ以外に「戦闘シーン」も必要でしょう。<br>
戦闘シーンは、マップシーンの上に表示します。そして、戦闘が終わったらマップシーンに戻ります。<br>
そのために、以下のメソッドを作ります。

* 「一時的に別のシーンを実行する」メソッド。<br>名前は`PushScene`(プッシュ・シーン、「シーンを押し込む」という意味)とする。
* 「元のシーンに戻る」メソッド。<br>名前は`PopScene`(ポップ・シーン、「シーンを取り出す」という意味)とする。

<div style="page-break-after: always"></div>

`Form1`を開き、`ChangeScene`メソッドの下に、`PushScene`と`PopScene`を追加してください。

```diff
       sceneCommand = SceneCommand.Change;
       newScene = scene;
     } // ChangeScene メソッドブロックの終わり
+
+    // シーンを追加する
+    internal void PushScene(Scene scene)
+    {
+      sceneCommand = SceneCommand.Push;
+      newScene = scene;
+    } // PushScene メソッドブロックの終わり
+
+    // シーンを削除する
+    internal void PopScene()
+    {
+      sceneCommand = SceneCommand.Pop;
+      newScene = null;
+    } // PopScene メソッドブロックの終わり

     // key が押された瞬間なら true
     public bool GetKeyDown(int key)
```

作成したメソッドでは、シーンコマンドを設定します。実際のシーンの追加と削除は`Tick`メソッドで行います。<br>
`Tick`メソッドにある`Change`コマンド用if文の下に、以下の２つのelse if文を追加してください。

```diff
         sceneList.Add(newScene);          // 新しいシーンをシーンリストに追加
         sceneCommand = SceneCommand.None; // 「命令なし」に設定
         newScene = null;                  // 新しいシーンをnullに設定
       }
+      else if (sceneCommand == SceneCommand.Push)
+      {
+        sceneList.Last().Pause();         // 現在のシーンを一時停止
+        newScene.Init(this);              // 新しいシーンを初期化
+        sceneList.Add(newScene);          // 新しいシーンをシーンリストに追加
+        sceneCommand = SceneCommand.None; // 「命令なし」に設定
+        newScene = null;                  // 新しいシーンをnullに設定
+      }
+      else if (sceneCommand == SceneCommand.Pop)
+      {
+        sceneList.RemoveAt(sceneList.Count - 1); // 現在のシーンを削除
+        sceneList.Last().Resume();        // 前のシーンを再開
+        sceneCommand = SceneCommand.None; // 「命令なし」に設定
+        newScene = null;                  // 新しいシーンをnullに設定
+      }

       // キー状態を更新する
       for (int a = 1; a < 255; a++)
```

### 1.2 BattleSceneクラスを追加する

それでは、「戦闘シーン」を作りましょう。クラス名は`BattleScene`(バトル・シーン)とします。<br>
以下の手順にしたがって、`BattleScene.cs`を追加してください。

> 1. ソリューションエクスプローラーのプロジェクト名(今回の場合は`FantasyRPG`)を右クリック
> 2. 「追加」項目にマウスカーソルを合わせる
> 3. 「新しい項目」を左クリックし、「新しい項目の追加」ウィンドウを開く
> 4. ウィンドウ中央の空欄(`FileName.cs`となっている部分)を`BattleScene.cs`に書き換える
> 5. 「追加」ボタンをクリック

`BattleScene`クラスは`Scene`クラスを継承します。そして、３つのメソッドをオーバーライドします。<br>
まずは、モンスター画像とテキストウィンドウの変数を追加して、初期化しましょう。<br>
追加した`BattleScene.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Collections.Generic;
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
+using System.Drawing.Drawing2D;

 namespace FantasyRPG
 {
+  // 戦闘シーン
-  internal class Scene
+  internal class BattleScene : Scene
   {
-  }
-}
+    private Bitmap bmpMonster = null !; // モンスターの画像
+    private TextWindow textWindow = null !; // テキストウィンドウ
+
+    // 戦闘シーンを初期化する
+    public override void Init(Form1 form)
+    {
+      bmpMonster = new("assets/images/monster/slime.png");
+      textWindow = new();
+      textWindow.SetText("スライムがあらわれた！"); // 最初の文章を設定
+    } // Init メソッドブロックの終わり
+  } // BattleScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次に`Update`メソッドを作ります。とりあえず、テキスト表示が終了したら戦闘を終了させます。<br>
`Init`メソッドの下に、次のプログラムを追加してください。

```diff
       textWindow = new();
       textWindow.SetText("スライムがあらわれた！"); // 最初の文章を設定
     } // Init メソッドブロックの終わり
+
+    // 戦闘シーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      // テキストが全て表示されるまで待つ
+      textWindow.Update(form, deltaTime);
+      if (textWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      // 戦闘終了
+      form.PopScene(); // 元のシーンに戻る
+    } // Update メソッドブロックの終わり
   } // BattleScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

続いて、`Draw`メソッドを作ってモンスターとウィンドウを描きます。<br>
`Update`メソッドの下に、次のプログラムを追加してください。

```diff
       // 戦闘終了
       form.PopScene(); // 元のシーンに戻る
     } // Update メソッドブロックの終わり
+
+    // 戦闘シーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+      // モンスターの画像の中心が画面の中央に表示されるように座標を計算
+      int x = (Form1.RenderWidth - bmpMonster.Width) / 2;
+      int y = (Form1.RenderHeight - bmpMonster.Height) / 2;
+
+      // モンスターを描く
+      g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
+      g.DrawImage(bmpMonster, x, y, bmpMonster.Width, bmpMonster.Height);
+
+      // ウィンドウを描く
+      textWindow.Draw(form, g);
+    } // Draw メソッドブロックの終わり
   } // BattleScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

### 1.3 モンスターとの遭遇

作成した`BattleScene`クラスを、マップシーンから呼び出しましょう。<br>
今回は、「ランダムな距離を移動したら戦闘に入る」ようにします。<br>
そのために、「戦闘に入るまでの移動距離」をあらわす変数を追加します。

変数名は`EncounterDistance`(エンカウンター・ディスタンス、「遭遇する距離」という意味)とします。<br>
それから、乱数を使うので`Random`クラスの変数も追加しましょう。<br>
`Form1`を開き、勇者キャラクターとマップの変数定義の下に、次のプログラムを追加してください。

```diff
     public Font FontText = null !; // 文章用フォント

     internal Character HeroChara; // 勇者キャラクター
     internal Map Map;             // マップデータ
+    public int EncounterDistance = 200; // 次の遭遇までの距離
+    public Random Rand = new(); // 乱数

     private bool[] keyStateList = new bool[255];     // 押されているキーのリスト
     private bool[] keyDownStateList = new bool[255]; // 押された瞬間のキーのリスト
```

次に、`EncounterDistance`を減らして戦闘シーンを追加するプログラムを書きます。<br>
これは移動を担当する`MapScene`クラスで行います。

勇者が移動した場合に遭遇距離を減らし、遭遇距離が0以下になったら戦闘を開始します。<br>
`MapScene.cs`を開き、`Update`メソッドにある「勇者キャラをタイルの外に押し出すifブロック」の下に、次のプログラムを追加してください。

```diff
         // X座標を、衝突判定の右側が、現在のタイルの右端に接する位置に強制移動する
         form.HeroChara.X = MathF.Floor(form.HeroChara.X / 64) * 64 + 36;
       }
+
+      // 遭遇距離が 0 以下になったら戦闘開始
+      if (moveX != 0.0f || moveY != 0.0f)
+      {
+        form.EncounterDistance--; // 遭遇距離を減らす
+        if (form.EncounterDistance <= 0)
+        {
+          form.EncounterDistance = form.Rand.Next(200, 800); // 次の遭遇距離を設定
+          form.PushScene(new BattleScene());
+        }
+      } // 遭遇判定のifブロックの終わり

       // NPCを更新する
       for (int a = 0; a < form.Map.NpcList.Count; a++)
```

「次の遭遇距離」は、とりあえず`200`～`800`ドットの範囲でランダムに決めています。<br>
タイルは64x64ドットで表示されるので、およそ3～12.5タイル移動すると遭遇する計算になります。

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
しばらく移動するとモンスターが表示され、Enterキーで戦闘シーンを終了できたら成功です。

<div align="center"><img alt="" width="40%" src="images/20_battle_scene_0.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題01 次の遭遇距離を短くする】</strong>
戦闘の動作をチェックするには、次の遭遇距離の最大値<code>800</code>ドットは長過ぎるようです。
<code>400</code>ドットに減らしてください。
</pre>

### 1.4 モンスターのデータを作る

戦闘シーンを作るために、「モンスターのデータ」と「勇者のデータ」を準備します。<br>
体力や攻撃力といったデータがないと、勝敗やダメージの計算ができないからです。

モンスターには以下のデータを作ります。

* `Name`(ネーム): モンスターの名前
* `ImageFilename`(イメージ・ファイルネーム): モンスターの画像ファイル名
* `MaxHp`(ヒットポイント): 体力、ダメージを受けると減る、0以下になると死ぬ
* `MaxMp`(マジックポイント): 魔力、魔法を使うと減る
* `Attack`(アタック): 攻撃力、勇者に与えるダメージの基本値
* `Defense`(ディフェンス): 防御力、勇者から受けるダメージを軽減する
* `Agility`(アジリティ): 敏捷性、高いと攻撃の命中率、回避率が上がる

モンスターは何種類もあるので、「基本データ」だけのクラスと、「戦闘用データ」を持つクラスに分けます。

<div style="page-break-after: always"></div>

まず「基本データ」クラスを作りましょう。クラス名は`MonsterData`(モンスター・データ)とします。<br>
1.2節を参考に、プロジェクトに`MonsterData.cs`というファイルを追加してください。<br>
追加した`MonsterData.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // モンスターの基本データ
   internal class MonsterData
   {
-  }
-}
+    public string Name;  // 名前
+    public string ImageFilename; // 画像ファイル名
+    public int MaxHp;    // 最大体力
+    public int MaxMp;    // 最大魔力
+    public int Attack;   // 攻撃力
+    public int Defense;  // 防御力
+    public int Agility;  // 敏捷性
+  } // MonsterData 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

モンスターのパラメータは、コンストラクタで設定します。<br>
`MonsterData`クラスに、次のコンストラクタを追加してください。

```diff
     public int Attack;   // 攻撃力
     public int Defense;  // 防御力
     public int Agility;  // 敏捷性
+
+    // コンストラクタ
+    public MonsterData(string name, string filename,
+      int hp, int mp, int att, int def, int agi)
+    {
+      Name = name;
+      ImageFilename = filename;
+      MaxHp = hp;
+      MaxMp = mp;
+      Attack = att;
+      Defense = def;
+      Agility = agi;
+    } // コンストラクタブロックの終わり
   } // MonsterData 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

種類の違うモンスターは、配列によって管理します。`MonsterData`クラスに次のプログラムを追加してください。

```diff
     public int Attack;   // 攻撃力
     public int Defense;  // 防御力
     public int Agility;  // 敏捷性
+
+    // モンスターの基本データの配列
+    public static readonly MonsterData[] List =
+    {
+      new("スライム", "slime.png", 5, 0, 4, 3, 3),
+      new("バット", "bat.png", 8, 0, 7, 5, 5),
+      new("ゴブリン", "goblin.png", 12, 0, 9, 7, 5),
+    };

     // コンストラクタ
     public MonsterData(string name, string image,
```

次に、戦闘用のクラスを作ります。クラス名は`Monster`(モンスター)とします。<br>
1.2節を参考に、プロジェクトに`Monster.cs`というファイルを追加してください。<br>
追加した`Monster.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // 戦闘用のモンスターデータ
   internal class Monster
   {
-  }
-}
+    public MonsterData Data; // 基本データ
+    public Bitmap Bmp;       // モンスターの画像
+    public int Hp;           // 現在の体力
+    public int Mp;           // 現在の魔力
+
+    // コンストラクタ
+    public Monster(int monsterNumber)
+    {
+      Data = MonsterData.List[monsterNumber];
+      Bmp = new("assets/images/monster/" + Data.ImageFilename);
+      Hp = Data.MaxHp;
+      Mp = Data.MaxMp;
+    } // コンストラクタブロックの終わり
+  } // Monster 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

`Monster`クラスは、基本データに加えて、戦闘中だけ必要な現在HP、現在MP、画像の３つを持ちます。<br>
コンストラクタでは基本データを設定し、画像を読み込み、現在HPと現在MPを設定します。<br>
設定する基本データの種類は、パラメータ`monsterNumber`(モンスター・ナンバー)で指定します。

### 1.5 戦闘シーンにモンスターデータを追加する

戦闘シーンにモンスターの変数を追加しましょう。<br>
`BattleScene.cs`を開き、プログラムを次のように変更してください。

```diff
   // 戦闘シーン
   internal class BattleScene : Scene
   {
+    private Monster monster = null !; // モンスター
-    private Bitmap bmpMonster = null !; // モンスターの画像
     private TextWindow textWindow = null !;

     // 戦闘シーンを初期化する
     public override void Init(Form1 form)
     {
-      bmpMonster = new("assets/images/monster/slime.png");
+      monster = new(form.Rand.Next(MonsterData.List.Length));
       textWindow = new();
-      textWindow.SetText("スライムがあらわれた！"); // 最初の文章を設定
+      textWindow.SetText(monster.Data.Name + "があらわれた！"); // 最初の文章を設定
     } // Init メソッドブロックの終わり
```

次に`Draw`メソッドを、`monster`変数を使うように変更してください。

```diff
     // 戦闘シーンを描く
     public override void Draw(Form1 form, Graphics g)
     {
       // モンスターの画像の中心が画面の中央に表示されるように座標を計算
-      int x = (Form1.RenderWidth - bmpMonster.Width) / 2;
-      int y = (Form1.RenderHeight - bmpMonster.Height) / 2;
+      int x = (Form1.RenderWidth - monster.Bmp.Width) / 2;
+      int y = (Form1.RenderHeight - monster.Bmp.Height) / 2;

       // モンスターを描く
       g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
-      g.DrawImage(bmpMonster, x, y, bmpMonster.Width, bmpMonster.Height);
+      g.DrawImage(monster.Bmp, x, y, monster.Bmp.Width, monster.Bmp.Height);

       // ウィンドウを描く
       textWindow.Draw(form, g);
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
何度かモンスターと遭遇してみて、スライム以外のモンスターが出現したら成功です。

<div align="center"><img alt="" width="40%" src="images/20_battle_scene_1.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題02 モンスターデータを増やす】</strong>
<code>assets/iamges/monster</code>フォルダの画像を使って、３体のモンスターデータを追加しなさい。
モンスターリストが「弱い順」になるように、すぐ上のモンスターより少し強いパラメータを設定すること。
</pre>

### 1.6 勇者のデータを作る

モンスターに続いて、「勇者のデータ」を作りましょう。<br>
RPGのキャラクターの能力はゲームによって異なりますが、今回は以下のデータを作ります。

* `Name`(ネーム): キャラクターの名前
* `Hp`(ヒットポイント): 体力、ダメージを受けると減る、0以下になると死ぬ
* `Mp`(マジックポイント): 魔力、魔法を使うと減る
* `Strength`(ストレングス): 筋力、与えるダメージの基本値
* `Vitality`(バイタリティ): 耐久力、受けるダメージを軽減する
* `Intelligence`(インテリジェンス): 知力、高いと魔法の威力が上がる
* `Agility`(アジリティ): 敏捷性、高いと攻撃の命中率、回避率が上がる

勇者なので、クラス名は`Hero`(ヒーロー、「英雄」という意味)とします。<br>
1.2節を参考に、プロジェクトに`Hero.cs`というファイルを追加してください。<br>
追加した`Hero.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
 
 namespace FantasyRPG
 {
+  // 勇者のデータ
   internal class Hero
   {
-  }
-}
+    public string Name = "勇者"; // 名前
+    public int Hp = 15;          // 現在の体力
+    public int Mp = 3;           // 現在の魔力
+    public int MaxHp = 15;       // 最大体力
+    public int MaxMp = 3;        // 最大魔力
+    public int Strength = 6;     // ストレングス(筋力)
+    public int Vitality = 5;     // バイタリティ(耐久力)
+    public int Intelligence = 4; // インテリジェンス(知力)
+    public int Agility = 4;      // アジリティ(敏捷性)
+  } // Hero 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

勇者の場合、戦闘が終わっても「現在の数値」は維持しなくてはなりません。<br>
そのため、通常時と戦闘時の区別をせず、ひとつのクラスで管理します。<br>

勇者の変数はさまざまなシーンから参照され得るので、`Form1`クラスに作ります。<br>
変数名は、クラス名と同じ`Hero`(ヒーロー、「英雄」という意味)とします。<br>
`Form1`を開き、次のプログラムを追加してください。

```diff
     public Font FontText = null !; // 文章用フォント

+    internal Hero Hero = new();   // 勇者のデータ
     internal Character HeroChara; // 勇者キャラクター
     internal Map Map;             // マップデータ
     public int EncounterDistance = 200; // 次の遭遇までの距離
```

これで、モンスターと勇者のデータが揃いました。

### 1.7 進行状態をあらわす列挙型

ウィンドウアプリでは1/60秒ごとに「更新」と「描画」を繰り返します。<br>
そのため、コンソールアプリのように、「文章を出力したらその場で待つ」というプログラムは使えません。<br>
そこで、戦闘の進行状態をあらわす変数を用意して、状態ごとにプログラムを切り替えます。

最低限必要な戦闘の進行状態には、以下の種類が考えられます。

* 戦闘開始
* 勇者の行動(ターン)
* モンスターの行動(ターン)
* 戦闘終了

これらの状態を`enum`型であらわすことにします。名前は`State`(ステート、「状態」という意味)とします。<br>
ただし、「戦闘開始」状態は、戦闘シーンの初期化のときに完了するので定義しません。

<div style="page-break-after: always"></div>

`BattleScene.cs`を開き、`State`列挙型と、状態をあらわす変数を追加してください。

```diff
     private Monster monster = null !;
     private TextWindow textWindow = null !;
+
+    // 戦闘の進行状態
+    private enum State
+    {
+      HeroAction,    // 勇者の行動
+      MonsterAction, // モンスターの行動
+      End,           // 戦闘終了
+    }
+    private State state = State.HeroAction;

     // 戦闘シーンを初期化する
     public override void Init(Form1 form)
```

次に、if文を使って進行状態ごとにプログラムを分けます。`Update`メソッドに次のif else文を追加してください。

```diff
       if (textWindow.IsFinished == false)
       {
         return;
       }
+
+      // 進行状態に応じて処理を変える
+      if (state == State.HeroAction)
+      {
+        // 勇者の行動
+      }
+      else if (state == State.MonsterAction)
+      {
+        // モンスターの行動
+      }
+      else
+      {
         // 戦闘終了
         form.PopScene(); // 元のシーンに戻る
+      }
     } // Update メソッドブロックの終わり

     // 戦闘シーンを描く
     public override void Draw(Form1 form, Graphics g)
```

「元のシーンに戻る」プログラムは、そのまま戦闘終了状態で利用しています。

### 1.8 勇者の行動プログラムを描く

それでは、「勇者の行動」状態から作っていきます。<br>
勇者の行動のifブロックに、次のプログラムを追加してください。

```diff
       if (state == State.HeroAction)
       {
         // 勇者の行動
+        if (form.Hero.Hp <= 0)
+        {
+          textWindow.SetText(form.Hero.Name + "は死んでしまった");
+          state = State.End; // 戦闘終了
+          return;
+        }
+
+        // 与えるダメージは、勇者の筋力の0.5～1.5倍から、モンスターの防御力を引いた値
+        float ratio = form.Rand.NextSingle() + 0.5f;
+        int damage = (int)(form.Hero.Strength * ratio - monster.Data.Defense);
+        if (damage > 0)
+        {
+          monster.Hp -= damage;
+          textWindow.SetText(form.Hero.Name + "の攻撃！"
+            + monster.Data.Name + "に" + damage + "のダメージを与えた！");
+        }
+        else
+        {
+          textWindow.SetText(form.Hero.Name + "の攻撃！しかし"
+            + monster.Data.Name + "には効かなかった！");
+        }
+        state = State.MonsterAction; // モンスターのターンに進む
       }
       else if (state == State.MonsterAction)
```

勇者の行動プログラムでは、最初にif文によって生死判定を行っています。<br>
勇者のHPが0以下の場合、勇者は死んでいるので何もせず終了状態に進みます。

HPが残っている場合はモンスターを攻撃します。<br>
ダメージ計算式は仮のものです。とりあえず、以下の式で求めています。

&emsp;**ダメージ = 勇者の筋力 × 0.5～1.5 - モンスターの防御力**

ダメージの比率を求めるために、`Random`クラスの`NextSingle`(ネクスト・シングル)メソッドを使っています。<br>
`NextSingle`は0.0～1.0の範囲でランダムな浮動小数点型の値を返します。<br>
そこで、`NextSingle`の結果に0.5を足すことで、0.5～1.5の範囲を作っています。

<div style="page-break-after: always"></div>

### 1.9 モンスターの行動プログラムを書く

続いて、「モンスターの行動」状態を書きます。<br>
モンスターの行動のifブロックに、次のプログラムを追加してください。

```diff
       else if (state == State.MonsterAction)
       {
         // モンスターの行動
+        if (monster.Hp <= 0)
+        {
+          textWindow.SetText(monster.Data.Name + "をたおした！");
+          state = State.End; // 戦闘終了
+          return;
+        }
+
+        // 受けるダメージは、モンスターの攻撃力の0.5～1.5倍から、勇者の耐久力を引いた値
+        float ratio = form.Rand.NextSingle() + 0.5f;
+        int damage = (int)(monster.Data.Attack * ratio - form.Hero.Vitality);
+        if (damage > 0)
+        {
+          form.Hero.Hp -= damage;
+          textWindow.SetText(monster.Data.Name + "の攻撃！"
+            + form.Hero.Name + "は" + damage + "のダメージを受けた！");
+        }
+        state = State.HeroAction; // 勇者のターンに戻る
       }
       else
       {
         // 戦闘終了
         form.PopScene(); // 元のシーンに戻る
```

モンスターの行動プログラムでも、最初にif文によって生死判定を行っています。<br>
モンスターのHPが0以下の場合は異勇者の勝利です。何もせず終了状態に進みます。<br>
HPが残っている場合は勇者を攻撃します。ダメージ計算式は勇者と同じです。

プログラムが書けたら、`>FantasyRPG`ボタンをクリックしてアプリを実行してください。<br>
戦闘が始まるとテキストが連続的に表示され、最終的に戦闘が終了できたら成功です。

<div align="center"><img alt="" width="40%" src="images/20_battle_scene_2.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題03 モンスターがダメージを与えられない場合】</strong>
「モンスターのターン」に、「<code>damage</code>が<code>0</code>以下」の場合に、以下の文章を表示するelse句を
追加しなさい。

  monster.Data.Name + "の攻撃！しかし" + form.Hero.Name + "には効かなかった！"  
</pre>

### 1.10 勇者が倒れたらタイトルに戻す

勇者のHPが`0`以下になったら、タイトル画面に戻るようにしましょう。`MapScene.cs`を開き、<br>
`Update`メソッドにある「遭遇判定」のifブロックの下に、次のプログラムを追加してください。

```diff
         form.EncounterDistance = form.Rand.Next(200, 800); // 次の遭遇距離を設定
         form.PushScene(new BattleScene());
       }
     } // 遭遇判定のifブロックの終わり
+
+    // 勇者が死んでいたらタイトルに戻る
+    if (form.Hero.Hp <= 0)
+    {
+      form.ChangeScene(new TitleScene());
+      return;
+    }

     // NPCを更新する
     for (int a = 0; a < form.Map.NpcList.Count; a++)
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
勇者が死んでしまったあとに`Enter`キーを押して、タイトル画面に戻れたら成功です。

<div style="page-break-after: always"></div>

## 2 コマンド入力

### 2.1 コマンドウィンドウを作る

素手の勇者では、スライムに勝つのが精一杯です。<br>
「行動選択ウィンドウ」を作って、「敵から逃げる」など、攻撃以外の行動を選べるようにしましょう。<br>
選べる行動には以下の四種類を考えています。

&emsp;・戦う　&emsp;・魔法<br>
&emsp;・逃げる&emsp;・道具

これらの項目は縦横に並んだ表として表示します。そのため、項目データは **二次元配列** になります。<br>
また、選択中の項目をあらわす変数、選択カーソルを点滅させるタイマー変数が必要です。<br>
それ以外にも、ウィンドウの座標や、ひとつの項目の表示幅などの変数もあるべきでしょう。

それでは、行動選択ウィンドウを作りましょう。<br>
クラス名は`CommandWindow`(コマンド・ウィンドウ、「命令ウィンドウ」という意味)とします。<br>
1.5節を参考に、プロジェクトに`CommandWindow.cs`というファイルを追加してください。<br>
追加した`CommandWindow.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // コマンドウィンドウ
   internal class CommandWindow
   {
-  }
-}
+    public int X;     // ウィンドウ左上のX座標
+    public int Y;     // ウィンドウ左上のY座標
+    public int Width; // コマンドあたりの表示幅
+    public bool IsFinished = false;  // true=項目が選択された false=選択中
+    public string[,] Table = null !; // 表示するコマンドの表
+    public int Index = 0;            // 選択されているコマンドの番号
+    public float BlinkTimer = 0.0f;  // カーソルの点滅を制御するタイマー
+  } // CommandWindow 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

>`Blink`(ブリンク)は「点滅」という意味です。

コマンドウィンドウは、最初に項目を指定し、項目が選択された時点で処理完了とします。<br>
`CommandWindow`クラスにコンストラクタを追加してください。

```diff
     public string[,] Table = null !; // 表示するコマンドの表
     public int Index; // 選択されているコマンドの番号
     public float BlinkingTimer; // カーソルの点滅を制御するタイマー
+
+    // コンストラクタ
+    public CommandWindow(int x, int y, int width, string[,] table)
+    {
+      X = x;
+      Y = y;
+      Width = width;
+      Table = table;
+    } // コンストラクタブロックの終わり
   } // CommandWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

### 2.2 コマンドウィンドウの更新メソッドを作る

次に、以下の処理を行う「ウィンドウの更新メソッド」を作ります。

* カーソル点滅タイマーの更新
* 項目の決定
* キー入力を調べて選択項目の位置を変更

メソッド名は`Update`とし、以下の処理を行います。まずは、カーソル点滅タイマーを更新しましょう。<br>
点滅間隔は秒間２回くらいがちょうどよいので、0.5秒でタイマーをループさせます。<br>
コンストラクタブロックの下に、`Update`メソッドを追加してください。

```diff
+    // コマンドウィンドウの状態を更新する
+    public void Update(Form1 form, float deltaTime)
+    {
+      // 選択完了していたら何もしない
+      if (IsFinished)
+      {
+        return;
+      }
+
+      // カーソル点滅タイマーを更新(1秒に2回点滅)
+      BlinkTimer += deltaTime;
+      if (BlinkTimer >= 0.5f)
+      {
+        BlinkTimer -= 0.5f;
+      }
+    } // Update メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

次に「項目の決定」を作ります。これは、Enterキーが押されたら`IsFinished`を`true`にすればよいです。<br>
カーソル点滅タイマーを更新するプログラムの下に、次のプログラムを追加してください。

```diff
       if (BlinkTimer >= 0.5f)
       {
         BlinkTimer -= 0.5f;
       }
+
+      // Enterキーが押されたら選択完了にする
+      if (form.GetKeyDown(Form1.vkReturn))
+      {
+        BlinkTimer = 0.0f; // カーソルを表示状態にする
+        IsFinished = true; // 選択完了にする
+        return;
+      }
     } // Update メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
```

続いて「キー入力を調べて選択項目の位置を変更」を書きます。<br>
選択可能な範囲を超えないようにしたいので、まず表の大きさと選択カーソルの位置を調べます。<br>
項目を決定するプログラムの下に、次のプログラムを追加してください。

```diff
         BlinkTimer = 0.0f; // カーソルを表示状態にする
         IsFinished = true; // 選択完了にする
         return;
       }
+
+      // 表の大きさと選択カーソルの位置を計算
+      int tableHeight = Table.GetLength(0); // 表の高さ
+      int tableWidth = Table.GetLength(1);  // 表の幅
+      int cursorY = Index / tableWidth;     // カーソルの縦の位置
+      int cursorX = Index % tableWidth;     // カーソルの横の位置
     } // Update メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

<div style="page-break-after: always"></div>

それから、キー入力を調べてカーソルの位置を変更します。<br>
カーソルの縦と横の位置を計算するプログラムの下に、次のプログラムを追加してください。

```diff
       int tableWidth = Table.GetLength(1);  // 表の幅
       int cursorY = Index / tableWidth;     // カーソルの縦の位置
       int cursorX = Index % tableWidth;     // カーソルの横の位置
+
+      // カーソルの縦の位置を更新
+      if (form.GetKeyDown('W'))
+      {
+        cursorY = (cursorY- 1 + tableHeight) % tableHeight;
+      }
+      else if (form.GetKeyDown('S'))
+      {
+        cursorY = (cursorY + 1) % tableHeight;
+      }
+
+      // カーソルの横の位置を更新
+      if (form.GetKeyDown('A'))
+      {
+        cursorX = (cursorX - 1 + tableWidth) % tableWidth;
+      }
+      else if (form.GetKeyDown('D'))
+      {
+        cursorX = (cursorX + 1) % tableWidth;
+      }
     } // Update メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
```

カーソル位置を変えるときは、高さ、または幅で割ったあまりを計算します。<br>
これによって、カーソルを上下左右にループ移動させられます。

次に、「カーソルが移動した場合」は、 **移動先が分かるように** カーソルをすぐに表示します。<br>
カーソル位置を更新するプログラムの下に、次のプログラムを追加してください。

```diff
       else if (form.GetKeyDown('D'))
       {
         cursorX = (cursorX + 1) % tableWidth;
       }
+
+      // カーソル位置が変更されていたら、カーソルがすぐ表示されるように点滅タイマーを初期化
+      int newIndex = cursorY * tableWidth + cursorX;
+      if (Index != newIndex)
+      {
+        Index = newIndex;
+        BlinkTimer = 0.0f;
+      }
     } // Update メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
```

### 2.3 コマンドウィンドウを描くメソッドを作る

続いて、コマンドウィンドウを描くメソッドを作ります。名前は`Draw`(ドロー)とします。<br>
`Draw`メソッドでは、ウィンドウ、項目、カーソルの３つを描きます。<br>
まずウィンドウを描きましょう。`Update`メソッドブロックの下に、次のプログラムを追加してください。

```diff
         Index = newIndex;
         BlinkTimer = 0.0f;
       }
     } // Update メソッドブロックの終わり
+
+    // コマンドウィンドウを描く
+    public void Draw(Form1 form, Graphics g)
+    {
+      // ウィンドウを描く
+      int tableHeight = Table.GetLength(0); // 表の高さ
+      int tableWidth = Table.GetLength(1);  // 表の幅
+      Rectangle rect =
+        new(X, Y, Width * tableWidth, form.FontText.Height * tableHeight);
+      g.FillRectangle(new SolidBrush(Color.DarkBlue), rect);
+      g.DrawRectangle(new Pen(Color.LightBlue, 4), rect);
+    } // Draw メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

ここはテキストウィンドウとほぼ同じで、`FillRectangle`と`DrawRectangle`の２つのメソッド使います。

次に項目を描きます。項目は **二次元配列なので、縦と横の２重のfor文** で描きます。<br>
ウィンドウを各プログラムの下に、次のプログラムを追加してください。

```diff
         new(X, Y, Width * tableWidth, form.FontText.Height * tableHeight);
       g.FillRectangle(new SolidBrush(Color.DarkBlue), rect);
       g.DrawRectangle(new Pen(Color.White, 4), rect);
+
+      // 項目を描く
+      int cursorWidth = 40; // カーソル文字の幅
+      Point pt = new(X + cursorWidth, Y); // 最初の項目の位置(ウィンドウ左上)
+      for (int y = 0; y < tableHeight; y++)
+      {
+        for (int x = 0; x < tableWidth; x++)
+        {
+          TextRenderer.DrawText(g, Table[y, x], form.FontText, pt, Color.White);
+          pt.X += Width; // 表示位置を項目の幅だけ右に移動
+        }
+        pt.X = X + cursorWidth; // 表示位置左端に戻す
+        pt.Y += form.FontText.Height; // 表示位置を下の行に移動 
+      }
     } // Draw メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
```

最後に、カーソルを描きます。カーソルはタイマーが0.0～0.25秒の間だけ表示します。<br>
0.25～0.5秒の間は非表示になります。項目を描くプログラムの下に、次のプログラムを追加してください。

```diff
         pt.X = X + cursorWidth; // 表示位置左端に戻す
         pt.Y += form.FontText.Height; // 表示位置を下の行に移動 
       }
+
+      // 点滅タイマーが0.25秒未満ならカーソルを描く
+      if (BlinkTimer < 0.25f)
+      {
+        int cursorY = Index / tableWidth;
+        int cursorX = Index % tableWidth;
+        TextRenderer.DrawText(g, ">", form.FontText, new Point(X + Width * cursorX,
+          Y + form.FontText.Height * cursorY), Color.White);
+      }
     } // Draw メソッドブロックの終わり
   } // CommandWindow 型ブロックの終わり
```

### 2.4 コマンドウィンドウを使う

作成したコマンドウィンドウを、戦闘シーンに組み込みましょう。<br>
コマンドウィンドウ用の変数名は`commandWindow`(コマンド・ウィンドウ)とします。<br>
`BattleScene.cs`を開き、次のプログラムを追加してください。

```diff
   internal class BattleScene : Scene
   {
     private Monster monster = null !;
     private TextWindow textWindow = null !;
+    private CommandWindow? commandWindow;

     // 戦闘の進行状態
     private enum State
```

<div style="page-break-after: always"></div>

コマンドウィンドウは表示しない状態もあり得るため、型に`?`記号を付けて「ヌル許容型」にしています。<br>
次に、コマンドウィンドウを更新します。`Update`メソッドに、次のプログラムを追加してください。

```diff
       if (textWindow.IsFinished == false)
       {
         return;
       }
+
+      commandWindow?.Update(form, deltaTime);
+
       // 進行状態に応じて処理を変える
       if (state == State.HeroAction)
```

`commandWindow?.Update`の部分に出てくる`?`記号は **ヌル解決演算子** といいます。<br>
これは、演算子の左辺(上記の場合は`commandWindow`変数)が「`null`じゃない場合」に限り、<br>
右辺のメソッドを実行する機能です。左辺が`null`の場合、右辺は無視されます(何も実行されません)。

次に、コマンドウィンドウを表示し、選択結果に応じて勇者の行動を変更します。<br>
`HeroAction`状態のifブロックに、次のプログラムを追加してください。

```diff
           textWindow.SetText(form.Hero.Name + "は死んでしまった");
           state = State.End; // 戦闘終了
           return;
         }
+
+        // コマンド選択ウィンドウが開いていなければ、コマンド選択ウィンドウを開く
+        if (commandWindow == null)
+        {
+          string[,] mainCommand = {
+            { "戦う" , "魔法" },
+            { "逃げる", "道具" } };
+          commandWindow = new(224, 320, 160, mainCommand);
+        }
+
+        // コマンドが選択されるまで待つ
+        if (commandWindow.IsFinished == false)
+        {
+          return;
+        }
+        int commandIndex = commandWindow.Index; // 選択されたコマンド番号を取得
+        commandWindow = null; // コマンドウィンドウを削除
+
+        // 選ばれたコマンドごとに処理を分ける
+        if (commandIndex == 2)
+        {
+          // コマンド番号が2の場合は「逃げる」が選択された
+          textWindow.SetText(form.Hero.Name + "は逃げ出した！");
+          state = State.End; // 戦闘終了
+          return;
+        }
+
         // 与えるダメージは、勇者の筋力の0.5～1.5倍から、モンスターの防御力を引いた値
         float ratio = form.Rand.NextSingle() + 0.5f;
         int damage = (int)(form.Hero.Strength * ratio - monster.Data.Defense);
```

最後に、コマンドウィンドウを表示します。<br>
`Draw`メソッドに次のプログラムを追加してください。

```diff
       // ウィンドウを描く
       textWindow.Draw(form, g);
+      commandWindow?.Draw(form, g);
     } // Draw メソッドブロックの終わり
   } // BattleScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
戦闘開始時にコマンドウィンドウが表示され、「逃げる」を選んで戦闘が終了したら成功です。

<div align="center"><img alt="" width="40%" src="images/20_battle_scene_3.png" /></div>

### 2.5 魔法データを作る

続いて、魔法コマンドを使えるようにしましょう。これは以下の手順で行います。

> 1. 「魔法データ」クラスを作る
> 2. 魔法の「効果の種類」をあらわす列挙型を作る
> 3. 勇者クラスに「使える魔法のリスト」を追加する
> 4. 戦闘シーンに「魔法を使う」状態を追加する
> 5. 戦闘シーンに「魔法選択ウィンドウ」を表示する
> 6. 戦闘シーンに魔法を使う処理を追加する

まずは「魔法データ」をあらわす`MagicData`(マジック・データ)クラスを作ります。<br>
プロジェクトに`MagicData.cs`というファイルを追加してください。

追加した`MagicData.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // 効果の種類
+  public enum EffectType
+  {
+    None,    // 効果なし
+    Healing, // HP回復
+    Damage,  // 攻撃
+  }
+
+  // 魔法データ
   internal class MagicData
   {
-  }
-}
+    public string Name;     // 魔法名
+    public int Mp;          // 消費MP
+    public EffectType Type; // 効果の種類
+    public int Power;       // 効果量
+    public int Level;       // 習得レベル
+
+    // 魔法データのリスト
+    public static readonly MagicData[] List =
+    {
+      new("ヒール", 3, EffectType.Healing, 20, 3),
+      new("マジックアロー", 2, EffectType.Damage, 12, 4),
+    };
+
+    // コンストラクタ
+    public MagicData(string name, int mp, EffectType type, int power, int level)
+    {
+      Name = name;
+      Mp = mp;
+      Type = type;
+      Power = power;
+      Level = level;
+    } // コンストラクタブロックの終わり
   } // Magic 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

これで、「魔法データ」クラスは完成です。

<div style="page-break-after: always"></div>

### 2.6 使える魔法リストを作る

次に、勇者クラスに「使える魔法のリスト」を追加します。変数名は`MagicList`(マジック・リスト)とします。<br>
`Hero.cs`を開き、次のプログラムを追加してください。

```diff
     public int Vitality = 5;     // バイタリティ(耐久力)
     public int Intelligence = 4; // インテリジェンス(知力)
     public int Agility = 4;      // アジリティ(敏捷性)
+    public List<MagicData> MagicList = new(); // 魔法リスト
   } // Hero 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

とりあえず、魔法を２つ追加しましょう。`Form1`を開き、`Init`メソッドに次のプログラムを追加してください。

```diff
         { new(0,32,16,16), new(16,32,16,16), new(32,32,16,16), new(16,32,16,16) }, // 右
         { new(0,48,16,16), new(16,48,16,16), new(32,48,16,16), new(16,48,16,16) }, // 上
       };
       HeroChara = new(0, 0, animeRect, 6);
+      Hero.MagicList.Add(MagicData.List[0]);
+      Hero.MagicList.Add(MagicData.List[1]);

       ChangeScene(new TitleScene());
     } // Init メソッドブロックの終わり
```

### 2.7 魔法を使う状態と魔法選択ウィンドウ

次に、戦闘シーンに「魔法選択ウィンドウ」と「魔法を使用する状態」を追加します。<br>
魔法を使用する状態の名前は、`UseMagic`(ユーズ・マジック、「魔法を使う」という意味)とします。<br>
`BattleScene.cs`を開き、次のプログラムを追加してください。

```diff
     private Monster monster = null !;
     private TextWindow textWindow = null !;
     private CommandWindow? commandWindow;
+    private CommandWindow? magicWindow;

     // 戦闘の進行状態
     private enum State
     {
       HeroAction,    // 勇者の行動
+      UseMagic,      // 魔法を使う
       MonsterAction, // モンスターの行動
       End,           // 戦闘終了
     }
```

続いて、`Update`メソッドに、魔法選択ウィンドウの状態を更新するプログラムを追加してください。

```diff
       if (textWindow.IsFinished == false)
       {
         return;
       }
 
       commandWindow?.Update(form, deltaTime);
+      magicWindow?.Update(form, deltaTime);
 
       // 進行状態に応じて処理を変える
       if (state == State.HeroAction)
```

それから、`Draw`メソッドに、魔法選択ウィンドウを描くプログラムを追加してください。

```diff
       // ウィンドウを描く
       textWindow.Draw(form, g);
       commandWindow?.Draw(form, g);
+      magicWindow?.Draw(form, g);
     } // Draw メソッドブロックの終わり
   } // BattleScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

これで、魔法選択ウィンドウが使えるようになりました。

### 2.8 魔法選択ウィンドウを開く

それでは、魔法を使うプログラムを書きましょう。まず、状態を`UseMagic`にします。<br>
`HeroAction`状態のコマンド決定処理の下に、次のプログラムを追加してください。

```diff
       int commandIndex = commandWindow.Index; // 選択されたコマンド番号を取得
       commandWindow = null; // コマンドウィンドウを削除

       // 選ばれたコマンドごとに処理を分ける
+      if (commandIndex == 1)
+      {
+        // コマンド番号が1の場合は「魔法」が選択された
+        if (form.Hero.MagicList.Count == 0)
+        {
+          textWindow.SetText("魔法を覚えていない");
+          state = State.HeroAction; // コマンド選択に戻る
+        }
+        else
+        {
+          state = State.UseMagic; // 魔法使用状態
+        }
+        return;
+      }
-      if (commandIndex == 2)
+      else if (commandIndex == 2)
       {
         // コマンド番号が2の場合は「逃げる」が選択された
         textWindow.SetText(form.Hero.Name + "は逃げ出した！");
```

次に、`UseMagic`状態を書きます。<br>
`HeroAction`と`MonsterAction`の間に、次のプログラムを追加してください。

```diff
          textWindow.SetText(form.Hero.Name + "の攻撃！しかし"
            + monster.Data.Name + "には効かなかった！");
        }
        state = State.MonsterAction; // モンスターのターンに進む
     }
+    else if (state == State.UseMagic)
+    {
+      // 魔法選択ウィンドウが開いていなければ、魔法選択ウィンドウを開く
+      if (magicWindow == null)
+      {
+        // 「使える魔法リスト」を「コマンドウィンドウ用の二次元配列」に変換
+        string[,] magicList = new string[form.Hero.MagicList.Count, 1];
+        for (int a = 0; a < form.Hero.MagicList.Count; a++)
+        {
+          magicList[a, 0] = form.Hero.MagicList[a].Name;
+        }
+        magicWindow = new(224, 300, 320, magicList); // 魔法選択ウィンドウを作成
+      }
+
+      // 魔法が選択されるまで待つ
+      if (magicWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      state = State.MonsterAction; // モンスターのターンに進む
+    }
     else if (state == State.MonsterAction)
     {
       // モンスターの行動
```

続いて、選択された番号から魔法データを取得し、勇者のMPが足りているか調べます。<br>
「魔法選択完了待ち」のifブロックの下に、次のプログラムを追加してください。

```diff
       if (magicWindow.IsFinished == false)
       {
         return;
       }
+
+      MagicData magic = form.Hero.MagicList[magicWindow.Index]; // 選択された魔法を取得
+      magicWindow = null; // 魔法選択ウィンドウを削除
+
+      // 消費MPチェック
+      if (form.Hero.Mp < magic.Mp)
+      {
+        textWindow.SetText("MPが足りない");
+        state = State.HeroAction; // コマンド選択に戻る
+        return;
+      }
+      form.Hero.Mp -= magic.Mp; // 勇者のMPを減らす

       state = State.MonsterAction; // モンスターのターンに進む
     }
```

最後に、魔法を実行します。勇者のMPを減らすプログラムの下に、次のプログラムを追加してください。

```diff
         state = State.HeroAction; // コマンド選択に戻る
         return;
       }
       form.Hero.Mp -= magic.Mp; // 勇者のMPを減らす
+
+      // HP回復効果のある魔法が選択されたら、勇者のHPを回復する
+      if (magic.Type == EffectType.Healing)
+      {
+        int value = (int)(magic.Power * (form.Rand.NextSingle() * 0.5f + 0.75f));
+        value = Math.Min(value, form.Hero.MaxHp - form.Hero.Hp);
+        textWindow.SetText(
+          form.Hero.Name + "は" + magic.Name + "を唱えた！HPが" + value + "回復した！");
+        form.Hero.Hp += value; // 勇者のHPを増やす
+      }
+      // ダメージ効果のある魔法が選択されたら、モンスターのHPを減らす
+      else if (magic.Type == EffectType.Damage)
+      {
+        int value = (int)(magic.Power * (form.Rand.NextSingle() * 0.5f + 0.75f));
+        textWindow.SetText(form.Hero.Name + "は" + magic.Name + "を唱えた！" +
+          monster.Data.Name + "に" + value + "のダメージ！");
+        monster.Hp -= value; // モンスターのHPを減らす
+      }

       state = State.MonsterAction; // モンスターのターン
     }
```

魔法はMPを消費するので、効果が安定しないと使いにくいです。そこで、ランダムの影響を0.5倍にしています。<br>
プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
魔法コマンドを選ぶと魔法選択ウィンドウが表示され、選んだ魔法が使えたら成功です。

<div align="center"><img alt="" width="40%" src="images/20_magic_0.png" /></div>

<pre class="tnmai_assignment">
<strong>【課題04 魔法を増やす】</strong>
魔法データのリストに、以下の魔法を追加しなさい。
  - 名前=グレートヒール 消費MP=10 種類=Healing 効果量=70 習得レベル=15
  - 名前=ライトニング 消費MP=5 種類=Damage 効果量=60 習得レベル=17
</pre>

### 2.9 コマンドをキャンセルできるようにする

間違えて魔法コマンドを選んでしまうと、「コマンド選択」に戻れません。戻れないのは不便です。<br>
そこで、`CommandWindow`クラスに、 **バックスペースキーを押すとコマンド選択に戻る機能** を付けましょう。

まず、コマンドウィンドウにキャンセルの可否をあらわす`CanCancel`(キャン・キャンセル、「キャンセルできるか？」という意味)変数を追加します。
`CommandWindow.cs`を開き、次のプログラムを追加してください。

```diff
     public int Y;     // ウィンドウ左上のY座標
     public int Width; // コマンドあたりの表示幅
     public bool IsFinished = false;  // true=項目が選択された false=選択中
+    public bool CanCancel = false;   // true=キャンセルできる false=キャンセルできない
     public string[,] Table = null !; // 表示するコマンドの表
     public int Index = 0;            // 選択されているコマンドの番号
```

<div style="page-break-after: always"></div>

次に、キャンセル操作を追加します。<br>
`Update`メソッドにあるEnterキーを判定するifブロックの下に、次のプログラムを追加してください。

```diff
       BlinkTimer = 0.0f; // カーソルを表示状態にする
       IsFinished = true; // 選択完了にする
       return;
     }
+
+    // キャンセル可能なときバックスペースキーが押されたら、選択をキャンセルする
+    if (CanCancel && form.GetKeyDown(Form1.vkBack))
+    {
+      Index = -1; // キャンセルされたと分かるように、マイナスの値を代入
+      BlinkTimer = 0.25f; // カーソルを非表示にする
+      IsFinished = true;
+      return;
+    }
+
     // 表の大きさと選択カーソルの位置を計算
     int tableHeight = Table.GetLength(0); // 表の高さ
```

これでキャンセル操作が可能になりました。次に、魔法選択ウィンドウをキャンセル可能にします。<br>
`BattleScene.cs`を開き、`UseItem`状態を処理するプログラムに、次のプログラムを追加してください。

```diff
           magicList[a, 0] = form.Hero.MagicList[a].Name;
         }
         magicWindow = new(224, 300, 320, magicList); // 魔法選択ウィンドウを作成
+        magicWindow.CanCancel = true; // キャンセル可能にする
       }

       // 魔法が選択されるまで待つ
       if (magicWindow.IsFinished == false)
```

最後に、キャンセルされたらコマンド選択に戻るプログラムを書きます。<br>
`UseItem`状態を処理するプログラムに、次のプログラムを追加してください。

```diff
       // 魔法が選択されるまで待つ
       if (magicWindow.IsFinished == false)
       {
         return;
       }
+
+      // キャンセルされたらコマンド選択に戻る
+      if (magicWindow.Index < 0)
+      {
+        magicWindow = null; // 魔法選択ウィンドウを削除
+        state = State.HeroAction; // 勇者の行動状態に戻る 
+        return;
+      }

       MagicData magic = form.Hero.MagicList[magicWindow.Index]; // 選択された魔法を取得
       magicWindow = null; // 魔法選択ウィンドウを削除
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
魔法選択ウィンドウが表示されたとき、バックスペースキーでコマンド選択に戻れたら成功です。

### 2.10 アイテムデータを作る

魔法の次は、アイテムを使えるようにしましょう。手順は「魔法を使う」場合とほぼ同じです。

まずは「アイテムデータ」をあらわす`ItemData`(アイテム)クラスを作ります。<br>
プロジェクトに`ItemData.cs`というファイルを追加してください。<br>
追加した`ItemData.cs`を開き、プログラムを次のように変えてください。

```diff
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // アイテムデータ
   internal class ItemData
   {
-  }
-}
+    public string Name;     // アイテム名
+    public int Price;       // 価格
+    public EffectType Type; // 効果の種類
+    public int Power;       // 効果量
+
+    // アイテムデータのリスト
+    public static readonly ItemData[] List =
+    {
+      new("薬草", 10, EffectType.Healing, 30),
+      new("魔法の矢の巻物", 30, EffectType.Damage, 15),
+    };
+
+    // コンストラクタ
+    public ItemData(string name, int price, EffectType type, int power)
+    {
+      Name = name;
+      Price = price;
+      Type = type;
+      Power = power;
+    } // コンストラクタブロックの終わり
+  } // Item 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

<pre class="tnmai_assignment">
<strong>【課題05 所持アイテムのリストを作る】</strong>
2.6節を参考に、<code>Hero</code>クラスに「所持アイテムのリスト」を追加しなさい。
変数名は<code>ItemList</code>(アイテム・リスト)とすること。
</pre>

<pre class="tnmai_assignment">
<strong>【課題06 所持アイテムを追加する】</strong>
2.6節を参考に、<code>Form1</code>クラスの<code>Init</code>メソッドに、
「勇者のアイテムリストに0番と1番のアイテムを追加(<code>Add</code>)する」プログラムを追加しなさい。
</pre>

<pre class="tnmai_assignment">
<strong>【課題07 「アイテムを使う」列挙値を追加する】</strong>
2.7節を参考に、<code>BattleScene</code>クラスの<code>State</code>列挙型に、
<code>UseItem</code>(ユーズ・アイテム、「アイテムを使う」という意味)という値を追加しなさい。
</pre>

<pre class="tnmai_assignment">
<strong>【課題08 アイテムウィンドウを追加する】</strong>
2.7節を参考に、<code>BattleScene</code>クラスに、アイテムウィンドウ用の変数を追加しなさい。
クラスは<code>CommandWindow?</code>で、変数名は<code>itemWindow</code>(アイテム・ウィンドウ)とすること。
</pre>

<pre class="tnmai_assignment">
<strong>【課題09 アイテムウィンドウを追加する】</strong>
2.7節を参考に、<code>BattleScene</code>クラスに、アイテムウィンドウ用の変数を追加しなさい。
  - クラスは<code>CommandWindow?</code>で、変数名は<code>itemWindow</code>(アイテム・ウィンドウ)とすること。
  - <code>Update</code>メソッドに、<code>itemWindow</code>を更新するプログラムを追加すること。
  - <code>Draw</code>メソッドに、<code>itemWindow</code>を描くするプログラムを追加すること。
</pre>

<pre class="tnmai_assignment">
<strong>【課題10 「アイテムを使う」状態に切り替える】</strong>
2.8節を参考にして、<code>BattleScene</code>クラスの<code>Update</code>メソッドにある「逃げる」が選択されたelse if文の
下に、<code>commandIndex</code>が<code>3</code>の場合にアイテムウィンドウを開くプログラムを追加しなさい。
  - <code>form.Hero.ItemList.Count</code>が<code>0</code>の場合、「道具を持っていない」と表示しコマンド選択に戻す
  - <code>form.Hero.ItemList.Count</code>が<code>0</code>以外の場合、<code>state</code>を「アイテムを使う状態」にする
</pre>

<pre class="tnmai_assignment">
<strong>【課題11 「アイテムを使う」状態のプログラムを書く】</strong>
2.8節を参考にして、<code>BattleScene</code>クラスの<code>Update</code>メソッドにある「魔法を使う」状態のelse if文の
下に、<code>state</code>が<code>State.UseItem</code>の場合に、アイテムウィンドウを開くプログラムを追加しなさい。
  - <code>form.Hero.ItemList.Count</code>が<code>0</code>の場合、「道具を持っていない」と表示しコマンド選択に戻す
  - <code>form.Hero.ItemList.Count</code>が<code>0</code>以外の場合、<code>state</code>を「アイテムを使う状態」にする
</pre>

### 2.11 「アイテムを使う」状態を作る

次に、`UseItem`状態を処理するプログラムを書きます。<br>
`BattleScene.cs`を開き、`Update`メソッドにある`UseMagic`状態のelse if文と、
`MonsterAction`状態のelse if文の間に、次のプログラムを追加してください。

```diff
         monster.Hp -= value; // モンスターのHPを減らす
       }
 
       state = State.MonsterAction; // モンスターのターンに進む
     }
+    else if (state == State.UseItem)
+    {
+      // アイテム選択ウィンドウが開いていなければ、アイテム選択ウィンドウを開く
+      if (itemWindow == null)
+      {
+        // 「所持アイテムのリスト」を「コマンドウィンドウ用の二次元配列」に変換
+        string[,] itemList = new string[form.Hero.ItemList.Count, 1];
+        for (int a = 0; a < form.Hero.ItemList.Count; a++)
+        {
+          itemList[a, 0] = form.Hero.ItemList[a].Name;
+        }
+        itemWindow = new(224, 200, 320, itemList); // アイテム選択ウィンドウを作成
+      }
+
+      // アイテムが選択されるまで待つ
+      if (itemWindow.IsFinished == false)
+      {
+        return;
+      }
+
+      state = State.MonsterAction; // モンスターのターンに進む
+    }
     else if (state == State.MonsterAction)
```

次に、選択された番号から魔法データを取得し、勇者のMPが足りているか調べます。<br>
「魔法選択完了待ち」のifブロックの下に、次のプログラムを追加してください。

```diff
       // アイテムが選択されるまで待つ
       if (itemWindow.IsFinished == false)
       {
         return;
       }
+
+      ItemData item = form.Hero.ItemList[itemWindow.Index]; // 選択された魔法を取得
+      form.Hero.ItemList.RemoveAt(itemWindow.Index); // アイテムを削除する
+      itemWindow = null; // 魔法選択ウィンドウを削除

       state = State.MonsterAction; // モンスターのターンに進む
     }
```

最後に、魔法を実行します。勇者のMPを減らすプログラムの下に、次のプログラムを追加してください。

```diff
       ItemData item = form.Hero.ItemList[itemWindow.Index]; // 選択された魔法を取得
       form.Hero.ItemList.RemoveAt(itemWindow.Index); // アイテムを削除する
       itemWindow = null; // 魔法選択ウィンドウを削除
+
+      // HP回復効果のあるアイテムが選択されたら、勇者のHPを回復する
+      if (item.Type == EffectType.Healing)
+      {
+        int value = (int)(item.Power * (form.Rand.NextSingle() * 0.5f + 0.75f));
+        value = Math.Min(value, form.Hero.MaxHp - form.Hero.Hp);
+        textWindow.SetText(
+          form.Hero.Name + "は" + item.Name + "を使った！HPが" + value + "回復した！");
+        form.Hero.Hp += value; // 勇者のHPを増やす
+      }
+      // ダメージ効果のあるアイテムが選択されたら、モンスターのHPを減らす
+      else if (item.Type == EffectType.Damage)
+      {
+        int value = (int)(item.Power * (form.Rand.NextSingle() * 0.5f + 0.75f));
+        textWindow.SetText(form.Hero.Name + "は" + item.Name + "を使った！" +
+          monster.Data.Name + "に" + value + "のダメージ！");
+        monster.Hp -= value; // モンスターのHPを減らす
+      }

       state = State.MonsterAction; // モンスターのターン
     }
```

現在のアイテムは消耗品なので、魔法と同様にランダムの影響を減らして、効果を安定させています。<br>
プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
道具コマンドを選ぶとアイテム選択ウィンドウが表示され、選んだ道具が使えたら成功です。

<div align="center"><img alt="" width="40%" src="images/20_item_0.png" /></div>





