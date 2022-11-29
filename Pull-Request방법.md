# Pull Request방법입니다! 
- 아예 git을 모르는 기준으로 진행하겠습니다.
- 기본적으로 git은 설치를 하셔야 합니다.

## 준비
1. 자신의 원격 리포지토리로 `fork`를 하세요
- ![fork](https://user-images.githubusercontent.com/24247768/204518054-1624d6e7-22f9-415e-a22b-3e1a1891758c.png)

2. fork한 원격리포지토리의 주소를 복사합니다.
- ![깃주소](https://user-images.githubusercontent.com/24247768/204519125-8e6f4e67-8b00-4831-b3d4-f4fb1dd9ad5d.png)
    - 깃주소를 복사하세요

3. 복사한 주소로 내컴퓨터에 clone 합니다.
- 터미널을 열어서 아래의 명령어를 실행하면 명령어를 실행한 위치에 git의 작업폴더가 생깁니다.
```sh
git clone 깃주소
```

4. 작업폴더내에 자신의 작업물을 저장할 폴더를 하나 만드세요
- ![폴더만들기](https://user-images.githubusercontent.com/24247768/204522191-eec01c4e-9f47-44a0-a579-08cbb0722f3a.png)
   - 예)sjb라는 폴더를 만듭니다.

## pull request하기
1. 위에서 만든 자신의 폴더에 자신이 작성한 코드를 올립니다.
- ![image](https://user-images.githubusercontent.com/24247768/204523596-e9cfb48b-d15a-4e8f-ad31-73e263290619.png)

2. push를 해줍니다.
- add명령으로 commit할 파일들을 선택, commit해주고 push를 해줍니다.
   - `.`은 모든 파일을 선택한다.

```sh
git add .
git commit -m "메시지"
git push origin main
```

3. pull request를 원본 리포지토리의 master로 요청을 합니다.
- ![image](https://user-images.githubusercontent.com/24247768/204526783-6dec14b6-15cf-4b76-babf-cf0a6ee5cd04.png)

4. 열심히 리뷰를 합시다.
- 다같이 리뷰하기전까지 혼자 merge하지 않습니다.











3. 