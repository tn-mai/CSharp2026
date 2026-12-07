[C#言語2026 第18回]

# ロールプレイングゲームのマップを作る

## キーポイント

* 「共通の性質を持つクラスの集まり」を表現するには、 **継承(けいしょう)** を使う
* 記号`++`は「インクリメント」といい、「変数に1を足す」ことをあらわす(`+= 1`と同じ意味)
* `enum`(イーナム)を使うと、 **事前に決められた状態しか設定できない** 変数を作れる<br>
* `CSV`(シーエスブイ)は **データをカンマと改行で区切る** ファイル形式
* ファイルの読み込みには、`StreamReader`(ストリーム・リーダー)クラスを使う

## 1 プロジェクトを作る

今回から5回かけて、簡単な2Dロールプレイングゲームを作ります。<br>
プレイヤーはマップを歩き回り、モンスターと戦ってレベルアップし、ラスボスの討伐を目指します。<br>
このゲームの制作を通じて、シーンシステム、フラグ管理、ファイル操作について学習します。<br>
各回では以下の要素を作成する予定です。

&emsp;**今回: シーン管理システム、タイトル表示、マップ表示、マップ読み込み**<br>
&emsp;2回目: NPC表示、テキストウィンドウ、会話スクリプト、マップ遷移命令<br>
&emsp;3回目: 戦闘、コマンドウィンドウ、魔法<br>
&emsp;4回目: 道具、所持金判定命令、所持金増減命令、回復命令、ショップ命令、武器と防具、メニューウィンドウ<br>
&emsp;5回目: レベルアップ、ステータス表示、フラグ制御、セーブとロード、アイテム命令、NPC移動命令、タイル命令、敵遭遇命令

<div style="page-break-after: always"></div>

### 1.1 Windowsフォームアプリを作成する

何をするにも、Visual Studioのプロジェクトがないと話が進みません。<br>
プロジェクト名は **FantasyRPG** (ファンタジー・アールピージー)とします。<br>
以下の手順にしたがって、新しいプロジェクトを作成してください。

> 1. Visual Studioを起動して「新しいプロジェクトの作成」をクリック
> 2. 「新しいプロジェクトの作成」画面になったら、右上の検索ボックスに「form」と入力
> 3. テンプレート一覧に`form`を含むテンプレートが表示されるので、<br>
>    C#の「Windowsフォームアプリ」を選択し、右下の「次へ」ボタンをクリック
> 4. 「プロジェクト名」を`FantasyRPG`(ファンタジー・アールピージー)に変更
> 5. 「場所」は「自分で作った他のプロジェクトのあるフォルダ」を選択
> 6. 「ソリューションとプロジェクトを同じディレクトリに配置する」にチェックを入れ、「次へ」をクリック
> 7. 「追加情報」は変更不要。何も変えずに、右下の「作成」ボタンをクリック

手順を終えると、プロジェクト用のファイルが作成された後、プロジェクトが開きます。<br>
フォームのデザイン画面が表示されたら、以下の手順でフォームの設定を変更してください。

> 1. フォーム内の白い部分を右クリック
> 2. 右クリックメニューが開くので、「プロパティ」項目をクリック<br>
>    Visual Studioの右側の「プロパティ・ウィンドウ」が表示されていることを確認
> 3. プロパティウィンドウをスクロールさせて「動作」欄の`DoubleBufferd`(ダブル・バッファード)を探す
> 4. `DoubleBufferd`項目をクリックし、`True`(トゥルー)を選択

設定を変更したら、Visual Sutidoの上部の`>FantasyRPG`ボタンをクリックし、アプリを実行してください。<br>
何もないウィンドウが表示されたら成功です。ウィンドウ右上の`X`ボタンでウィンドウを閉じてください。

### 1.2 ゲーム状態を扱うメソッドを作る

次に、`Form1.cs`に「初期化」、「更新」、「描画」を行うメソッドを作ります。<br>
以下の手順にしたがって「プログラム」のファイルを開いてください。

> 1. `Form1.cs`の左側にある`>`アイコンをクリックして、配下の項目を表示。
> 2. `Form1`とだけ書いてある項目をダブルクリック。

<div align="center"><img alt="Form1のプログラムファイルを開く" src="images/13_open_form_code_file.png" /></div>

`Form1`の「プログラム」を開くと、そこには`Form1`クラスの定義が書かれているはずです。<br>
とりあえず、後で使いそうな名前空間を`using`(ユージング)宣言し、画面サイズを設定しましょう。

```diff
+using System.Runtime.InteropServices;
+using System.Drawing.Drawing2D;
+
 namespace FantasyRPG
 {
+  // フォーム管理クラス
   public partial class Form1 : Form
   {
+    public const int RenderWidth = 1280; // 横のピクセル数
+    public const int RenderHeight = 720; // 縦のピクセル数
+
+    // コンストラクタ
     public Form1()
     {
       InitializeComponent();
+      ClientSize = new Size(RenderWidth, RenderHeight); // 画面サイズを設定
-    }
-  }
-}
+    } // コンストラクタブロックの終わり
+  } // Form1 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

`RenderWidth`(レンダー・ウィス、「描画する幅」という意味)と`RenderHeight`(レンダー・ハイト、「描画する高さ」という意味)は、ウィンドウの描画領域の大きさです。

画面サイズは1280x720ドットとします。これはハーフHDと呼ばれる16:9比率のサイズです。<br>
多くのディスプレイが採用している比率なので、画像を配置する感覚をつかむのに向いています。

続いて、この`Form1`クラスに、以下の3つのメソッドを追加します。

* **Init**(イニット、イニシャライズの略語): ゲーム状態を初期化するメソッド
* **Tick**(ティック、「時計の針が1つ進む」という意味): ゲーム状態を更新するメソッド
* **OnPaint**(オン・ペイント): 画面を描くメソッド

それでは、`Form1`クラスに、次のプログラムを追加してください。

```diff
       InitializeComponent();
       ClientSize = new Size(RenderWidth, RenderHeight); // 画面サイズを設定
     } // コンストラクタブロックの終わり
+
+    // ゲーム状態を初期化する
+    public void Init()
+    {
+    } // Init メソッドブロックの終わり
+
+    // ゲーム状態を更新する
+    public void Tick()
+    {
+    } // Tick メソッドブロックの終わり
+
+    // 画面を描く
+    protected override void OnPaint(PaintEventArgs e)
+    {
+    } // OnPaint メソッドブロックの終わり
   } // Form1 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

### 1.3 ゲームループを作る

次に、`Program.cs`にゲームループを作ります。<br>
まずは不要なコメントを消して、必要な名前空間とメソッドを追加しましょう。<br>
`Program.cs`を開き、プログラムを次のように変更してください。

