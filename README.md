# FS712-C：C 語言程式設計課程教材

國立金門大學 電機工程學系 一年級「程式設計（C 語言）」課程使用的教材與範例程式。
每章一本 Google Colab 筆記本，學生不必在電腦安裝編譯器，就能在瀏覽器裡閱讀講義、修改程式並直接編譯執行。

- **授課教師**：吳佳駿 教授（國立金門大學 資訊工程學系）
- **使用對象**：電機系大一修課學生；也適合任何想從零開始學 C 語言的自學者
- **先備知識**：不需要程式基礎

## 目錄

| 筆記本 | 主題 | 在 Colab 開啟 |
|---|---|---|
| C語言基礎_新手村特訓教材 | 入門特訓：環境建置與基礎語法 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C%E8%AA%9E%E8%A8%80%E5%9F%BA%E7%A4%8E_%E6%96%B0%E6%89%8B%E6%9D%91%E7%89%B9%E8%A8%93%E6%95%99%E6%9D%90.ipynb) |
| C_Chapter01 | 認識 C 語言 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter01.ipynb) |
| C_Chapter02 | C 語言基本概述 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter02.ipynb) |
| C_Chapter03 | 基本資料型態 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter03.ipynb) |
| C_Chapter04 | 格式化的輸出與輸入 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter04.ipynb) |
| C_Chapter05 | 運算式、運算子與敘述 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter05.ipynb) |
| C_Chapter06 | 選擇性敘述 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter06.ipynb) |
| C_Chapter07 | 迴圈 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter07.ipynb) |
| C_Chapter08 | 函數 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/FS712-C/blob/main/C_Chapter08.ipynb) |

`ch1/` – `ch16/` 與 `附錄A/` – `附錄C/` 是課本各章的範例程式（ch16 為 C++ 入門），共約 230 個檔案。

## 怎麼使用

**方法一：Colab（建議）**
點上表的「Open In Colab」，先選「檔案 → 在雲端硬碟中儲存複本」，再在自己的複本上作答。筆記本開頭請填上班級、學號、姓名。

**方法二：在自己的電腦編譯**

```bash
git clone https://github.com/ccwu0918/FS712-C.git
cd FS712-C/ch1
gcc prog1_1.c -o prog1_1 && ./prog1_1
```

Windows 可安裝 [MSYS2](https://www.msys2.org/)（內含 gcc）或 [Embarcadero Dev-C++](https://github.com/Embarcadero/Dev-Cpp/releases)。
部分較舊的範例（如 ch16）以 Big5 編碼儲存，若中文顯示成亂碼，請在編輯器改用 Big5 開啟。

## 回報問題與參與改進

發現錯字、程式跑不動或說明不清楚，歡迎：

- 到 [Issues](https://github.com/ccwu0918/FS712-C/issues) 開一則問題，附上章節、檔名與錯誤訊息；
- 或直接 fork 後送 Pull Request 修正。

修課同學的回報會列入課程參與表現。

## 版本

每學期結束時發布一個版本（例如 `v2026-spring`），保存該學期實際使用的教材。請見 [Releases](https://github.com/ccwu0918/FS712-C/releases)。

## 授權

- 根目錄的 Colab 筆記本與本文件：以 [MIT License](LICENSE) 釋出，© 2026 吳佳駿。
- `ch1/` – `ch16/`、`附錄A/` – `附錄C/` 的課本範例程式：著作權屬原書作者與出版社，**不在 MIT 授權範圍內**，僅供修課學習使用。
- `ch4/conio.h`：取自 [zoelabbb/conio.h](https://github.com/zoelabbb/conio.h)，依其原專案條款使用。
