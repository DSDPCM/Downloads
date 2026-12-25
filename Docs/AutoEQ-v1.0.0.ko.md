# AutoEQ v1.0.0 원본 및 검증 기록

| 항목 | 결과 |
| --- | --- |
| AutoEQ 원본 | 8,850개, 원본 스냅샷 `7ae0f56` |
| OPRA 추가 | 48개, 원본 리비전 `65bd1a0bb05c81f56f26cece3bb63324c730a5f5` |
| 카탈로그 | 8,898개, 모든 경로 및 PEQ SHA-256 일대일 대조 통과 |
| ZIP | 1,590,633바이트 |
| ZIP SHA-256 | `a7d86a88aa1bc067b129fcddc420e253df1bc0e42eebc168d5d7915cf42db106` |

첫 버전에는 AutoEQ 원본 8,850개를 바이트 그대로 포함했습니다. OPRA는 oratory1990의 원본에 연결되는 Audeze·HIFIMAN 표준 Harman 오버이어 프로필 48개를 추가했습니다. 프리앰프, 필터 종류·주파수·게인·Q와 원본 PDF 해시를 대조했습니다. OPRA 작성자, 원본 링크, 측정 장비, 라이선스, 변환 설명은 배포 ZIP의 출처 목록과 라이선스 파일에 있습니다. [OPRA 원본 대조 기록](v1.0.0-OPRA-Source-Verification.csv)

패키지의 ZIP 항목 7개와 매니페스트 및 SHA-256 목록을 대조했습니다. 실제 Sound-Processor 로더가 모든 PEQ 구문과 해시를 확인했습니다. 추가 OPRA 48개는 44.1·48·176.4·192 kHz의 192개 FP64 필터 준비·유한 임펄스 응답 시험을 통과했습니다.

- [AutoEQ 원본 스냅샷](https://github.com/jaakkopasanen/AutoEq/tree/7ae0f56)
- [OPRA 원본 스냅샷](https://github.com/opra-project/OPRA/tree/65bd1a0bb05c81f56f26cece3bb63324c730a5f5)
- [매니페스트](../Files/autoeq-manifest.json)
- [SHA-256 목록](../Files/SHA256SUMS.txt)

## 공개 다운로드 확인

인증 정보 없이 릴리즈의 ZIP, 매니페스트, SHA-256 목록을 다운로드해 모두 HTTP 200을 확인했습니다. 고정 태그의 매니페스트와 최신 릴리즈 매니페스트는 바이트 단위로 같습니다. 다운로드한 ZIP 및 매니페스트의 SHA-256은 게시 전 원본과 일치합니다.

공개 URL에서 받은 ZIP을 풀어 Sound-Processor 로더로 재검증했습니다. PEQ 8,898개와 OPRA FP64 시험 192건이 모두 통과했습니다. 이 결과는 공개 다운로드와 데이터 호환성을 확인한 것입니다. STEP 5 앱 자동 설치, 운영 서명, 장애 복구는 구현본에서 별도로 검증합니다.

## 운영 매니페스트 서명

기존 v1.0.0 ZIP과 매니페스트 원본을 그대로 유지하고 [분리 서명](https://github.com/DSDPCM/Downloads/releases/download/autoeq-profiles-v1.0.0/autoeq-manifest.json.sig)을 추가했습니다. 인증 없이 최신 릴리즈에서 매니페스트와 384바이트 서명을 받아 RSA-PSS SHA-256 검증을 통과했습니다.

- 운영 공개키 DER SHA-256: `A3E18550639A797066499DAA21309519465C8AF050856AE7B490B5290AABA89B`
- 분리 서명 SHA-256: `4C13C01FC2CA91605CF0F2A5A62BF69729B8B1A9D45AF7B8D5EB40DBA18D1B80`

## 운영 빌드 시작 검증

운영 공개키를 내장한 Sound-Processor 빌드에서 실제 프로그램 시작을 검증했습니다. 시작 전 활성 설치본이 없고 기존 카탈로그가 8,850개인 상태에서, 앱이 공개 릴리즈로부터 약 3.94초 만에 v1.0.0을 받아 활성화했습니다. 활성 카탈로그는 8,898개(AutoEQ 8,850개, OPRA 48개)였으며 설치된 매니페스트·서명과 내부 파일 7개의 크기·SHA-256이 배포 원본과 일치했습니다.