```diff
+using System.Runtime.InteropServices; // DllImportを使えるようにする
+using System.Diagnostics; // Stopwatchを使えるようにする
+
 namespace FantasyRPG
 {
   internal static class Program
   {
+    // OSの「スリープ時間の精度を変える機能」を使えるようにする
+    [DllImport("winmm.dll")]
+    static extern uint timeBeginPeriod(uint uMilliseconds);
+
-    /// <summary>
-    ///  The main entry point for the application.
-    /// </summary>
     [STAThread]
     static void Main()
     {
-      // To customize application configuration such as set high DPI settings or default font,
-      // see https://aka.ms/applicationconfiguration.
+      timeBeginPeriod(1); // スリープの精度を1ミリ秒に設定
       ApplicationConfiguration.Initialize();
       Application.Run(new Form1());
-    }
-  }
-}
+    } // Main メソッドブロックの終わり
+  } // Program 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

<div style="page-break-after: always"></div>

それでは、ゲームループを作りましょう。<br>
`Progra.cs`にある`Main`メソッドを、次のように変更してください。

```diff
     static void Main()
     {
       timeBeginPeriod(1); // スリープの精度を1ミリ秒に設定
       ApplicationConfiguration.Initialize();
-      Application.Run(new Form1());
+
+      // フォームを作成して表示
+      Form1 form = new(); // フォームを作成
+      form.Init();        // ゲーム状態を初期化
+      form.Show();        // フォームを表示
+
+      // ゲームループ
+      Stopwatch stopwatch = new(); // 繰り返し時間の管理用のストップウオッチ
+      for ( ; form.IsDisposed == false; )
+      {
+        stopwatch.Restart(); // 時間計測を開始
+
+        form.Tick();            // ゲーム状態を更新
+        form.Refresh();         // ウィンドウの描き直しを指示
+        Application.DoEvents(); // ウィンドウのイベントを実行
+
+        stopwatch.Stop(); // 時間計測を終了
+
+        // 経過時間が1/60秒未満の場合、1/60秒が経過するまで待つ
+        if (stopwatch.ElapsedMilliseconds < 1000 / 60)
+        {
+          Thread.Sleep(1000 / 60 - (int)stopwatch.ElapsedMilliseconds);
+        }
+      } // ゲームループの終わり
     } // Main メソッドブロックの終わり
   } // Program 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

プログラムが書けたら、`>FantasyRPG`ボタンをクリックしてアプリを実行してください。<br>
何もないウィンドウが表示されたら成功です。ウィンドウ右上の`X`ボタンでウィンドウを閉じてください。

<div align="center"><img alt="" width="25%" src="images/13_form1_0.png" /></div>

### 1.4 アセットを追加する

ゲーム用の画像を追加しておきましょう。画像は以下のURLにあります。<br>
**Webブラウザ** のアドレスバーに以下のURLを入力し、ページを開いてください。

&emsp;`github.com/tn-mai/CSharp2026`

ページが開いたら、以下の手順で画像を含むZIPファイルをダウンロードしてください。

> 1. ファイル`FantasyRpgAssets.zip`をクリック
> 2. 右端にある「下矢印」アイコンをクリック
> 3. ダウンロード先を選択

<div align="center"><img alt="" width="55%" src="images/18_download_assets.png" /><br>
<img alt="" width="45%" src="images/13_download_assets_1.png" /></div>

<div style="page-break-after: always"></div>

ファイルをダウンロードしたら、以下の手順で`assets`フォルダのコピーを作成してください。

> 1. ダウンロードした`FantasyRpgAssets.zip`ファイルを開く
> 2. `assets`(アセッツ)というフォルダを選択
> 3. `Ctrl`キーを押しながら`C`キーを押して、`assets`フォルダをコピー
> 4. `FantasyRPG`プロジェクトのフォルダを開く
> 5. `Ctrl`キーを押しながら`V`キーを押して、`assets`フォルダを貼り付け

次に、コピーしたファイルを読み込めるようにします。以下の手順で「作業ディレクトリ」を設定してください。

> 1. Visual Studioウィンドウ最上部にある「デバッグ」項目をクリックして開く
> 2. デバッグメニューの一番下にある「ShootEmUpのデバッグ プロパティ」をクリック
> 3. 「作業ディレクトリ」項目に「 **$(ProjectDir)** 」と入力する
> 4. 「プロファイルの起動」ウィンドウ右上の`x`ボタンをクリックして、ウィンドウを閉じる

<div align="center"><img alt="" width="70%" src="images/13_set_working_directory.png" /></div>

<div style="page-break-after: always"></div>

## 2 シーン管理システム

### 2.1 シーンとクラスの継承

これまでに作成したプラットフォームゲームやシューティングゲームでは、「ゲーム状態」をあらわす変数を使って、ゲームの進行を管理していました。

ですが、RPGにはマップ画面、戦闘画面、会話画面、ショップ画面、ステータス表示画面など、多くの状態が存在します。また、それらは完全に切り替わるのではなく、マップ画面のうえで戦闘やショップ画面、会話画面などのサブ画面が実行されます、そして、サブ画面が終了すると、元の画面の処理が再開されます。
単純な「ゲーム状態」変数では、このような多層的な画面の管理は難しいです。

そこで、これらの画面を「シーン」というクラスで表現して、シーンごとに個別のゲーム状態を持たせる構成を取ります。
そして、複数のシーンを同時に実行できるように設計します。

RPGとして必要なシーンには、以下のものが挙げられるでしょう。

* タイトルシーン
* マップシーン
* 戦闘シーン
* ショップシーン
* メニューシーン
* ゲームオーバーシーン
* エンディングシーン

これらのシーンは、 **全て異なるクラス** になります。ですが、クラスが違っても **どれもシーンである** という点では共通しています。
このような、 **どれも X である** といえるクラスの集まりを表現するには、 **継承(けいしょう)** という仕組みを使います。

### 2.2 継承のやり方

**継承** を使うには、 **基底(きてい)クラス** と **派生(はせい)クラス** を作ります。

&emsp;**基底クラス: X とみなすために最低限必要な機能を定めたクラス**<br>
&emsp;**派生クラス: 基底クラスをベースに、固有の機能を追加したクラス**

継承を行うには、`:`(コロン)記号を使って以下のよう書きます。

```cs
class 基底クラス名
{
  (全ての派生クラスで共通の変数やメソッド書く)
}

class 派生クラス名 : 基底クラス名
{
  (派生クラスごとに固有の変数やメソッドを書く)
}
```

以下は、基底クラス`Scene`(シーン)と、派生クラス`TitleScne`(タイトルシーン)、`MapScene`(マップシーン)を作る例です。

```cs
class Scene
{
}

class TitleScene : Scene
{
}

class MapScene : Scene
{
}
```

### 2.3 派生クラスは「基底クラスの一種」になる

派生クラスは **基底クラスの一種** として扱えます。<br>
つまり、次のように書くことが可能です。

```cs
Scene s = new TitleScene();

List<Scene> sceneList = new();
sceneList.Add(new TitleScene());
sceneList.Add(new MapScene());
```

### 2.4 バーチャルメソッドとオーバーライドメソッド

基底クラスでは、 **派生クラスで定義してもらいたいメソッド** を指定できます。<br>
「定義してもらいたいメソッド」を作るには、メソッドに`virtual`(バーチャル)キーワードを付けます。<br>
そして、派生クラスのメソッドには`override`(オーバーライド)キーワードを付けます。

