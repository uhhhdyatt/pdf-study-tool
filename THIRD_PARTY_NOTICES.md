# 함께 쓰는 라이브러리

`lib/` 폴더의 파일은 이 저장소의 MIT 라이선스가 아니라, 아래 각 라이선스를 따릅니다. 라이선스 원문은 `licenses/` 폴더에 있습니다.

| 파일 | 출처 | 라이선스 |
| --- | --- | --- |
| `lib/pdf.min.js` | [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (`pdfjs-dist`의 legacy 빌드, 고치지 않음) | Apache License 2.0 |
| `lib/pdf.worker.min.js` | PDF.js 3.11.174 legacy 빌드의 worker를 고친 파일 (아래 참고) | Apache License 2.0 |
| `lib/stdfonts.json` | PDF.js에 들어 있는 Foxit 표준 글꼴(`standard_fonts`)을 base64로 묶은 파일 | Foxit 글꼴 라이선스 (`licenses/foxit-fonts.txt`) |
| `lib/cmaps.json` | PDF.js에 들어 있는 Adobe CMap(`cmaps`)을 base64로 묶은 파일 | BSD 3-Clause (`licenses/adobe-cmaps.txt`) |
| `lib/katex.min.js`, `lib/katex.min.css`, `lib/fonts/` | [KaTeX](https://github.com/KaTeX/KaTeX) 0.16.11 | MIT |
| `lib/marked.min.js` | [marked](https://github.com/markedjs/marked) 12.0.2 | MIT |
| `lib/purify.min.js` | [DOMPurify](https://github.com/cure53/DOMPurify) 3.5.0 | Apache License 2.0 또는 MPL 2.0 |

## PDF.js worker를 고친 내용

`lib/pdf.worker.min.js`는 원본에서 다음을 바꾼 파일입니다. (Apache License 2.0 제4조에 따른 변경 표시)

- worker가 시작할 때 `{ pageRefs: [...] }` 메시지를 받으면, 쪽마다의 PDF 객체 번호를 기억합니다.
- 쪽을 찾을 때 쪽 트리를 처음부터 훑지 않고 그 번호로 바로 찾습니다. 큰 PDF를 필요한 구간만 읽어 열 때, 앞쪽 데이터를 모두 받지 않아도 되게 하려는 변경입니다.
- 메시지를 받지 않으면 원본과 같이 동작합니다.

`lib/katex.min.css`는 글꼴 목록에서 woff와 ttf 파일을 빼고 woff2만 남겼습니다.
