# 九份・豎崎路の夕暮れ(写真を参考にした再現)

赤提灯の石段を歩ける3Dページです。

公開ページ: https://hito1120-crypto.github.io/jiufen-light/

質感を高めた real版(重め、PC向け): https://hito1120-crypto.github.io/jiufen-light/real/

## 1. 再現の範囲

豎崎路の石段約100m(モデル上の長さ)と阿妹茶樓周辺のみ。ほかは省略か簡略化。店内と人物は作り込んでいません。石段下の先の家並みは景色です。

## 2. 位置・配置

実測・地図・公的データは未使用。石段の曲がりは数式、踊り場2か所は演出、茶樓の位置は写真からの推定(根拠の1枚は不明)。茶樓前の通路は歩行用の追加で、実在は未確認。

## 3. 標高・地形

実標高データは未使用。斜面は石段の高さに合わせた手続き生成、山は円すいを変形した簡略な造形、海は平らな円盤です。

## 4. 建物

通りの建物は固定の乱数で生成(幅約4〜7m、1〜3階、窓の数と屋根の形も自動)。茶樓が見えるよう手前を平屋にし、奥の2棟は低く暗くしています。

阿妹茶樓は写真を参考に手作りした外観。幅15m・奥行10m・3層はモデル上の推定値で、実在の寸法ではありません。

## 5. 石段

モデル上は212段、蹴上0.15m、踏面0.42m、高低差31.8m、幅約2.8〜4.0m(踊り場4.7m)。実物の段数や寸法ではありません。

## 6. 看板・店名

阿妹茶樓以外の店名・看板は架空です。茶樓の入口の対聯と「茶藝」の看板も演出です。

## 7. 提灯

このモデルでは521個。数・大きさ・配置・揺れは演出で、実際の数や位置ではありません。

## 8. 質感・色・光

石段・窓・屋根・看板・提灯の質感は手続き生成、通りの建物の壁はCC0素材。色、夕暮れの空、霧、灯り、時間の変化は演出です。

- Red Brick 03 / Rob Tuytel (CC0) — https://polyhaven.com/a/red_brick_03
- Rough Plasterbrick 05 / Rob Tuytel (CC0) — https://polyhaven.com/a/rough_plasterbrick_05

## 9. 参考写真

参考写真は Wikimedia Commons の6点で、形と色の参考のみです。写真画像そのものは使用していません。

- Σ64, CC BY 3.0 — https://commons.wikimedia.org/wiki/File:A-Mei_Tea_House_20110909b.jpg
- ume-y, CC BY 2.0 — https://commons.wikimedia.org/wiki/File:A-Mei_Tea_House_in_Jiufen.jpg
- Supanut Arunoprayote, CC BY 4.0 — https://commons.wikimedia.org/wiki/File:Jiufen_Amei_Tea_House_08.23.jpg
- Sunkenbean, CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Jiufen_at_night_lantern_glow.jpg
- y-yoshiike, CC BY 3.0 — https://commons.wikimedia.org/wiki/File:%E4%B9%9D%E4%BB%BD_%E8%B1%8E%E5%B4%8E%E8%B7%AF,_Taiwan_-_panoramio.jpg
- Chensiyuan, CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:1_jiufen_panorama_2015.jpg

## 10. ご注意

現地の記録や測量にもとづく正確な再現ではなく、写真を参考にした表現です。観光の道案内、設計、安全の判断には使えません。

## ライブラリ

Three.js(MIT、CDNから読み込み)
