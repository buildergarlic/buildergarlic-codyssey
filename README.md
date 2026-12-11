# Nginx 미리보기 서버

`app/index.html`을 로컬 브라우저에서 확인할 수 있는 작은 정적 웹 서버입니다. Docker를 실행한 뒤 저장소 최상위 폴더에서 다음 명령을 사용하세요.

```sh
docker build -t local-web-preview .
docker run --rm -p 127.0.0.1:8080:80 local-web-preview
```

[로컬 미리보기](http://127.0.0.1:8080/)를 열면 현재 페이지가 보입니다. 종료하려면 터미널에서 `Ctrl+C`를 누르세요. HTML을 변경한 뒤에는 이미지를 다시 빌드합니다.

기본 포트를 다른 프로그램이 사용 중이라면 `8080`을 빈 포트로 바꾸세요.
