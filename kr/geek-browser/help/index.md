# Geek Browser — 키와 명령

[← Geek Browser](/geek-browser/)

## 소개
Geek Browser는 키보드로 조작하는 아이패드용 전체 화면 브라우저입니다. Vim 방식의 키를 쓰고, 주소 막대 안에 AI 에이전트가 있습니다. 이 페이지는 1.8 버전의 기본 키와 명령을 정리한 것입니다. 모든 키는 설정 › 키보드에서 바꿀 수 있고, 한 명령에 키를 여러 개 줄 수 있으며, 사이트마다 따로 키를 정할 수 있습니다.

창 아래의 도움말 막대가 지금 모드에서 쓸 수 있는 키를 보여 줍니다. <kbd>?</kbd> 또는 <kbd>⌘/</kbd>로 숨깁니다.

  ![Geek Browser](/geek-browser/img/01-link-hints.jpg)

## 키
### 스크롤
| 키 | 동작 |
|:--|:--|
| <kbd>j</kbd> / <kbd>k</kbd> | 아래로 / 위로 스크롤 |
| <kbd>h</kbd> / <kbd>l</kbd> | 왼쪽 / 오른쪽으로 스크롤 |
| <kbd>d</kbd> / <kbd>u</kbd> | 반 페이지 아래로 / 위로 |
| <kbd>⌃F</kbd> / <kbd>⌃B</kbd>, <kbd>space</kbd> / <kbd>⇧space</kbd> | 한 페이지 아래로 / 위로 |
| <kbd>g</kbd> <kbd>g</kbd> / <kbd>⇧G</kbd> | 페이지 맨 위 / 맨 아래 |
| <kbd>m</kbd> / <kbd>⇧Y</kbd> | 확대 / 100%로 되돌리기 |
| <kbd>⌘=</kbd> / <kbd>⌘-</kbd> / <kbd>⌘0</kbd> | 글자 크게 / 작게 / 기본 |
| <kbd>/</kbd> 또는 <kbd>⌘F</kbd> | 페이지에서 찾기. <kbd>n</kbd> / <kbd>⇧N</kbd>으로 다음 / 이전 결과 |

### 링크
| 키 | 동작 |
|:--|:--|
| <kbd>f</kbd> | 링크마다 글자를 붙이고, 그 글자를 치면 엽니다 |
| <kbd>⇧F</kbd> | 같은 동작, 새 탭에서 열기 |
| <kbd>n</kbd> / <kbd>⇧N</kbd>, <kbd>tab</kbd> / <kbd>⇧tab</kbd> | 다음 / 이전 링크 |
| <kbd>return</kbd> / <kbd>⌘return</kbd> | 링크 열기 / 백그라운드 탭에서 열기 |
| <kbd>a</kbd> / <kbd>s</kbd> / <kbd>⇧S</kbd> | 포인터 아래를 클릭 / 새 탭에서 / 개인정보 보호 탭에서 |
| <kbd>i</kbd> | 첫 입력 칸에 포커스 |