```cs
class Scene
{
  public virtual void Method() { Console.WriteLine("Sceneクラス"); }
}

class TitleScene : Scene
{
  public override void Method() { Console.WriteLine("TitleSceneクラス"); }
}
```

`virtual`キーワードの付いたメソッドを **仮想メソッド** といいます。<br>
「仮想メソッド」を派生クラスで再定義することを **オーバーライド** といいます。

`TitleScene`は`Scene`の派生クラスなので、次のように`Scene`クラスの変数に代入できます。

```cs
Scene a = new Scene();
Scene b = new TitleScene();

a.Method();
b.Method();
```

このとき、実行結果は次ようになります。

**実行結果**<br>
&emsp;Sceneクラス<br>
&emsp;TitleSceneクラス<br>

`a`も`b`も`Scene`クラスの変数ですが、`b`の実体は`TitleScene`クラスです。<br>
そのため、オーバーライドしたメソッドのほうが実行されます。

なお、メソッドをオーバーライドする再は、以下の部分を元の仮想メソッドと同じにする必要があります。<br>
ひとつでも元の仮想メソッドと違っていると、オーバーライドできません(エラーになります)。

* アクセス指定子
* 戻り型
* メソッド名
* パラメータ

### 2.5 タイトルシーンを作る

**継承** を使ってタイトルシーンを作ってみましょう。
タイトルシーンはシーンの一種です。そこで、まず「シーンクラス」を作ります。<br>
クラス名は`Scene`(シーン、「場面」という意味)とします。<br>
以下の手順にしたがって、`Scene.cs`を追加してください。

> 1. ソリューションエクスプローラーのプロジェクト名(今回の場合は`FantasyRPG`)を右クリック
> 2. 「追加」項目にマウスカーソルを合わせる
> 3. 「新しい項目」を左クリックし、「新しい項目の追加」ウィンドウを開く
> 4. ウィンドウ中央の空欄(`FileName.cs`となっている部分)を`Scene.cs`に書き換える
> 5. 「追加」ボタンをクリック

追加した`Scene.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // シーンの基底クラス
   internal class Scene
   {
-  }
-}
+    public bool IsPause = false; // true=一時停止中 false=実行中
+
+    // シーンを初期化する仮想メソッド
+    public virtual void Init(Form1 form) { }
+
+    // シーンを更新する仮想メソッド
+    public virtual void Update(Form1 form, float deltaTime) { }
+
+    // シーンを描く仮想メソッド
+    public virtual void Draw(Form1 form, Graphics g) { }
+
+    // シーンを一時停止する仮想メソッド
+    public virtual void Pause() { IsPause = true; }
+
+    // シーンを再開する仮想メソッド
+    public virtual void Resume() { IsPause = false; }
+  } // Scene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

ゲーム状態と同様に、シーンにも **初期化**、**更新**、**描画** のメソッドがあります。<br>
さらに、シーンを一時停止したり、再開させるためのメソッドが増えています。<br>
これらは、複数のシーンが同時に存在するとき、メインとなるシーン以外の更新を止めたり再開したりする場合に使います。

また、「ゲーム全体で使用する変数」は、`Form1`にまとめて書く予定です。<br>
シーンの各メソッドは、パラメータとして`Form1`クラスを受け取り、`form`変数を通じてゲームの変数を読み書きします。

基底クラスができたので、次はタイトル画面用の派生クラスを作りましょう。<br>
`Scene.cs`を追加したときの手順を参考に、プロジェクトに`TitleScene.cs`を追加してください。<br>
追加した`TitleScene.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
+using System.Drawing.Drawing2D;

 namespace FantasyRPG.Scene
 {
+  // タイトルシーン
-  internal class TitleScene
+  internal class TitleScene : Scene
   {
-  }
-}
+    // 画面表示用の変数
+    private Bitmap bmpBackground = null !; // 背景
+    private Bitmap bmpLogo = null !;       // タイトルロゴ
+
+    // タイトルシーンを初期化する
+    public override void Init(Form1 form)
+    {
+      bmpBackground = new("assets/images/title_back.png");
+      bmpLogo = new("assets/images/title_logo.png");
+    } // Init メソッドブロックの終わり
+
+    // タイトルシーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+      g.CompositingMode = CompositingMode.SourceCopy; // 高速化のため透過処理無効
+      g.DrawImage(bmpBackground, 0, 0, bmpBackground.Width * 4, bmpBackground.Height * 4);
+      g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
+      g.DrawImage(bmpLogo, 300, 100, bmpLogo.Width, bmpLogo.Height);
+    } // Draw メソッドブロックの終わり
+  } // TitleScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

クラス名`TitleScene`の後ろに`: Scene`を付けることで、「`Scene`クラスの派生クラス」になります。

### 2.6 シーンリストを作る

使えるシーンがひとつできたので、シーンを管理する仕組み(システム)を作りましょう。<br>
複数のシーンを同時に扱いたいので、配列か`List`クラスが使えそうです。<br>
ただし、同時に扱うシーンの数は状況次第なので、決められません。ということは、`List`クラスが良さそうです。

`Form1`を開き、シーンのリストを追加してください。

```diff
   public partial class Form1 : Form
   {
     public const int RenderWidth = 1280; // 横のピクセル数
     public const int RenderHeight = 720; // 縦のピクセル数
+
+    private List<Scene> sceneList = new(); // シーンのリスト
 
     // コンストラクタ
     public Form1()
```

次に、シーンリストに追加されたシーンを更新したり、描画するプログラムを追加します。<br>
`Tick`メソッドと`OnPaint`メソッドに、次のプログラムを追加してください。

```diff
     // ゲーム状態を更新する
     public void Tick()
     {
+      // シーンを更新する
+      float deltaTime = 1.0f / 60.0f;
+      for (int a = 0; a < sceneList.Count; a++)
+      {
+        sceneList[a].Update(this, deltaTime);
+      }
     } // Tick メソッドブロックの終わり

     // 画面を描く
     protected override void OnPaint(PaintEventArgs e)
     {
+      // 描く速度を上げるための設定
+      Graphics g = e.Graphics;
+      g.InterpolationMode = InterpolationMode.NearestNeighbor;
+      g.PixelOffsetMode = PixelOffsetMode.Half;
+
+      // シーンを描く
+      for (int a = 0; a < sceneList.Count; a++)
+      {
+        sceneList[a].Draw(this, g);
+      }
     } // OnPaint メソッドブロックの終わり
   } // Form1 型ブロックの終わり
```

ここのfor文で使っている記号`++`は、「インクリメント」といって、「変数に1を足す」演算子です。<br>
`+= 1`と同じ意味ですが、ちょっとだけ短く書けるのが利点です。<br>
また、「変数から1を引く」演算子もあり、こちらは`--`と書きます。名前は「デクリメント」です。<br>
今後は、1を足したり引いたりする場面では、`++`と`--`を使っていきます。

あとは、シーンリストにシーンを追加すれば、シーンが更新されて画面に表示されます。

