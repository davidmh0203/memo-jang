# Memo Jang — 메모 CRUD

**메모를 작성·조회·수정·삭제하며 HTTP API와 화면의 연결을 익히는 웹 앱입니다.**

## 해결하려는 문제와 접근

| 문제 | 구현 방식 |
| --- | --- |
| 화면에서 바꾼 내용을 서버 상태에 반영하기 | fetch 요청으로 메모 API를 호출 |
| 각 메모를 찾아 변경·삭제하기 | 문자열 id와 content를 가진 Memo 모델 사용 |

## 기술 스택

Python · FastAPI · Pydantic · HTML · JavaScript

## 주요 기능과 코드

- `main.py`: `POST/GET /memos`, `PUT/DELETE /memos/{memo_id}`
- `static/index.html`, `static/app.js`: 메모 화면과 API 요청
- `fly.toml`, `Dockerfile.txt`: 배포 관련 설정 자료

## 실행 방법

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi 'uvicorn[standard]'
uvicorn main:app --reload
```

`http://localhost:8000`에서 화면을, `/docs`에서 API 명세를 확인합니다.

## 현재 구현 범위

메모는 프로세스 메모리의 리스트에 저장되어 서버 재시작 시 사라집니다. 인증과 DB 영속 저장은 없습니다. 수정 API는 경로 id 대신 요청 본문의 id를 사용합니다.
