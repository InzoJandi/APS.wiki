# 백준 계정 세팅

> 백준에는 난이도라는 개념이 존재하지 않아 연습 문제를 고르기 어려운 단점이 존재하지만, solved.ac와 연동하여 티어를 통해 문제의 난이도를 미리 알 수 있고, 본인 티어 상승을 통해 학습 동기를 부여할 수 있다.

## 가입 및 초기 설정

[백준](https://www.acmicpc.net) 가입 후 설정 페이지에서 solved.ac 연동

### 계정 설정

#### 난이도 및 알고리즘 분류

![image](https://user-images.githubusercontent.com/113650170/211973987-167d7f02-8686-486e-b11f-2820f258bcce.png)

### 언어 설정

언어 및 언어 그룹을 본인이 사용 할 언어를 최상단으로 이동(default 설정)

<img width=30% alt="image" src="https://user-images.githubusercontent.com/113650170/211975928-ea863f70-3e64-4ab2-9839-3ce1538670f5.png">

## 초심자 학습 순서

백준은 입력/출력을 통해 문제의 정보를 입력 받고 출력을 하게 된다.  
때문에 기본적인 알고리즘 풀이 이전에 입/출력 방법에 대해 먼저 학습을 하고 본격적인 문제 풀이를 하는 것을 권장한다.(입/출력 시간도 시간복잡도에 포함되어 이를 고려하여 풀이해야 하는 경우도 있음)  
백준 사이트 내에서 난이도만 보고 무작정 푸는 것 보다는 퀄리티와 유형을 고려해 좋은 문제들을 추려 우선적으로 푸는 것이 좋다.

1. [solved.ac](https://solved.ac) 에서 제공하는 단계별 문제 풀이

문제 분류에서 새싹 -> Class1 -> Class2 .. 순으로 풀이

2. 특정 알고리즘에 대해 풀고 싶은 경우 [링크](https://github.com/tony9402/baekjoon) 참조

3. 그 외 구글링을 통한 문제 추천

## 백준 자바스크립트 입출력 가이드

### 0. console

```
console.log('Hello World!');
```

### 1. readFileSync

**백준 제출**
```
const input = require('fs').readFileSync('/dev/stdin').toString().trim().split('\n')
```

**로컬 테스트**
```
const input = require('fs').readFileSync('./input.txt').toString().trim().split('\n')
```

### 2. readline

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

### 3. 구글에 백준 JS 입출력 검색...