### 2.7 シーン管理システムを作る

シーンの追加や削除は、いつでも自由にできるわけではありません。<br>
例えば、あるシーンの実行の途中で、いきなり別のシーンに切り替えたり、自分自身を削除してしまうと、適切にシーンを完了できなくなる可能性があります。

そこで、シーンの追加や削除は、`Form1`のメソッドを通じて指示する形式にします。<br>
そして、指示を受けた`Form1`クラスは、`Tick`メソッドの先頭でまとめてシーンの追加や削除を行います。

シーンの追加や削除に必要な指示は以下の３つです。

> * 現在のシーンを削除し、新しいシーンに切り替える
> * 現在のシーンを残したまま、新しいシーンを追加する
> * 現在のシーンを削除し、前のシーンに戻る

これらの指示を実現するために、`Form1`クラスに「現在受けている指示の種類」と「新しいシーン」をあらわす変数を追加します。

ところで、これまで「ゲーム状態」のような「状態をあらわす変数」には`int`型を使っていました。<br>
`int`型は扱いやすくて便利ですが、「意図した以外の数値が設定できてしまう」という危険があります。<br>
より安全に状態を扱うには、`enum`(イーナム)という機能を使います。

`enum`は「列挙型(れっきょがた)」と呼ばれる機能で、 **事前に決められた状態しか設定できない** という特徴があります。<br>
列挙型が取りうる状態を決めるには、`enum`キーワードを使って次のように書きます。

```cs
アクセス指定子 enum 列挙型名
{
  状態0の名前,
  状態1の名前,
  状態2の名前,
  ︙
}
```

そして、実際に列挙型を使うには、次のように書きます。

```cs
列挙型名 変数名 = 列挙型名.いずれかの状態名;
```

さて、今回作りたいのは「シーンを制御する指示」なので、列挙型名は`SceneCommand`(シーン・コマンド、「シーン命令」という意味)とします。
`SceneCommand`列挙型は、以下の4つの状態を取り得ます。

| 状態名 | 内容 |
|:---|:---|
| `None`(ノン) | 命令なし |
| `Change`(チェンジ) | 現在のシーンを削除し、新しいシーンに切り替える |
| `Push`(プッシュ) | 現在のシーンを残したまま、新しいシーンを追加する |
| `Pop`(ポップ) | 現在のシーンを削除し、前のシーンに戻る |

それでは、シーン命令の列挙型を追加しましょう。`Form1`に、次のプログラムを追加してください。

```diff
   public partial class Form1 : Form
   {
     public const int RenderWidth = 1280; // 横のピクセル数
     public const int RenderHeight = 720; // 縦のピクセル数
+
+    // シーン制御命令の一覧
+    private enum SceneCommand
+    {
+      None,   // 指示なし
+      Change, // 現在のシーンを削除し、新しいシーンに切り替える
+      Push,   // 現在のシーンを残したまま、新しいシーンを追加する
+      Pop,    // 現在のシーンを削除し、前のシーンに戻る
+    }
+    SceneCommand sceneCommand = SceneCommand.None; // シーン制御命令
     private List<Scene> sceneList = new(); // シーンのリスト
 
     // コンストラクタ
     public Form1()
```

それから、新しいシーンの変数も必要です。名前は`newScene`(ニュー・シーン、「新しいシーン」という意味)とします。<br>
`sceneCommand`変数の下に、次のプログラムを追加してください。

```diff
       Push,   // 現在のシーンを残したまま、新しいシーンを追加する
       Pop,    // 現在のシーンを削除し、前のシーンに戻る
     }
     SceneCommand sceneCommand = SceneCommand.None; // シーン制御命令
+    Scene? newScene = null; // 新しいシーン
     private List<Scene> sceneList = new(); // シーンのリスト
 
     // コンストラクタ
     public Form1()
```

`Pop`命令に「新しいシーン」は存在しないので、`newScene`は`null`にしたいです。<br>
そこで、型名に`?`を付けて「null(ヌル)許容型」にしています。

次に、`Change`命令を実行するプログラムを書きます。<br>
シーンの切り替えは以下の手順で行います。

> 1. 現在のシーンがあれば、現在のシーンをリストから削除
> 2. 新しいシーンを初期化(`Init`メソッドを実行)
> 3. 新しいシーンをリストに追加
> 4. `sceneCommand`変数を「命令なし」に設定

`Tick`メソッドの先頭に、次のプログラムを追加してください。

```diff
     // ゲーム状態を更新する
     public void Tick()
     {
+      // シーン制御命令を処理する
+      if (sceneCommand == SceneCommand.Change)
+      {
+        // 現在のシーンを削除
+        if (sceneList.Count > 0)
+        {
+          sceneList.RemoveAt(sceneList.Count - 1);
+        }
+
+        // 新しいシーンを初期化して、シーンリストに追加
+        newScene.Init(this);
+        sceneList.Add(newScene);
+
+        // 「命令なし」に設定
+        sceneCommand = SceneCommand.None;
+      }
+
       // シーンを更新する
       float deltaTime = 1.0f / 60.0f;
       for (int a = 0; a < sceneList.Count; a++)
```

それから、「シーンの切り替え」を指示するメソッドを作ります。<br>
メソッド名は`ChangeScene`(チェンジ・シーン、「シーンを変える」という意味)とします。<br>

`Fomr1`クラスに次のプログラムを追加してください。

```diff
       Pop,    // 現在のシーンを削除し、前のシーンに戻る
     }
     SceneCommand sceneCommand = SceneCommand.None; // シーン制御命令
     Scene? newScene = null; // 新しいシーン
+
+    // シーンを切り替える
+    internal void ChangeScene(Scene scene)
+    {
+      sceneCommand = SceneCommand.Change;
+      newScene = scene;
+    } // ChangeScene メソッドブロックの終わり

     // コンストラクタ
     public Form1()
```

`ChangeScene`のアクセス指定子は、`public`ではなく`internal`(インターナル)です。<br>
これは、 **メソッドのアクセス指定子は、パラメータのアクセス指定子よりゆるくできない** というルールがあるからです。<br>
`Scene`クラスのアクセス指定子は`internal`なので、`internal`より条件がゆるくなる`public`は指定できないのです。
なお、`Scene`クラスが`internal`なのは、C#のクラスはデフォルトで`internal`になるからです。

> **【publicとinternalの違い】**<br>
> `public`は「ソリューション全体で利用可能」、`internal`は「プロジェクト内で使用可能」という意味です。<br>
> 今回のように1ソリューション、1プロジェクトのアプリでは、`public`と`internal`は同じ意味になります。<br>
> つまり、どちらを使ってもあまり違いはありません。

### 2.8 最初のシーンを設定する

それでは、`ChangeScene`メソッドを使って最初のシーンを設定しましょう。<br>
`Form1`の`Init`メソッドに、次のプログラムを追加してください。

```diff
     // ゲーム状態を初期化する
     public void Init()
     {
+      ChangeScene(new TitleScene());
     } // Init メソッドブロックの終わり

     // ゲーム状態を更新する
     public void Tick()
```

