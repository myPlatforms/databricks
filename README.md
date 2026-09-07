# Databricks 가이드

Databricks 사용자 가이드 모음 랜딩 허브. GitHub Pages로 서빙됩니다.

**주소**: https://myplatforms.github.io/databricks/

## 가이드 목록

| 가이드 | 형식 | 레포 | 상태 |
|--------|------|------|------|
| 워크스페이스 배포 | reveal.js 슬라이드 | [databricks-workspace-guide](https://github.com/myPlatforms/databricks-workspace-guide) | 공개 |
| Lakebase 실습 | 문서형 스크롤 | (준비중) | 준비중 |
| 비용 최적화 | 문서형 스크롤 | [databricks-cost-optimization](https://github.com/myPlatforms/databricks-cost-optimization) | 공개 |

## 구조

허브는 카탈로그(랜딩) 역할만 하고, 각 가이드는 독립 레포로 배포됩니다.
카드 링크는 `myplatforms.github.io/<guide>/` 하위 경로를 가리킵니다.

## 로컬 미리보기

```bash
open index.html
```

단일 정적 HTML이라 빌드 스텝이 없습니다. `main` 브랜치 루트에서 GitHub Pages가 직접 서빙합니다.
