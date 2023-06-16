**로컬 CLI merge**
- merge 흐름
```
현재 작업중인 브랜치를 원격에 push
타겟 브랜치로 checkout
타겟 브랜치 최신화
타겟 브랜치와 작업중이였던 브랜치를 merge
충돌해결
변경사항 저장 및 원격에 푸시 (feature-FE -> feature-FE)
```
- 예시
> 현재 작업중인 브랜치를 feature-FE-post 라고 가정하겠습니다.

1. git commit -m 'feat: 글쓰기 기능 추가'

2. git push origin feature-FE-post
3. git checkout feature-FE
4. git pull origin feature-FE
5. git merge feature-FE-post
6. 충돌 해결
7. git add .
8. git commit -m 'feature-FE-post 브랜치와 feature-FE 브랜치 병합'
9. git push origin feature-FE
10. 깃랩 머지 성공 확인
---
## merge 후 flow
```
깃랩에서 충돌 발생한 브랜치는 'merge 후 브랜치 delete'에 체크했어도 자동으로 사라지지 않음
수동으로 원격에서 브랜치 삭제
병합된 브랜치기준으로 새로 브랜치 생성
로컬에서 fetch 후 원격에서 생성한 작업브랜치로 checkout
(만약 동일한 이름으로 로컬에 브랜치가 존재 할 경우, 삭제 후 진행)
만약 다른사람이 새로운 패키지를 설치했었다면, 다시 yarn install 후 작업 
```
- 예시
> 새로 작업할 브랜치를 feature-FE-login 으로 가정하겠습니다.
1. git fetch
2. git checkout feature-FE-login
3. yarn install
4. 작업