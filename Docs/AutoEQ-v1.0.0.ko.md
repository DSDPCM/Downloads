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