これで、ゲームを起動すると、最初にタイトル画面が表示されるはずです。<br>
プログラムが書けたらVisual Studio上部にある`>FantasyRPG`をクリックして、アプリを実行してください。<br>
タイトル画面が表示されたら成功です。

<div align="center"><img alt="" width="40%" src="images/18_title_scene.png" /></div>

<div style="page-break-after: always"></div>

## 3 マップを表示する

### 3.1 マップシーンを作る

タイトルシーンの次は、マップを表示して移動できる「マップシーン」を作りましょう。<br>
シーンのクラス名は`MapScene`とします。2.5を参考に、プロジェクトに`MapScene.cs`ファイルを追加してください。

追加した`MapScene.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
+using System.Drawing.Drawing2D;

 namespace FantasyRPG
 {
+  // マップシーン
-  internal class MapScene
+  internal class MapScene : Scene
   {
-  }
-}
+    // 画像用変数
+    private Bitmap bmpTileBg = null !;  // 背景
+    private Bitmap bmpTileChr = null !; // キャラクター
+
+    // マップシーンを初期化する
+    public override void Init(Form1 form)
+    {
+      bmpTileBg = new Bitmap("assets/images/tile_map.png");
+      bmpTileChr = new Bitmap("assets/images/tile_character.png");
+    } // Init メソッドブロックの終わり
+
+    // マップシーンを描く
+    public override void Draw(Form1 form, Graphics g)
+    {
+    } // Draw メソッドブロックの終わり
+  } // MapScene 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

`tile_map.png`(タイル・マップ・ピーエヌジー)は、マップ用の画像ファイルです。<br>
`tile_character.png`(タイル・キャラクター・ピーエヌジー)はキャラクター用の画像ファイルです。

どちらの画像も、16x16ドット単位で地形やキャラクターが分割されています。<br>
このような形式の画像を **タイル画像** といいます。分割された個々の範囲を **タイル** といいます。

>**【タイル？】**<br>
> タイルは、「建築などで床や壁に貼り付けて使う、小さな長方形の板材」のことです。<br>
> ゲーム開発では「マップや背景を作るために、画像を小さな長方形に分割したもの」を指します。

それぞれのタイルには、左上を０番、その右が１番のように、 **仮想的な番号** が割り当てられます。<br>
画像の横幅は256ドットなので、右上のタイル番号は`(256 - 16) / 16`で15番になります。<br>
16番のタイルは、２列目左端のタイルです。２列目の右端のタイル番号は31です。

さて、2D RPGのマップは、ニ次元配列であらわされます。<br>
手作業で大きなマップを作るのは大変なので、とりあえず8x8の大きさで作りましょう。<br>
配列の名前は`tileMap`(タイル・マップ、「タイルの表」という意味)とします。

`MapScene`クラスに次のプログラムを追加してください。

```diff
   // マップシーン
   internal class MapScene : Scene
   {
+    // マップデータ
+    private int[,] tileMap =
+    {
+      {16,16,16, 2, 3, 3, 3, 3 },
+      {16,16, 2, 2, 2, 3, 3, 2 },
+      { 2, 2, 2, 2, 2, 2, 2, 2 },
+      { 2, 2, 2, 2, 2, 2, 1, 1 },
+      { 2, 2, 1,18, 1, 1, 1, 0 },
+      { 1, 1, 1, 4, 4, 2, 0, 0 },
+      { 2, 4, 4, 4, 4, 0, 0, 0 },
+      { 2, 2, 4, 4, 2, 0, 0, 0 },
+    };
+
     // 画像用変数
     private Bitmap bmpTileBg = null !;  // 背景
     private Bitmap bmpTileChr = null !; // キャラクター
```

配列の数値はタイル番号です。例えば`16`は２列目の左端のタイル番号なので「山」が表示されます。

それでは、マップデータを表示しましょう。<br>
`Draw`メソッドに次のプログラムを追加してください。

```diff
     // マップシーンを描く
     public override void Draw(Form1 form, Graphics g)
     {
+      // マップを描く
+      g.CompositingMode = CompositingMode.SourceCopy; // 高速化のため透過処理無効
+      int endY = tileMap.GetLength(0);
+      int endX = tileMap.GetLength(1);
+      for (int y = 0; y < endY; y++)
+      {
+        for (int x = 0; x < endX; x++)
+        {
+          int id = tileMap[y, x];
+          Rectangle destRect = new(x * 64, y * 64, 64, 64);
+          Rectangle srcRect = new((id % 16) * 16, (id / 16) * 16, 16, 16);
+          g.DrawImage(bmpTileBg, destRect, srcRect, GraphicsUnit.Pixel);
+        }
+      }
+      g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
     } // Draw メソッドブロックの終わり
   } // MapScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

このプログラムでは、16x16ドットのタイル画像を、64x64に引き伸ばして描いています。<br>
これで、小さなマップが表示されるはずです。マップシーンの動作を確認しましょう。<br>
`Form1`を開き、`Init`メソッドを次ように変更してください。

