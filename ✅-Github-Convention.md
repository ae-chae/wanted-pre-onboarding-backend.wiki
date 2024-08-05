## 🌴 브랜치 규칙


- master: 전체 버전을 관리하는 메인 브랜치 <br/>
```
  master / { 버전 }
```
 <br/>
  
- feature: 새로운 기능을 개발하는 브랜치 <br/>
```
  feature / { 구현 문항 번호 } / { 이슈 번호 }
```
  feature에서 이슈(기능) 구현이 완료 되면 master 브랜치로 merge <br/> <br/>

- test: 테스트 코드를 위한 브랜치 <br/>
```
  test / { controller } / { 이슈 번호 } / { 버전 }
```

  controller test 진행

<br/><br/>


## 🚨 pr, issue 규칙
<br/>

```
기능 태그_feature_작업 버전 - 기능 설명
```

- feature는 작업 기능을 설명할 수 있는 대문자 단어
- pr 제목은 해당 이슈 마지막 제목 사용

<br/>

| pr, issue 태그 | 설명 |
|--------|------|
| B | 백엔드 작업 |
| S | 기초 작업 |
| T | 테스트 작업 |


‼️ 예시) B_SEARCH_01 - 검색 기능 구현
<br/><br/>
## 🌫️ Commit Prefix
<br/>

#### 🗒 commit message

```
[commit 태그] 추가한 코드에 대해 간략히 설명
```

<br/><br/> 

|commit 태그|설명|
|---|---|
| Feat |기능 추가|
| X | 코드 삭제|
| Fix |버그 수정|
| Add |기초 세팅 및 코드 수정|
| Refactor |코드의 구조를 재조정|
| Test |테스트 코드 관련|
| Docs |README 수정|
| Chore |위에 모든 태그에 해당하지 않을 시|


‼️ 예시) [Feat] 검색 기능 추가<br/><br/>