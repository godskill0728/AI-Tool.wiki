# GitHub Copilot CLI 安裝與設定指南

本文件記錄在 Intel 企業網路環境下，安裝並配置 GitHub Copilot CLI 的完整流程。

## 環境資訊

- **作業系統**: Ubuntu 22.04
- **網路環境**: Intel 企業網路 (需要 proxy)
- **Proxy 伺服器**: `proxy-png.intel.com:912`
- **GitHub 帳號**: godskill0728
- **Copilot 訂閱**: GitHub Copilot Business (intel-innersource)

## 問題與解決方案

### 問題 1: Node.js 版本過舊

**現象**:
```
npm WARN EBADENGINE Unsupported engine {
  package: '@github/copilot@0.0.367',
  required: { node: '>=22' },
  current: { node: 'v12.22.9', npm: '8.5.1' }
}
```

**原因**: 系統預裝的 Node.js v12.22.9 太舊，Copilot CLI 需要 Node.js ≥22

**解決方案**: 使用 nvm (Node Version Manager) 安裝 Node.js 22

```bash
# 1. 安裝 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 2. 載入 nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 3. 安裝 Node.js 22
nvm install 22

# 4. 驗證版本
node --version  # 應該顯示 v22.x.x
```

### 問題 2: NPM 無法連接到 GitHub (Proxy 問題)

**現象**:
```
npm ERR! network timeout
npm ERR! FetchError: request to https://registry.npmjs.org/@github/copilot failed
```

**原因**: Intel 企業網路需要透過 proxy 才能訪問外部網路

**解決方案**: 配置 NPM proxy 設定

```bash
# 設定 npm proxy
npm config set proxy http://proxy-png.intel.com:912
npm config set https-proxy http://proxy-png.intel.com:912
npm config set strict-ssl false
```

### 問題 3: 安裝權限問題

**現象**:
```
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules
npm ERR! errno -13
```

**原因**: 全域安裝需要 root 權限

**解決方案**: 使用 sudo 安裝

```bash
# 使用 nvm 的 Node.js 則不需要 sudo
npm install -g @github/copilot

# 或使用系統 Node.js 需要 sudo
sudo npm install -g @github/copilot --proxy=http://proxy-png.intel.com:912 --https-proxy=http://proxy-png.intel.com:912 --strict-ssl=false
```

### 問題 4: GitHub 認證失敗

**現象**:
```
Error: No authentication information found.
```

**原因**: 沒有配置 GitHub 認證

**錯誤方法**: 使用 Personal Access Token
- 即使設定了 `GITHUB_TOKEN` 環境變數，仍然無法訪問 Copilot 服務
- Token 可能沒有正確的 Copilot 權限

**正確方案**: 使用 GitHub CLI 認證

```bash
# 1. 安裝 GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y

# 2. 使用 GitHub CLI 登入
gh auth login --web --scopes "copilot"

# 選擇以下選項:
# - Protocol: HTTPS
# - Authenticate Git: Yes
# - 複製 one-time code 並在瀏覽器中完成認證
```

### 問題 5: Copilot 訂閱未啟用

**現象**:
```
✘ Execution failed: No model available. Check policy enablement under GitHub Settings > Copilot
```

**原因**: GitHub 帳號沒有 Copilot 訂閱或未正確啟用

**解決方案**:
1. 確認您有 Copilot 訂閱:
   - 訪問 https://github.com/settings/copilot
   - 確認顯示 "GitHub Copilot Business is active for your account"

2. 如果是企業訂閱，確保:
   - 組織管理員已將您加入 Copilot 授權名單
   - 使用 `gh auth login` 而非 Personal Access Token

## 完整安裝流程

### 步驟 1: 安裝 Node.js 22

```bash
# 安裝 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 載入 nvm (或重新開啟終端機)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 安裝 Node.js 22
nvm install 22

# 設定為預設版本
nvm alias default 22
```

### 步驟 2: 配置 NPM Proxy

```bash
# 設定 proxy (Intel 網路環境)
npm config set proxy http://proxy-png.intel.com:912
npm config set https-proxy http://proxy-png.intel.com:912
npm config set strict-ssl false
```

### 步驟 3: 安裝 GitHub Copilot CLI

