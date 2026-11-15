# 역사 지도 데이터 규격

이 폴더에는 시대별 영토 경계 데이터를 저장합니다. 경계 자료는 출처와 라이선스를 확인한 뒤 추가합니다.

## 권장 구조

- `periods.json`: 시대·연도·설명·레이어 파일 연결
- `layers/`: 시대별 GeoJSON 또는 TopoJSON
- `sources.md`: 출처, 원자료 버전, 라이선스, 가공 내역 및 불확실성

## GeoJSON 속성 규격(권장)

각 Feature의 properties에 다음 필드를 기록합니다.

- `entity_id`: 프로젝트 내 고유 식별자
- `name`: 한국어 표기명
- `name_original`: 원어 표기명
- `entity_type`: empire, kingdom, republic, colony, polity 등
- `valid_from`: 해당 경계가 유효한 시작 연도(기원전은 음수)
- `valid_to`: 해당 경계가 유효한 종료 연도
- `control_type`: direct, tributary, vassal, claimed, sphere_of_influence 등
- `certainty`: high, medium, low
- `source_id`: sources.md에 등록한 출처 식별자
- `notes`: 경계 해석에 필요한 설명

## 중요한 원칙

1. 역사적 영토를 현대 국가의 국경으로 대체하지 않습니다.
2. 직접 지배 영역과 종속국·조공권·영향권을 구분합니다.
3. 경계가 불명확한 경우 임의로 선을 확정하지 않고 불확실성을 표시합니다.
4. 지도 자료마다 원출처, 라이선스, 제작 시점과 수정 내역을 기록합니다.
5. 서로 다른 학설이 있으면 대안 경계 또는 주석을 제공합니다.
