<p align="center">
  <img src="./assets/icon.png" alt="LiquidGlass Logo" width="112" />
</p>

<h1 align="center">LiquidGlass</h1>

<p align="center">
  <strong>Codex, Grok Bot, Obsidian, Telegram에 같은 리퀴드 글래스 외관을 입혀 주는 Windows 도구 (<code>v3.3.44</code>)</strong>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md"><strong>한국어</strong></a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.44/LiquidGlass.exe"><strong>⬇ LiquidGlass.exe 다운로드</strong></a>
</p>

> [!NOTE]
> **미리보기 안내**
> 아래 Grok Bot과 Codex 화면은 이번 버전의 실제 테마 스타일과 예시 문구로 렌더링한 것입니다.

---

## v3.3.44 릴리스 노트

**LiquidGlass v3.3.44**는 네 가지 앱을 맑은 리퀴드 글래스 스타일 하나로 맞추고, 라이트와 다크 모드를 함께 전환합니다.

### 주요 변경 사항

1. **더 깔끔한 Grok Bot 채팅**: 입력창과 답장 미리보기를 개선하고, 채팅 본문과 사이드바 미리보기에 잘못 씌워지던 말풍선과 긴 글이 테두리를 벗어나는 문제를 고쳤습니다.
2. **알아보기 쉬운 Codex 표**: 표가 잘못 물들던 문제를 고쳤습니다. 상태가 바뀌면 색도 함께 바뀌어 통과, 일부 통과, 실패를 한눈에 구분할 수 있습니다.
3. **더 안정적인 연결**: 페이지 탐색 루프가 너무 일찍 다시 시작되어 짧은 연결이 몰리던 문제를 고쳤습니다.
4. **부드러운 테마 연동**: 라이트와 다크 연동 전환, 여러 Obsidian 보관함 사이의 그래프 전환을 개선했습니다.
5. **더 믿을 수 있는 업데이트**: 앱, 파일 속성, 업데이트 목록의 버전 번호를 통일하고 업데이트 실패 후 복구를 개선했습니다.

### 스크린샷

<p align="center">
  <img src="./assets/demo-light.png" alt="라이트 모드" width="780" /><br/>
  <sub><b>라이트 모드</b> · 차가운 은회색의 투명한 유리</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="다크 모드" width="780" /><br/>
  <sub><b>다크 모드</b> · 차분한 어두운 바탕 위의 섬세한 유리 층</sub>
</p>


### 참고

- 처음 연결할 때 LiquidGlass가 Codex와 Grok Bot을 다시 시작할 수 있으니 먼저 작업을 저장하세요.
- 트레이 메뉴는 현재 중국어 간체만 지원합니다.
- 이 저장소는 빌드된 프로그램만 제공하며 소스 코드는 포함하지 않습니다.

---

## 기능과 사용법

### 1. Codex와 내장 브라우저

Codex 기본 창과 내장 브라우저에 통일된 리퀴드 글래스 스타일을 적용하고 배경에 Obsidian 그래프를 표시합니다.

### 2. Grok Bot

사이드바, 말풍선, 입력창, 제목 표시줄을 같은 유리 색감으로 바꿉니다.

### 3. Obsidian

등록된 보관함에 유리 외관 스타일과 그래프 연결 플러그인을 추가하며 노트 내용은 바꾸지 않습니다.

### 4. Telegram

같은 유리 색감의 Telegram 테마를 만들고 채팅 배경은 단정하게 유지합니다.

### 5. 라이트와 다크

트레이의 외관 메뉴에서 라이트, 다크 또는 Windows 설정을 고르면 앱들이 함께 바뀝니다.

### 6. 원클릭 업데이트

트레이에서 업데이트 확인을 누르고 승인하면 다운로드, 검증, 교체, 재시작을 자동으로 처리합니다.

---

## 빠른 사용표

| 하려는 일 | 방법 |
| --- | --- |
| 시작 | `LiquidGlass.exe`를 두 번 클릭하면 시스템 트레이에서 실행됩니다 |
| 연결 상태 확인 | 트레이 메뉴를 엽니다. ● 연결됨, ○ 연결 안 됨 |
| 라이트 또는 다크 전환 | 트레이 메뉴 → 外观 (외관) |
| Telegram 테마 파일 찾기 | 트레이 메뉴 → Telegram |
| 새 버전으로 업데이트 | 트레이 메뉴 → 检查更新 (업데이트 확인) |
| 종료 | 트레이 메뉴 → 退出 (종료) |

---

## 설치와 시작하기

### 방법 1: 내려받아 바로 실행

1. [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.44)에서 `LiquidGlass.exe`를 내려받습니다.
2. 고정된 폴더에 넣고 두 번 클릭해 실행합니다.
3. Codex, Grok Bot, Obsidian 또는 Telegram을 열면 LiquidGlass가 자동으로 연결합니다.

### 방법 2: 기존 사용자는 원클릭 업데이트

이미 LiquidGlass를 쓰고 있다면 트레이 메뉴에서 检查更新 (업데이트 확인)을 누르면 됩니다.

### 처음 시작하는 3단계

1. **연결 확인**: 트레이 메뉴를 열어 각 앱 앞이 ●인지 봅니다.
2. **외관 선택**: 외관 메뉴에서 라이트, 다크 또는 시스템 설정을 고릅니다.
3. **Telegram 테마 적용**: 트레이에서 테마 파일 위치를 열고 Telegram에서 열어 적용합니다.

---

## 라이선스

LiquidGlass는 MIT 라이선스로 배포됩니다. 전체 내용은 [LICENSE](./LICENSE)를 참고하세요. Codex, Grok Bot, Obsidian, Telegram은 각 소유자의 제품이며 이 도구와 제휴 관계가 없습니다.
