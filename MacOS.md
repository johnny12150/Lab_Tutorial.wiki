## Catalina
如果從Mojave(包含以前升級上來)，Anaconda的環境會被換位置

從原本`/anaconda3`移到`/Users/sujianwen/anaconda3`

**注意以下有幾個檔案內的路徑需要修正**

都可以使用文字編輯器/ VS code來修改內容

1. `/Users/你的使用者名稱/anaconda3/bin/activate`

修改這行`_CONDA_ROOT="/anaconda3"`成`_CONDA_ROOT="/Users/你的使用者名稱/anaconda3"`

2. `/Users/你的使用者名稱/anaconda3/etc/profile.d/conda.sh`

```bash
_CONDA_EXE="/anaconda3/bin/conda"
_CONDA_ROOT="/anaconda3"
```

一樣在`/anaconda3`前面加上`/Users/你的使用者名稱/anaconda3`
