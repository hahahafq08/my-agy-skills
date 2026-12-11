# My Antigravity Skills

存放個人通用的 Antigravity Skills，透過 Git 在多台電腦間同步使用。

## 目前包含的 Skills

- `skills/subtitle-proofreading`：影片字幕校正與格式化規範（繁體中文、每行不超過 14 字、去除標點、特定詞彙替換與逐行 Diff）。
- `skills/ig-copywriting`：IG 文案生產規範（依 `@cbooktaiwan`《OMO調查局》風格產出短影音精華與好物激推文案）。
- `skills/youtube-upload`：YouTube 上片規範（依 `@cbooktaiwan`《OMO調查局》風格產出長片標題、封面主副標建議與一般／業配／抽獎三種資訊欄）。

---

## 如何同步到另一台電腦

### 1. 在這台電腦推送到 GitHub（初次設定）
1. 在 GitHub 建立一個新的 Repository（可設為 Private）。
2. 在本資料夾執行：
   ```bash
   git remote add origin https://github.com/hahahafq08/my-agy-skills.git
   git branch -M main
   git push -u origin main
   ```

### 2. 在另一台電腦安裝（全域生效）

#### macOS / Linux
將 repo clone 下來後，把 `skills/` 裡的各個 skill 資料夾軟連結（symlink）或複製到 `~/.gemini/config/skills/`：

```bash
git clone https://github.com/hahahafq08/my-agy-skills.git ~/my-agy-skills
mkdir -p ~/.gemini/config/skills
ln -s ~/my-agy-skills/skills/subtitle-proofreading ~/.gemini/config/skills/subtitle-proofreading
ln -s ~/my-agy-skills/skills/ig-copywriting ~/.gemini/config/skills/ig-copywriting
ln -s ~/my-agy-skills/skills/youtube-upload ~/.gemini/config/skills/youtube-upload
```
*(之後更新只要在 `~/my-agy-skills` 執行 `git pull`，所有電腦就會自動同步最新版本！)*

#### Windows (PowerShell，建議以系統管理員身分執行)
```powershell
git clone https://github.com/hahahafq08/my-agy-skills.git $HOME\my-agy-skills
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
New-Item -ItemType SymbolicLink -Path "$HOME\.gemini\config\skills\subtitle-proofreading" -Target "$HOME\my-agy-skills\skills\subtitle-proofreading"
New-Item -ItemType SymbolicLink -Path "$HOME\.gemini\config\skills\ig-copywriting" -Target "$HOME\my-agy-skills\skills\ig-copywriting"
New-Item -ItemType SymbolicLink -Path "$HOME\.gemini\config\skills\youtube-upload" -Target "$HOME\my-agy-skills\skills\youtube-upload"
```
*(若不想用符號連結，也可以直接把 `skills\subtitle-proofreading` 資料夾複製到 `C:\Users\<你的使用者名稱>\.gemini\config\skills\`。)*
