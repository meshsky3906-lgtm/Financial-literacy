# 字體:寒蟬德黑體(ChillDINGothic)

- 來源:https://github.com/Warren2060/ChillDIN-ChillDINGothic (v1.300 Std),授權 SIL OFL 1.1(見 ChillDINGothic-OFL.txt,可商用、可自行託管)
- `ChillDINGothic-subset.woff2`:只保留 Big5 常用字 + 全形標點 + 專案內用到的字 + ASCII(字元清單見 subset-chars.txt),約 1 MB
- 只有單一字重,粗體由瀏覽器合成;清單以外的罕見字會自動換成系統字型
- 重新產生:`pyftsubset ChillDINGothic_Std.otf --text-file=subset-chars.txt --flavor=woff2 --layout-features='*' --output-file=ChillDINGothic-subset.woff2`
- 還原舊字體:把 css/main.css 的 `--font-family-base` 改回備份 css/themes/fluent/main.css 的值並移除 @font-face 區塊
