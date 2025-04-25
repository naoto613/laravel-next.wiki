const fs = require('fs');
const { execSync } = require('child_process');
const path = require('path');

const lcovPath = path.join(__dirname, 'coverage/lcov.info');
const lcov = fs.readFileSync(lcovPath, 'utf-8');

// 1. git diff で変更された TypeScript ファイル一覧（mainブランチとの比較）
const changedFiles = execSync('git diff --name-only --diff-filter=AM origin/main')
  .toString()
  .split('\n')
  .filter(file => file.startsWith('src/') && file.endsWith('.ts') && !file.endsWith('.test.ts'));

console.log('Changed files:', changedFiles);

let failed = false;

// 2. lcov をパースして各ファイルの coverage を調べる
lcov.split('end_of_record').forEach(block => {
  const lines = block.trim().split('\n');
  const fileLine = lines.find(line => line.startsWith('SF:'));
  if (!fileLine) return;

  const filePath = fileLine.replace('SF:', '').trim();
  const relativePath = path.relative(__dirname, filePath).replace(/\\/g, '/');

  // 対象の変更ファイルだけをチェック
  if (changedFiles.some(changed => relativePath.endsWith(changed))) {
    const summaryLine = lines.find(line => line.startsWith('LF:'));
    const hitLine = lines.find(line => line.startsWith('LH:'));
    if (!summaryLine || !hitLine) return;

    const total = parseInt(summaryLine.split(':')[1], 10);
    const hit = parseInt(hitLine.split(':')[1], 10);
    const percent = (hit / total) * 100;

    console.log(`Coverage for ${relativePath}: ${percent.toFixed(2)}%`);

    if (percent < 90) {
      console.error(`❌ ${relativePath} has less than 90% coverage`);
      failed = true;
    }
  }
});

if (failed) {
  process.exit(1);
} else {
  console.log('✅ All changed files have at least 90% coverage');
}
