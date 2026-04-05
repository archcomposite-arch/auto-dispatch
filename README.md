# Auto Dispatch

컴퓨터를 꺼도 GitHub Actions에서 자동으로 실행되는 워크플로우

## 사용법

### 웹사이트 배포
```bash
gh workflow run deploy-site.yml
```

### 데이터 처리
```bash
gh workflow run data-process.yml -f task=데이터-분석 -f output_format=json
```

### 실행 결과 확인
```bash
gh run list
gh run view <run-id>
```
