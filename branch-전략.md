![image](https://github.com/team-sniff/sniff-client/assets/81559230/3dd46416-2ce1-4274-b945-eacadc02ec3f)

# 1. master
리얼환경에 배포되는 브랜치

## 네이밍
`master`

## 관리
`develop`, `hotfix` 브랜치에 대해 테스트가 완료되면 `master`로 merge 후 배포  
배포 후 버전 태깅  
`master`브랜치에 바로 커밋, 추가 생성 및 삭제 불가

# 2. develop
개발용으로 사용되는 브랜치

## 네이밍
`develop`

## 관리
배포가 필요할때 `master`로 merge  
추가 생성 및 삭제 불가

# 3. hotfix
리얼에 바로 수정 배포해야하는 이슈들을 위한 핫픽스 배포용 브랜치  
지금 당장 사용 X

# 4. feature
한 단위의 작업을 진행하기 위해 사용되는 브랜치

## 네이밍
`feature/` 로 시작하고 이후는 각자 개발자가 알아서 정함

## 관리
개발이 완료되면 `develop`, `hotfix` 브랜치에 merge하고 삭제(PR)

# 5. 예외
한번의 commit으로 완료할 수 있는 작은 규모의 작업은 `feature` 브랜치 생성하지 않고 `develop`, `hotfix` 브랜치에 바로 작업