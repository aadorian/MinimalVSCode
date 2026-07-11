cd "/Users/alejandro/Desktop/untitled folder"
git clone --depth 1 https://github.com/microsoft/vscode.git minimal-vscode
cd minimal-vscode

bash apply-minimal-vscode.sh   # ~30 seconds, self-verifying
npm ci                          # installs deps (needs Node.js + build tools)
npm run compile                 # ~8GB RAM recommended
./scripts/code.sh               # launches the pruned editor
