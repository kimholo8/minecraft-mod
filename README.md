# War Disc 모드 (Minecraft 26.4 / Fabric)

## jar 만드는 가장 쉬운 방법 (설치 프로그램 불필요)
1. GitHub 에 새 저장소를 만들고 이 폴더 내용을 그대로 업로드(push)합니다.
2. 저장소의 Actions 탭 -> build 가 끝나면 Artifacts 의 `discmod-jar` 를 받습니다. (압축 안에 discmod-1.0.0.jar)

## 로컬에서 만들려면
JDK 25 + Gradle 9.8 설치 후 이 폴더에서 `gradle build` -> `build/libs/discmod-1.0.0.jar`

## 설치 (랜서버 포함, 모두 동일)
방장과 친구 모두:
1. Fabric Loader 0.20.1 이상으로 26.4 프로필 설치
2. `mods` 폴더에 `fabric-api` (26.4용)와 `discmod-1.0.0.jar` 를 넣기
3. 게임 실행 -> 별도 설정 없이 바로 적용. 모드가 없는 사람은 접속 불가.

원반 받기: 제작대에서 조합하거나 `/give @s discmod:rainbow_disc`
