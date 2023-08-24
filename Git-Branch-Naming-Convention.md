## Git Branch Naming 규칙

```
{branch 항목}/{컨텍스트 이름}-{Github Issue Number}_{작업 이름}
```
1. 브랜치 항목과 컨텍스트, 작업 이름은 소문자로 작성
2. 작업 이름에서 여러 단어를 사용할 경우 `-`(dash)로 구분
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/55b89212-91be-479e-89af-5587a65a1704)

## Git Work Flow

- Gitflow Workflow에서는 항상 유지되는 메인 브랜치들(master, submaster)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, page)을 두고
각 기능이 완성되면 submaster에 merge 이후 오류를 수정하고 완성으로 판단되면 master에 merge

### Feature branch

**기능을 개발하는 브랜치**

- feature 브랜치는 새로운 기능 개발 및 버그 수정이 필요할 때마다 submaster에서 분기
- feature 브랜치에서의 작업은 기본적으로 공유할 필요가 없기 때문에, 자신의 로컬 저장소에서 관리한다.
- 개발이 완료되면 ‘submaster’ 브랜치로 병합(merge)하여 다른 사람들과 공유한다.
    1. ‘submaster’ 브랜치에서 새로운 기능에 대한 feature 브랜치를 분기한다.
    2. 새로운 기능에 대한 작업을 수행한다.
    3. 작업이 끝나면 ‘submaster’ 브랜치로 병합(merge)한다.
    4. 더 이상 필요하지 않은 feature 브랜치는 삭제한다.
    5. 새로운 기능에 대한 ‘feature’ 브랜치를 중앙 원격 저장소에 올린다.(push)

- feature 브랜치 이름 정하기
    - master, submaster, release-(RB_), or hotfix-, page- 제외
    - [feature/기능요약] 형식을 추천 EX) feature/login

### Page branch

**html, css 등 기능보다는 출력에 초점이 맞추어진 브랜치**
- page 브랜치는 새로운 페이지 제작 및 버그 수정이 필요할 때 submaster에서 분기
- page 브랜치에서의 작업은 기본적으로 로컬 저장소에서 관리하지만 연결이 필요할 경우 작업 도중 submaster를 통해 공유
- 개발이 완료되면 ‘submaster’ 브랜치로 병합(merge)하여 다른 사람들과 공유한다.
- page 브랜치 이름 정하기
    - master, submaster, release-(RB_), or hotfix- feature 제외
    - [page/개발내용] 형식을 추천 EX) page/writingPage
