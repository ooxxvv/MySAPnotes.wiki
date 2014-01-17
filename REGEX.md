# REGEX
... REGEX ...

## 說明
 * 用來表示在此關鍵字後的字串為正規表示式 (Regular Expressions)。
 
## 相關
 * [[REPLACE]]
 * [[FIND]]

## 程式碼
 * 此範例為：不是英文，數字，空格(包含 Tab)，雙位元文字(中日韓)的字元。(也就是半形的符號)
```abap
DATA: l_reg_str type sting.

l_reg_str = '[^[:alnum:][:blank:][:unicode:]]'.
```