```bash
# 使用 nvm 的 Node.js 直接安裝
npm install -g @github/copilot

# 驗證安裝
copilot --version
# 應該顯示: 0.0.367 或更新版本
```

### 步驟 4: 安裝並配置 GitHub CLI

```bash
# 安裝 GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y

# 認證 GitHub
gh auth login --web --scopes "copilot"

# 驗證登入狀態
gh auth status
```

### 步驟 5: 配置 Shell 環境

```bash
# 確保 nvm 在 .bashrc 中 (安裝 nvm 時已自動完成)
cat ~/.bashrc | grep -A 2 "NVM_DIR"

# 新增便捷 alias (可選)
echo 'alias cop="copilot"' >> ~/.bashrc
echo 'alias copi="copilot -i"' >> ~/.bashrc

# 重新載入 bashrc
source ~/.bashrc
```

## 使用方式

### 互動模式 (推薦)

```bash
# 完整指令
copilot -i "你的問題"

# 使用 alias
copi "你的問題"

# 範例
copi "如何在 Yocto 中清除特定 recipe 的編譯快取?"
```

### 直接啟動

```bash
# 啟動 Copilot 互動介面
copilot

# 或使用 alias
cop
```

### Prompt 模式 (非互動)

```bash
# 用於腳本和自動化，不會顯示輸出到終端
copilot -p "你的問題" --allow-all-tools
```

## 首次使用

首次使用時會要求確認目錄信任:

```
Do you trust the files in this folder?
❯ 1. Yes
  2. Yes, and remember this folder for future sessions
  3. No (Esc)
```

- 選擇 `1` 或 `2` 以繼續使用
- 建議選擇 `2` 以避免每次都詢問

## 驗證安裝

完整驗證流程:

```bash
# 1. 檢查 Node.js 版本
node --version
# 預期: v22.x.x

# 2. 檢查 Copilot CLI 版本
copilot --version
# 預期: 0.0.367 或更新

# 3. 檢查 GitHub 認證
gh auth status
# 預期: ✓ Logged in to github.com as godskill0728

# 4. 測試 Copilot
copi "現在幾點?"
# 應該會看到 Copilot 的回應
```

## 常見問題排除

### Q1: 新終端機中 `copilot` 指令找不到

**解決**: 確認 nvm 已載入

```bash
# 檢查 nvm 是否在 .bashrc 中
cat ~/.bashrc | grep -A 2 "NVM_DIR"

# 手動載入 nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

### Q2: Copilot 沒有輸出

**原因**: 使用 `-p` (prompt) 模式時不會顯示輸出

**解決**: 改用 `-i` (interactive) 模式

```bash
# 錯誤
copilot -p "問題"

# 正確
copilot -i "問題"
```

### Q3: 認證失敗

**解決**: 重新使用 gh 登入

```bash
# 清除舊認證
gh auth logout

# 重新登入
gh auth login --web --scopes "copilot"
```

### Q4: Proxy 連線問題

**解決**: 確認 proxy 設定

```bash
# 檢查 npm proxy 設定
npm config get proxy
npm config get https-proxy

# 重新設定
npm config set proxy http://proxy-png.intel.com:912
npm config set https-proxy http://proxy-png.intel.com:912
npm config set strict-ssl false
```

## 環境配置摘要

### ~/.bashrc 最終配置

```bash
# NVM Configuration (由 nvm 安裝腳本自動加入)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# Copilot Aliases (可選)
alias cop="copilot"
alias copi="copilot -i"
```

### NPM 全域配置

```bash
# 查看 npm 配置
npm config list

# 應該包含:
proxy = "http://proxy-png.intel.com:912"
https-proxy = "http://proxy-png.intel.com:912"
strict-ssl = false
```

## 參考資源

- [GitHub Copilot CLI 官方文件](https://docs.github.com/en/copilot/github-copilot-in-the-cli)
- [Node Version Manager (nvm)](https://github.com/nvm-sh/nvm)
- [GitHub CLI 文件](https://cli.github.com/manual/)
- [GitHub Copilot Business](https://docs.github.com/en/copilot/overview-of-github-copilot/about-github-copilot-business)

## 更新日期

2025-12-09

## 作者

配置完成於 Intel 企業環境，使用 AST2700 OpenBMC 開發環境。
