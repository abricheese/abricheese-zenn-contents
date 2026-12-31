---
title: "ELF-MN1の立体映像を3Dスキャンする方法"
emoji: "📱"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["ELFMN1", "空間再現ディスプレイ", "3Dスキャン", "Scaniverse", "Unity"]
published: true
---

# はじめに
この記事は、[ELF-MN1なんでも Advent Calendar 2026](https://adventar.org/calendars/13448)の14日目（大遅刻）の記事です。

https://adventar.org/calendars/13448

ELF-MN1の画面から飛び出す映像を、3Dスキャンしてみました。
実機がない方にも、どのくらい立体的に見えるかが伝わります。

https://x.com/abricheese/status/2138651198119137457

きっかけは、私のXで今までで一番伸びた投稿が、ELF-SR2の3Dスキャンだったことです。
ELF-MN1も、発売されたらスキャンしようと思っていました。

https://x.com/abricheese/status/1786384965233676384

この記事では、そのやり方を紹介します。

# 2Dモードへの切り替え
ELFは、左右の目に別々の映像を見せる立体ディスプレイです。
そのままスマホで撮ると、映像が二重に写ってしまいます。

![2Dモードに切り替えずに撮った画面](/images/elf-mn1-3dscan/double.jpg =250x)

そこで、左目用の映像だけを出す2Dモードに切り替えます。
2Dモードでも顔の位置に合わせて映像が変わるので、いろいろな向きから撮れば立体になります。

ELF-SR2は、本体のFnボタンで切り替えられます。
ELF-MN1の標準機能には見当たらなかったので、切り替えられるアプリを自分で作りました！

切り替えには、公式のUnityプラグインに入っているIsSRRenderingActiveの設定を使います。

```csharp
using SRD.Core;
using UnityEngine;

public class ViewSwitcher : MonoBehaviour
{
    public PortraitSRDManager manager;

    void Update()
    {
        // スペースキーで3Dと2Dを切り替える
        if (Input.GetKeyDown(KeyCode.Space))
            manager.IsSRRenderingActive = !manager.IsSRRenderingActive;
    }
}
```

# 3Dスキャンのやり方
ELFが追いかけているのは、スマホではなく顔の位置です。
スマホを顔に直接当てて、顔ごといろいろな方向に動かしながらスキャンします。

![スマホを顔に直接当てた構え方](/images/elf-mn1-3dscan/how-to-hold.png)

当てる場所は、固定しやすく、顔の認識が外れない所なら大丈夫です。
今回は左目の下あたりにスマホを固定しました。
スキャンアプリも何でもよく、私はScaniverseを使っています。

気をつけることは2つあります。

1つ目は、顔の見切れです。
顔がELFのカメラの範囲から出ると映像が固まり、スキャンが崩れます。

そこで、アプリのPC画面にELF-MN1のカメラ映像を出して、顔の位置を確認できるようにしました。
カメラからは白黒の映像と深度（奥行き）の映像が1フレームごとに交互に届くので、白黒のほうだけを取り出しています。
カメラから届く映像の中身は、アドベントカレンダー23日目の[fubuky35さんの記事](https://qiita.com/fubuky35/items/a269e80d6e52316f1855#%E6%9C%AC%E4%BD%93%E3%82%AB%E3%83%A1%E3%83%A9%E3%81%8B%E3%82%89%E4%BD%95%E3%81%8C%E5%8F%96%E3%82%8C%E3%81%9F%E3%81%8B)に詳しく書かれています。

2つ目は、白飛びです。
ELF-MN1の画面が明るいと、映像の白い部分がつぶれます。
今回は設定アプリのSpatial Reality Display Settingsで、画面の明るさを0にして撮りました。

# おわりに
苦労したのは、ELF-SR2と違って画面が小さいことです。
スマホを近づけすぎるとピントが合わず、遠すぎると何が映っているのか分かりづらくなります。
細かいものをきれいにスキャンするのは、難しいかもしれません。

ELFをお持ちの方は、ぜひ試してみてください。