```diff
     // ゲーム状態を初期化する
     public void Init()
     {
-      ChangeScene(new TitleScene());
+      ChangeScene(new MapScene());
     } // Init メソッドブロックの終わり
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックしてアプリを実行してください。<br>
左上に小さなマップが表示されたら成功です。

<div align="center"><img alt="" width="40%" src="images/18_map_scene_0.png" /></div>

### 3.2 キーの状態を調べるメソッドを作る

次に、タイトル画面からマップ画面に切り替えるプログラムを書きます。<br>
まずはキー入力を判定するために、`GetAsyncKeyState`メソッドを使えるようにします。<br>
`Form1`を開き、次のプログラムを追加してください。

```diff
   public partial class Form1 : Form
   {
     public const int RenderWidth = 1280; // 横のピクセル数
     public const int RenderHeight = 720; // 縦のピクセル数
+
+    // OSの「キーを調べる機能」を使えるようにする
+    [DllImport("user32.dll")]
+    extern public static short GetAsyncKeyState(int key);
+    public const int vkBack = 8;    // BackSpaceキー
+    public const int vkReturn = 13; // Enterキー
+    public const int vkEscape = 27; // ESCキー
+    public const int vkSpace = 32;  // スペースバー

     // シーン制御指示一覧
     enum SceneCommand
```

RPGでは「キーが押されている」だけでなく「キーが押された瞬間」も判定できると便利です。<br>
また、`GetAsyncKeyState`という名前は、分かりやすいのですがちょっと長いです。<br>
そこで、`Form1`クラスにキー状態を返すメソッドを作ることにします。

「キーが押されている」ことを判定するメソッドの名前は、`GetKey`(ゲット・キー)とします。<br>
「キーが押された瞬間」を判定するメソッドの名前は、`GetKeyDown`(ゲット・キー・ダウン)とします。

まずキー状態をあらわす配列を追加します。キーはたくさんあるので、配列にします。<br>
「キーが押されている」状態の配列の名前は`keyStateList`(キー・ステート・リスト、「キー状態のリスト」という意味)とします。
「キーが押された瞬間」状態の配列の名前は`keyDownStateList`(キー・ダウン・ステート・リスト、「キーが下がった状態のリスト」という意味)とします。

`vkSpace`定数の定義の下に、次のプログラムを追加してください。

```diff
     public const int vkBack = 8;    // BackSpaceキー
     public const int vkReturn = 13; // Enterキー
     public const int vkEscape = 27; // ESCキー
     public const int vkSpace = 32;  // スペースバー
+
+    private bool[] keyStateList = new bool[255];     // 押されているキーのリスト
+    private bool[] keyDownStateList = new bool[255]; // 押された瞬間のキーのリスト

     // シーン制御指示一覧
     enum SceneCommand
     {
```

キー状態の配列の長さは`255`としました。この値は、Windows仮想キーコードの最大範囲です。<br>
この数には、通常のキーボードには存在しないキーなど、滅多に使わないキーも含まれます。
それでは、キー状態を調べるプログラムを書きましょう。`Tick`メソッドに次のプログラムを追加してください。

```diff
         newScene.Init(this);
         sceneList.Add(newScene);
         sceneCommand = SceneCommand.None; // 「命令なし」に設定
       }
+
+      // キー状態を更新する
+      for (int a = 1; a < 255; a++)
+      {
+        bool state = GetAsyncKeyState(a) < 0; // キー番号 a が「押されている」なら true
+        keyDownStateList[a] = !keyStateList[a] && state; // 押された瞬間 = 前は押されていない && 今は押されている
+        keyStateList[a] = state; // 現在のキー状態を記録
+      }

       // シーンを更新する
       float deltaTime = 1.0f / 60.0f;
       for (int a = 0; a < sceneList.Count; a++)
```

「キーが押された瞬間」は、 **前回押されていなくて、今回押されている** 場合です。

次に、他のクラスからキー状態を調べるためのメソッドを追加します。
`ChangeScene`メソッドの下に、次のプログラムを追加してください。

```diff
     public void ChangeScene(Scene.Scene scene)
     {
       nextScene = scene;
       sceneCommand = SceneCommand.Change;
     }
+
+    // key が押された瞬間なら true
+    public bool GetKeyDown(int key)
+    {
+      return keyDownStateList[key];
+    } // GetKeyDown メソッドブロックの終わり
+
+    // key が押されていれば true
+    public bool GetKey(int key)
+    {
+      return keyStateList[key];
+    } // GetKey メソッドブロックの終わり

     // フォームを初期化する
     public bool Init()
```

作成したキー状態を調べるメソッドを使って、シーンを切り替えてみましょう。<br>
`Form1`の`Init`メソッドを次のように変更してください。

```diff
     // ゲーム状態を初期化する
     public void Init()
     {
-      ChangeScene(new MapScene());
+      ChangeScene(new TitleScene());
     } // Init メソッドブロックの終わり
```

次に`TitleScene.cs`を開き、`Update`メソッドを追加してください。

```diff
       bmpBackground = new("assets/images/title_back.png");
       bmpLogo = new("assets/images/title_logo.png");
     } // Init メソッドブロックの終わり
+
+    // タイトルシーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      if (form.GetKeyDown(Form1.vkReturn))
+      {
+        form.ChangeScene(new MapScene());
+      }
+    } // Update メソッドブロックの終わり

     // タイトルシーンを描く
     public override void Draw(Form1 form, Graphics g)
```

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
タイトル画面でEnterキーを押したとき、マップシーンに切り替わったら成功です。

### 3.3 キャラクタークラスを作る

マップが表示されただけではゲームになりません。主人公キャラクターを表示しましょう。<br>
まずキャラクターのクラスを作ります。クラス名は`Character`(キャラクター)とします。<br>
2.5節を参考に、プロジェクトに`Character.cs`というファイルを追加してください。<br>
追加した`Character.cs`を開き、プログラムを次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
 
 namespace FantasyRPG
 {
+  // キャラクタークラス
   internal class Character
   {
-  }
-}
+    public float X; // X座標
+    public float Y; // Y座標
+    public Rectangle[]? AnimeRect; // アニメーション範囲の配列
+    public float AnimeTimestep;    // アニメーション間隔(秒)
+    public float AnimeTimer;       // アニメーション制御タイマー(秒)
+  } // Character 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

次にコンストラクタを書きます。`Character`クラスにコンストラクタを追加してください。

```diff
     public Rectangle[]? AnimeRect; // アニメーション範囲の配列
     public float AnimeTimestep;   // アニメーション間隔(秒)
     public float AnimeTimer;      // アニメーション制御タイマー(秒)
+
+    // コンストラクタ
+    public Character(float x, float y, Rectangle[]? animeRect, float timestep)
+    {
+      X = x;
+      Y = y;
+      AnimeRect = animeRect;
+      AnimeTimestep = timestep;
+      AnimeTimer = 0;
+    } // コンストラクタブロックの終わり
   } // Character 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

続いて、アニメーション更新メソッドを書きます。コンストラクタの定義の下に、次のプログラムを追加してください。

```diff
       AnimeTimestep = timestep;
       AnimeTimer = 0;
     } // コンストラクタブロックの終わり
+
+    // アニメーションを更新する
+    public void Update(float deltaTime)
+    {
+      if (AnimeRect != null)
+      {
+        AnimeTimer += AnimeTimestep * deltaTime;
+        if (AnimeTimer >= AnimeRect.Length)
+        {
+          AnimeTimer -= AnimeRect.Length;
+        }
+      }
+    } // Update メソッドブロックの終わり
   } // Character 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

それから、プログラムを書きやすくするために、アニメ範囲を取得するメソッドを作ります。<br>
メソッド名は`GetAnimeRect`(ゲット・アニメ・レクト、「アニメ範囲を得る」という意味)とします。<br>
`Update`メソッドの下に、次のプログラムを追加してください。

```diff
         AnimeTimer -= AnimeRect.Length;
       }
     } // Update メソッドブロックの終わり
+
+    // アニメーションを取得する
+    public Rectangle GetAnimeRect()
+    {
+      if (AnimeRect != null)
+      {
+        return AnimeRect[(int)AnimeTimer];
+      }
+      return new();
+    } // GetAnimeRect メソッドブロックの終わり
   } // Character 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

これでひとまず、`Character`クラスは完成です。

### 3.4 キャラクターを表示する

完成した`Character`クラスを使って、表示する主人公キャラクター用の変数を作りましょう。<br>
変数名は`HeroChara`(ヒーロー・キャラ、「勇者キャラクター」という意味)とします。<br>
`Form1`を開き、次のプログラムを追加してください。

```diff
     public const int vkReturn = 13; // Enterキー
     public const int vkEscape = 27; // ESCキー
     public const int vkSpace = 32;  // スペースバー
+
+    internal Character HeroChara; // 勇者キャラクター

     private bool[] keyStateList = new bool[255];     // 押されているキーのリスト
     private bool[] keyDownStateList = new bool[255]; // 押された瞬間のキーのリスト
```