### 이동
| 키 | 동작 |
|:--|:--|
| <kbd>⌘L</kbd> | 주소 막대 |
| <kbd>o</kbd> 또는 <kbd>⌘⇧E</kbd> | AI 에이전트에게 묻기 |
| <kbd>:</kbd> | 명령 팔레트 |
| <kbd>⇧H</kbd> 또는 <kbd>b</kbd> / <kbd>⇧L</kbd> | 뒤로 / 앞으로 |
| <kbd>r</kbd> 또는 <kbd>⌘R</kbd> | 새로 고침 |
| <kbd>g</kbd> <kbd>u</kbd> / <kbd>g</kbd> <kbd>⇧U</kbd> | 주소에서 한 단계 위로 / 사이트 첫 화면으로 |
| <kbd>y</kbd> <kbd>y</kbd> | 주소 복사 |
| <kbd>esc</kbd> 또는 <kbd>`</kbd> | 일반 모드로 돌아가기 |

### 탭
| 키 | 동작 |
|:--|:--|
| <kbd>t</kbd> 또는 <kbd>⌘T</kbd> | 새 탭 |
| <kbd>x</kbd> 또는 <kbd>⌘W</kbd> | 탭 닫기 |
| <kbd>⇧Z</kbd> 또는 <kbd>⌘Z</kbd> | 닫은 탭 다시 열기 |
| <kbd>q</kbd> / <kbd>w</kbd>, <kbd>⌘⇧[</kbd> / <kbd>⌘⇧]</kbd> | 이전 / 다음 탭 |
| <kbd>⌘1</kbd> … <kbd>⌘9</kbd> | 1 … 9번 탭 |
| <kbd>g</kbd> <kbd>0</kbd> / <kbd>g</kbd> <kbd>$</kbd> | 첫 탭 / 마지막 탭 |
| <kbd><</kbd> <kbd><</kbd> / <kbd>></kbd> <kbd>></kbd> | 탭을 왼쪽 / 오른쪽으로 옮기기 |
| <kbd>y</kbd> <kbd>t</kbd> | 탭 복제 |
| <kbd>g</kbd> <kbd>w</kbd> | 탭 그룹 목록. <kbd>g</kbd> <kbd>]</kbd> / <kbd>g</kbd> <kbd>[</kbd>로 다음 / 이전 그룹 |
| <kbd>⌘B</kbd> / <kbd>⌘Y</kbd> | 탭 목록 / 방문 기록 |
| <kbd>⌘M</kbd> | 개인정보 보호 모드 켜기 / 끄기 |
| <kbd>⌘N</kbd> | 새 창 |
| <kbd>⌘⌥1</kbd> … <kbd>⌘⌥9</kbd> | 1 … 9번 북마크 |
| <kbd>⌘,</kbd> | 설정 |

## 링크
<kbd>f</kbd>를 누르면 화면의 링크, 버튼, 입력 칸마다 글자가 붙습니다. 그 글자를 치면 열리고, <kbd>⇧F</kbd>로 시작하면 새 탭에서 열립니다. <kbd>n</kbd>과 <kbd>⇧N</kbd>은 강조 표시를 링크 하나씩 옮기고, <kbd>return</kbd>이 강조된 링크를 엽니다. 동작 방식은 Vimlike와 같고, 설정 › 링크에서 글자와 숫자 중 무엇을 쓸지, 어떤 문자를 쓸지 고릅니다.

## 비주얼 모드
<kbd>v</kbd>는 Vim 이동 키로 글자를 선택하고, <kbd>⇧V</kbd>는 줄 단위로 선택합니다. 모드 안에서는:

| 키 | 동작 |
|:--|:--|
| <kbd>h</kbd> <kbd>l</kbd> / <kbd>k</kbd> <kbd>j</kbd> | 한 글자 / 한 줄 |
| <kbd>w</kbd> <kbd>b</kbd> <kbd>e</kbd> | 다음 단어, 이전 단어, 단어 끝 |
| <kbd>(</kbd> <kbd>)</kbd> / <kbd>{</kbd> <kbd>}</kbd> | 문장 / 문단 단위로 앞뒤 이동 |
| <kbd>0</kbd> <kbd>$</kbd> | 줄의 처음 / 끝 |
| <kbd>f</kbd><i>x</i> <kbd>t</kbd><i>x</i>, <kbd>;</kbd> <kbd>,</kbd> | 줄에서 다음 <i>x</i>까지, 그리고 반복 |
| <kbd>/</kbd> | 페이지 어디든 일치하는 곳으로 |
| <kbd>o</kbd> | 선택 영역에서 움직이는 쪽 바꾸기 |
| <kbd>y</kbd> | 복사하고 나가기 |
| <kbd>:</kbd> | 선택한 글을 AI 에이전트에게 넘기기 |
| <kbd>esc</kbd> | 나가기 |

  ![Visual mode](/geek-browser/img/10-visual-mode.jpg)

## AI
<kbd>o</kbd>를 누르면 주소 칸이 페이지에 대한 질문 칸이 되고, <kbd>return</kbd>으로 보냅니다. 진행 중인 작업은 주소 칸 오른쪽 끝에 한 줄로 보이고, 승인 요청과 답변은 주소 칸 아래로 시트가 내려옵니다. 설정 › AI에서 제공자(키 없이 쓰는 Apple Intelligence, 또는 직접 넣은 키로 Claude, OpenAI, Gemini, DeepSeek)와 AI를 주소 막대에서 열지 사이드 패널에서 열지를 고릅니다.

| 키 | 동작 |
|:--|:--|
| <kbd>return</kbd> | 질문 보내기. 끝난 작업에서는 답변 다시 펼치기 |
| <kbd>tab</kbd> | <code>:명령</code> 자동 완성 |
| <kbd>@</kbd> | 열려 있는 다른 탭을 질문에 포함 |
| <kbd>y</kbd> / <kbd>n</kbd> | 에이전트의 승인 요청을 허용 / 건너뛰기 |
| <kbd>c</kbd> / <kbd>r</kbd> | 답변 복사 / 다시 묻기 |
| <kbd>o</kbd> | 이어서 묻기 |
| <kbd>p</kbd> | 대화를 사이드 패널에 고정 |
| <kbd>esc</kbd> | 작업 중지, 또는 답변 닫기 |

  ![AI](/geek-browser/img/06-agent-answer.jpg)

## 명령
<kbd>:</kbd>가 명령 팔레트를 엽니다. 치는 대로 명령과 그 키를 보여 주고, 저장한 AI 명령이 맨 위에 옵니다. 같은 명령을 AI 질문 칸에서도 쓸 수 있습니다.

  ![Commands](/geek-browser/img/02-command-palette.jpg)

### 브라우저
| 명령 | 동작 |
|:--|:--|
| <code>:open &lt;url&gt;</code> | 이 탭에서 페이지 열기 |
| <code>:search &lt;단어&gt;</code> | 웹 검색 |
| <code>:tab list &#124; new &#124; open n &#124; close n</code> | 탭 목록 보기, 열기, 닫기 |
| <code>:tabmove +1 &#124; -1 &#124; n &#124; $</code> | 이 탭 옮기기 |
| <code>:group [name &#124; save &#124; new &#124; move &#124; delete name]</code> | 이 창의 탭 그룹 바꾸기 |
| <code>:set &lt;옵션&gt;=&lt;값&gt;, :get &lt;옵션&gt;</code> | 설정 바꾸기 / 읽기. 예: <code>:set darkmode=true</code> |
| <code>:adblock [off &#124; on]</code> | 이 사이트에서 차단되는 것 보기, 광고 허용 / 차단 |
| <code>:source, :headers, :cookies</code> | 페이지의 HTML, HTTP 헤더, 쿠키 |
| <code>:javascript &lt;코드&gt;</code> | 페이지에서 자바스크립트 실행 |
| <code>:ping &lt;호스트&gt;, :ifconfig</code> | 호스트에 ping, 네트워크 주소 보기 |
| <code>:version</code> | 앱 버전 |

### AI
| 명령 | 동작 |
|:--|:--|
| <code>:compare [@탭 …]</code> | 이 페이지를 다른 탭과 비교 |
| <code>:digest</code> | 열린 탭 전체를 보고서 하나로 요약 |
| <code>:tidy</code> | 중복된 탭과 빈 탭 닫기 |
| <code>:save &lt;단축어&gt;, :cmds</code> | 마지막 요청을 명령으로 저장 / 저장한 명령 목록 |
| <code>:new, :clear, :retry, :copy</code> | 새 대화, 지우기, 다시 실행, 답변 복사 |
| <code>:chats [n &#124; clear]</code> | 저장된 대화 |
| <code>:export</code> | 대화를 보고서로 열기 |
| <code>:model [제공자]</code> | 이 대화의 모델 바꾸기 |
| <code>:cost</code> | 쓴 토큰과 비용 |
| <code>:memory, :remember &lt;메모&gt;, :forget</code> | 이 사이트에 대해 기억하는 것 |
| <code>:allow, :ask, :deny [그룹]</code> | AI가 묻지 않고 해도 되는 일 정하기 |
| <code>:help</code> | 명령 목록 |

### 사이트 키
| 명령 | 동작 |
|:--|:--|
| <code>:keys</code> | AI가 이 사이트에 맞는 키를 제안 |
| <code>:clean</code> | 이 페이지의 광고와 군더더기 숨기기 |
| <code>:repair</code> | 사이트가 바뀐 뒤 키의 대상을 다시 찾기 |

## 사이트 팩
사이트 팩은 한 웹사이트에 전용 키를 주고, 때로는 방해되는 요소를 숨기는 서명된 파일 하나입니다. 팩은 Vimlike의 카탈로그에서 오고, 자바스크립트를 담지 않으며, 쓸 때마다 서명을 확인합니다. 주소 칸 오른쪽 끝의 버튼이 지금 사이트의 팩을 보여 주고, <kbd>g</kbd> <kbd>k</kbd>로 페이지의 요소 하나에 키를 줍니다. 설정 › 웹사이트에는 사이트별로 직접 정한 키, 스크립트, CSS가 있고, Vimlike에서 내보낸 설정을 가져올 수 있습니다.

---
<sub>[English](/geek-browser/help) | Korean</sub>
