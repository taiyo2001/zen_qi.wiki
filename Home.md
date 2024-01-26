Welcome to the zen_qi wiki!

### プロジェクト概要
Qiita複製
2024 winter SGCの事前提出課題


### フロントエンドの選択
railsで完結させたプロジェクト<sup>※1</sup>であるため、node.jsが必要なbuilding gem(jsbundling-rails, cssbundling-rails)ではなく、import mapsで完結させる. 理由としては、railsのフロントエンドは他フロントエンドフレームワークに比べて個人的に書きづらいので、時間をかけて肥大化させたくないため.だたし、import mapsはビルドを行わないので、TSは選択外(HotwireはJSを極力少なくしようというコンセプト).

※1本プロジェクトではrailsで完結させることが要件なので、バックエンドとフロントエンドを分けて開発することは不可.

* JS. 
import-rails - stimulasで記述.

* CSS. 
tainlwindcss-rails - tainlwindcssで記述.