それでは、追加した`HeroChara`を初期化しましょう。初期かといえば`Init`メソッドです。<br>
`Init`メソッドに次のプログラムを追加してください。

```diff
     // ゲーム状態を初期化する
     public void Init()
     {
+      Rectangle[] animeRect = {
+        new(0, 0, 16, 16), new(16, 0, 16, 16), new(32, 0, 16, 16), new(16, 0, 16, 16 ) };
+      HeroChara = new(0, 0, animeRect, 6);
+
       ChangeScene(new TitleScene());
     } // Init メソッドブロックの終わり
```

これで、勇者(主人公)キャラクターを表示する準備ができました。<br>
今度は`MapScene.cs`を開き、キャラクターを更新する`Update`メソッドを追加してください。

```diff
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr  = new Bitmap("assets/images/tile_character.png");
     } // Init メソッドブロックの終わり
+
+    // マップシーンを更新する
+    public override void Update(Form1 form, float deltaTime)
+    {
+      // 一時停止中は何もしない
+      if (IsPause)
+      {
+        return;
+      }
+
+      // 勇者キャラを更新
+      form.HeroChara.Update(deltaTime);
+    } // Update メソッドブロックの終わり

     // マップシーンを描く
     public override void Draw(Form1 form, Graphics g)
```

次に、`Draw`メソッドにキャラクターを描くプログラムを追加してください。

```diff
           Rectangle srcRect = new((id % 16) * 16, (id / 16) * 16, 16, 16);
           g.DrawImage(bmpTileBg, destRect, srcRect, GraphicsUnit.Pixel);
         }
       }
       g.CompositingMode = CompositingMode.SourceOver; // 透過処理有効
+
+      // 勇者を描く
+      g.DrawImage(bmpTileChr,
+        new Rectangle(Form1.RenderWidth / 2 - 32, Form1.RenderHeight / 2 - 32, 64, 64),
+        form.HeroChara.GetAnimeRect(), GraphicsUnit.Pixel);
     } // Draw メソッドブロックの終わり
   } // MapScene 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

キャラクターが画面中央に表示されるように、X座標とY座標を、画面サイズの半分に設定しました。<br>
X座標とY座標から`32`を引いているのは、表示する画像の中心を画面の中心に描くためです。

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
マップシーンの画面中央に、キャラクターが表示されていたら成功です。

<div align="center"><img alt="" width="40%" src="images/18_map_scene_herochara.png" /></div>

### 3.5 キャラクターがマップを動けるようにする

キャラがマップから離れた位置にいるのは、ちょっとおかしい気がします。<br>
やはり、マップの上に立たせたいですよね。<br>
そこで、マップの表示位置を、キャラから見た座標となるように変えましょう。

```diff
       // マップを描く
       g.CompositingMode = CompositingMode.SourceCopy; // 高速化のため透過処理無効
       int endY = map.GetLength(0);
       int endX = map.GetLength(1);
+      int basePosX = Form1.RenderWidth / 2 - (int)form.HeroChara.X; // キャラ相対座標X
+      int basePosY = Form1.RenderHeight / 2 - (int)form.HeroChara.Y;// キャラ相対座標Y
       for (int y = 0; y < endY; y++)
       {
         for (int x = 0; x < endX; x++)
         {
           int id = map[y, x];
-          Rectangle destRect = new(x * 64, y * 64, 64, 64);
+          Rectangle destRect = new(x * 64 + basePosX, y * 64 + basePosY, 64, 64);
           Rectangle srcRect = new((id % 16) * 16, (id / 16) * 16, 16, 16);
           g.DrawImage(bmpTileBg, destRect, srcRect, GraphicsUnit.Pixel);
         }
       }
```

`basePosX`(ベース・ポス・エックス、「X軸の基準位置」という意味)と`basePosY`は、タイルを描く基準座標です。<br>
この式は、キャラクターが座標(0, 0)にいるとき、マップの左上がキャラクターと同じ位置に表示されるようにしています。<br>
キャラクターの座標を **引く** ことで、マップがキャラクターとは逆方向に移動します。

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
マップが画面中央に移動し、キャラクターがマップの左上に表示されていたら成功です。

<div align="center"><img alt="" width="40%" src="images/18_map_scene_herochara_1.png" /></div>

### 3.6 キャラを動かす

キャラクターがマップ上を動けるようにしましょう。<br>
`MapScene.cs`の`Update`メソッドに、次のプログラムを追加してください。

```diff
       // 勇者キャラを更新
       form.HeroChara.Update(deltaTime);
+
+      // キャラクターを動かす
+      float moveY = 0.0f; // Y方向の移動
+      float moveX = 0.0f; // X方向の移動
+      if (form.GetKey('W'))
+      {
+        moveY = -1.0f;
+      }
+      else if (form.GetKey('S'))
+      {
+        moveY = 1.0f;
+      }
+      if (form.GetKey('A'))
+      {
+        moveX = -1.0f;
+      }
+      else if (form.GetKey('D'))
+      {
+        moveX = 1.0f;
+      }
+
+      // 移動操作が行われた場合のみ、実際に移動させる
+      if (moveX != 0.0f || moveY != 0.0f)
+      {
+        float d = MathF.Sqrt(moveX * moveX + moveY * moveY); // ななめ移動対策
+        form.HeroChara.X += 320.0f * moveX / d * deltaTime;
+        form.HeroChara.Y += 320.0f * moveY / d * deltaTime;
+      }
     } // Update メソッドブロックの終わり

     // マップシーンを描く
     public override void Draw(Form1 form, Graphics g)
