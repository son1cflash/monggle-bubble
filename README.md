# 몽글 버블팡

친구들이랑 하는 버블슈팅 게임이에요. `index.html` 파일 하나로 돌아가요.

## 내가 그린 캐릭터로 바꾸기
1. 그림을 정사각형 png로 저장해서 `images` 폴더에 넣어요. (예: `images/hamster.png`)
2. `index.html`을 열어서 맨 위쪽 `CHARACTERS` 부분을 찾아요.
3. 바꾸고 싶은 캐릭터의 `image: ""` 칸에 경로를 적어요. → `image: "images/hamster.png"`
4. 이름(`name`)이나 색(`color`)도 마음대로 바꿔도 돼요.

## 조작
- 마우스/손가락으로 끌어서 조준, 놓으면 발사
- 왼쪽 아래 작은 캐릭터를 누르면 다음 캐릭터와 순서 바꾸기
- 키보드: ← → 조준, 스페이스 발사, S 바꾸기

## GitHub Pages로 올리기
저장소에 이 폴더 내용을 올리고, Settings → Pages에서 `main` 브랜치를 선택하면
`https://<아이디>.github.io/<저장소이름>/` 주소로 친구들이 들어와서 할 수 있어요.
