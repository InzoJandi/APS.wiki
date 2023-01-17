# 백준 자바스크립트 입출력 가이드

## 0. console

```
console.log('Hello World!');
```

## 1. readFileSync

**백준 제출**
```
const input = require('fs').readFileSync('/dev/stdin').toString().trim().split('\n')
```

**로컬 테스트**
```
const input = require('fs').readFileSync('./input.txt').toString().trim().split('\n')
```

## 2. readline

**한 줄**

```
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.on('line', function (line) {
    // 코드 작성
    rl.close();
}).on('close', function () {
    process.exit();
});
```

**여러 줄**
```
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

const input = [];
rl.on('line', function (line) {
    input.push(line);
    // 입력 후 코드 중지를 해야함 (ex. ctrl + d)
}).on('close', function () {
    // 코드 작성
    process.exit();
});
```

## 3. 구글에 백준 JS 입출력 검색...