```

平方根を使っているのは、斜めに移動する場合でも移動速度が変わらないようにするためです。<br>
ななめ移動では縦と横の移動速度が合成されて、移動速度が約1.4倍になります。<br>
どの方向でも同じ速度で移動するように、ななめ移動の場合は1.4で割るようにしています。

プログラムが書けたら`>FantasyRPG`ボタンをクリックして、アプリを実行してください。<br>
`WASD`キーでキャラクターを移動させたとき、キャラクターではなくマップが移動したら成功です。

<div align="center"><img alt="" width="40%" src="images/18_map_scene_herochara_2.png" /></div>

### 3.7 マップファイルとCSV形式

現在のマップの広さは8x8タイルしかありません。ですが、大抵のRPGのマップはもっと、広大です。<br>
そこで、マップデータを別のファイルに分離し、マップのファイルを読み込んでタイル配列を作成します。

まず、「ファイルからマップデータを読み込んで管理するクラス」を作ります。<br>
クラス名は`Map`(マップ)とします。2.5節を参考に、プロジェクトに`Map.cs`ファイルを追加してください。<br>
追加した`Map.cs`を開き、次のように変更してください。

```diff
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace FantasyRPG
 {
+  // マップの情報を管理するクラス
   internal class Map
   {
-  }
-}
+    public int[,] TileMap = null!;  // タイルマップ
+
+    // コンストラクタ
+    public Map(string filename)
+    {
+    } // コンストラクタブロックの終わり
+  } // Map 型ブロックの終わり
+} // FantasyRPG 名前空間ブロックの終わり
```

ファイルを読み込むメソッドの名前は、`LoadFromFile`(ロード・フロム・ファイル、「ファイルから読み込む」という意味)としました。

さて、ファイルを読み込むプログラムを書く前に、テキストファイルについて、マップを記録する方法を決めておきましょう。
今回は、コンピュータでよく利用される`CSV`(シーエスブイ)形式を使うことにしします。<br>
`CSV`は「カンマ・セパレーテッド・バリューズ」の略で、 **データをカンマと改行で区切る** のが特徴です。

細かいルールは、データを作る人が決めます。<br>
マップを扱うためには、タイル番号に加えて、マップの縦横のサイズが必要です。<br>
また、今後タイル番号以外のデータも増やせるように、マップデータの範囲を識別したいです。

そこで、マップデータは`map`(マップ)という文字列で始まり、`endmap`(エンド・マップ)という文字列で終わることにします。<br>
また、`map`文字列の直後にカンマで区切ってマップの幅と高さを書きます。<br>
このテキストファイルは、例えば次のようになるでしょう。

```txt
map,8,8
16,16,16,2,3,3,3,3
16,16,2,2,2,3,3,2
2,2,2,2,2,2,2,2
2,2,2,2,2,2,1,1
2,2,1,18,1,1,1,0
1,1,1,4,4,2,0,0
2,4,4,4,4,0,0,0
2,2,4,4,2,0,0,0
endmap
```

### 3.8 マップファイルを読み込む

ファイル形式が決まったので、読み込みプログラムを書いていきます。<br>
`Map`クラスのコンストラクタに、次のプログラムを追加してください。

```diff
     // コンストラクタ
     public Map(string filename)
     {
+      // ファイルを行単位で読み込む
+      StreamReader sr = new("assets/map/" + filename); // ファイルを開く
+      for (string? s = sr.ReadLine(); s != null; s = sr.ReadLine())
+      {
+        string[] v = s.Split(','); // カンマで分割
+
+        // 先頭が map で始まる行を見つけたら、そこから endmap までがマップデータ
+        if (v[0] == "map")
+        {
+        } // マップデータのifブロックの終わり
+      } // ファイルを読み込むforブロックの終わり
+      sr.Close(); // ファイルを閉じる
     } // コンストラクタブロックの終わり
   } // Map 型ブロックの終わり
 } // FantasyRPG 名前空間ブロックの終わり
```

ファイルの読み込みには、`StreamReader`(ストリーム・リーダー)クラスを使います。<br>
ストリームリーダーのコンストラクタにファイル名を指定すると、指定したファイルを開いてくれます。

ファイルの読み込みには`StreamReader`クラスの`ReadLine`(リード・ライン)メソッドを使います。<br>
`ReadLine`(リード・ライン)メソッドは、ファイルから1行読み込み、読み込んだ行を文字列にします。<br>
`ReadLine`は読み込める行がなくなると`null`を返します。これでファイルの終わりを判定できます。

`Split`(スプリット)メソッドは、文字列を指定した文字で分割して、文字列の配列を作ります。<br>
`CSV`ファイルはカンマ区切りなので、`,`を指定してカンマで分割しています。

ファイルの読み込みが完了したら、`Close`(クローズ)メソッドでファイルを閉じます。<br>
もし`Close`し忘れると、しばらくファイルが開きっぱなしになり、その間は書き込みができなくなります。

それでは、マップデータを読み込みましょう。<br>
「ファイルを行単位で読み込む」for文の中に、次のプログラムを追加してください。

```diff
         // 先頭が map で始まる行を見つけたら、そこから endmap までがマップデータ
         if (v[0] == "map")
         {
+          // マップの幅と高さを読み込み、タイルマップ用の配列を作成する
+          int mapWidth = int.Parse(v[1]);
+          int mapHeight = int.Parse(v[2]);
+          TileMap = new int[mapHeight, mapWidth];
+
+          // タイルの情報を読み込む
+          for (int y = 0; y < mapHeight; y++)
+          {
+            s = sr.ReadLine(); // 次の行を読み込む
+            string[] tileList = s.Split(','); // カンマで区切る
+            if (tileList[0] == "endmap")
+            {
+              break; // 先頭が endmap なら、タイル番号の読み込みを終了
+            }
+
+            // タイル番号を配列に設定
+            for (int x = 0; x < tileList.Length && x < mapWidth; x++)
+            {
+              TileMap[y, x] = int.Parse(tileList[x]);
+            }
+          } // タイル番号を読み込むforブロックの終わり
         } // マップデータのifブロックの終わり
       } // ファイルを読み込むforブロックの終わり
```

これで、マップデータ読み込みメソッドは完成です。

### 3.9 Mapクラスを使う

作成した`Map`クラスを使って、マップデータの二次元配列を置き換えましょう。
`Form1`を開き、`Map`クラスの変数を追加してください。

```diff
     public const int vkEscape = 27; // ESCキー
     public const int vkSpace = 32;  // スペースバー

     internal Character HeroChara; // 勇者キャラクター
+    internal Map Map = null !;    // マップデータ

     private bool[] keyStateList = new bool[255];     // 押されているキーのリスト
     private bool[] keyDownStateList = new bool[255]; // 押された瞬間のキーのリスト
```

次に、`MapScene.cs`を開き、`Init`メソッドに、マップデータを読み込むプログラムを追加してください。

```diff
     public override void Init(Form1 form)
     {
       bmpTileBg = new Bitmap("assets/images/tile_map.png");
       bmpTileChr = new Bitmap("assets/images/tile_character.png");
+      form.Map = new Map("overworld_small.csv");
     } // Init メソッドブロックの終わり
```

`overworld_small.csv`(オーバーワールド・スモール)は、64x64タイルあります。<br>
最後に、`Draw`メソッドにあるマップを描くプログラムを、`Map`クラスのフィールドを使うように変更してください。

```diff
       // マップを描く
       g.CompositingMode = CompositingMode.SourceCopy; // 高速化のため透過処理無効
-      int endY = map.GetLength(0);
-      int endX = map.GetLength(1);
+      int endY = form.Map.TileMap.GetLength(0);
+      int endX = form.Map.TileMap.GetLength(1);
       int basePosX = Form1.RenderWidth / 2 - (int)form.HeroChara.X - 32; // キャラ相対座標X
       int basePosY = Form1.RenderHeight / 2 - (int)form.HeroChara.Y - 32;// キャラ相対座標Y
       for (int y = 0; y < endY; y++)
       {
         for (int x = 0; x < endX; x++)
         {
-          int id = map[y, x];
+          int id = form.Map.TileMap[y, x];
           Rectangle destRect = new(x * 64 + basePosX, y * 64 + basePosY, 64, 64);
           Rectangle srcRect = new((id % 16) * 16, (id / 16) * 16, 16, 16);
```

プログラムが書けたら、`>FantasyRPG`ボタンをクリックしてアプリを実行してください。<br>
広いマップが表示されたら成功です。

<div align="center"><img alt="" width="40%" src="images/18_map_scene_load_map.png" /></div>

