# 字體:馬路口圓體(Maruko Gothic CJK TC)

- 來源:https://github.com/max32002/maruko-gothic ,授權 SIL OFL 1.1(見 MarukoGothic-OFL.txt,可商用、可自行託管)
- `MarukoGothic-400.woff2`(Regular)、`MarukoGothic-700.woff2`(取 Medium 作為粗體):只保留 Big5 常用字 + 全形標點 + 專案內用到的字 + ASCII(清單見 subset-chars.txt),各約 2 MB
- 清單以外的罕見字會自動換成系統字型
- 重新產生:`pyftsubset MarukoGothicCJKtc-Regular.ttf --text-file=subset-chars.txt --flavor=woff2 --layout-features='*' --output-file=MarukoGothic-400.woff2`
- 還原舊字體:把 css/main.css 的 `--font-family-base` 改回 `'Segoe UI Variable', 'Segoe UI', -apple-system, ...` 並移除 @font-face 區塊;寒蟬德黑體版見 git 歷史(c88a08e)
