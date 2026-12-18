本專案是「借書系統」的 LaTeX 期末論文，使用 MiKTeX 的 XeLaTeX 編譯，版面依照課程提供的 MDPI 範本。

## 編譯

在 Windows PowerShell 進入本資料夾，連續編譯三次以更新目錄、頁碼與交叉參照：

```powershell
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

TKU Logo 檔案位於 `images/tku_logo.jpg`。編譯完成後會產生 `main.pdf`。
