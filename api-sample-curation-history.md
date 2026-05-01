# Sample Curation Endpoint

> Status: deprecated. `/api/v1/curated-posts` 샘플 API는 백엔드 고도화 과정에서 제거되었고, 현재 공개 조회 API는 `/api/v1/public/posts`와 관련 taxonomy endpoint를 사용한다.

## Endpoint

- Method: `GET`
- Path: `/api/v1/curated-posts`

## Purpose

초기 프론트 연동 전까지 사용했던 샘플 큐레이션 데이터 API의 이력을 남긴다.

## Response Fields

- `id`
- `title`
- `source`
- `topic`
- `summary`
- `readingTime`
- `freshness`
- `highlight`

## Current Notes

- 현재 구현에서는 제거되었다.
- 실제 공개 조회는 `/api/v1/public/posts`, `/api/v1/public/filters`, 기업/태그 taxonomy endpoint를 사용한다.

