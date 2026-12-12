# Philosophy-Crossroads (사유의 갈림길)

Unciv용 철학 문화 테크트리 확장 모드입니다. 문화를 축적해 55개 철학을 채택하고, 영구 능력을 얻으며, 23개 철학 시설과 6개 소모형 철학 유닛을 통해 문명을 발전시키는 구조를 제공합니다.

## 기준 버전과 규칙

- 지원 기준 Unciv 버전: `5.0.6` (커밋 `40335c99896927593a87f0556fadd7628a3c417e`)
- 기본 규칙셋: `Civ V - Gods & Kings` 기반 확장 모드 (`isBaseRuleset: false`)
- 기본 문명, 과학 기술, 자원, 전투, 기존 사회정책은 유지됩니다.
- 정책 비용은 Unciv 엔진의 기본 사회정책 비용 공식을 그대로 따릅니다.
- 선택형 정치 노선(파시즘, 사회적 아나키즘, 권위주의적 사회주의)은 기본 패키지에 포함하지 않았습니다.

## 구성 요약

- 8개 철학 분기, 55개 실질 철학 정책 (보조 더미 개방 정책 0개, 분기 완성 보너스 없음)
- 23개 철학 시설 (도시당 1개, 세계철학포럼만 국가 불가사의로서 문명당 1개)
- 6개 비전투 철학 유닛 (생산과 구매 불가, 철학 최초 채택 시 1회 지급, 소모형 행동)
- 2개 복수 보상 이벤트 (비판철학자 문화 400과 과학 200 동시 지급, 비교철학자 문화 800과 금 300 동시 지급)
- 한국어 번역 및 철학 설명 (`jsons/translations/Korean.properties`)

## 게임 수치 안내

이 모드의 과학, 문화, 금, 생산, 식량, 행복 수치는 철학 사상의 현실적 우열이나 실제 경제 효과를 뜻하지 않으며, 게임 안에서 경로별 역할을 나누기 위한 밸런스 설정입니다.

## 설치 방법

### 1. ZIP 파일로 수동 설치

1. `Philosophy-Crossroads.zip` 압축을 풉니다.
2. 압축을 푼 `Philosophy-Crossroads` 폴더(안에 `jsons` 폴더가 바로 있어야 함)를 Unciv의 `mods` 폴더 안에 복사합니다.
   - Windows/Linux/macOS 데스크톱: Unciv 실행 파일 옆 `mods/Philosophy-Crossroads`
   - Android: Unciv 설정의 모드 가져오기 또는 앱 데이터 `mods/Philosophy-Crossroads`
3. Unciv를 다시 열고 새 게임 설정에서 `Civ V - Gods & Kings` 규칙셋을 선택한 뒤 확장 모드 목록에서 `Philosophy-Crossroads`를 켭니다.

### 2. GitHub 저장소 주소로 설치

1. 새 GitHub 저장소를 만들고, 저장소 최상위에 `jsons` 폴더가 바로 보이도록 이 폴더의 내용물(`jsons/`, `README.md` 등)을 업로드합니다. 바깥 프로젝트 폴더 전체나 ZIP 파일 하나만 올리면 Unciv가 인식하지 못합니다.
2. Unciv의 모드 메뉴에서 `Download mod from URL`을 누르고 GitHub 저장소 주소를 입력합니다.
