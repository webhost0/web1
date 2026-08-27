# web1

[KorDoc](https://github.com/chrisryugj/kordoc)를 설치한 저장소입니다.
한국어 문서(HWP 3~5, HWPX, HWPML, PDF, XLS(X), DOCX, 이미지)를 Markdown으로 변환합니다.

## 설치

```bash
npm install
```

Node.js 18 이상이 필요합니다. `kordoc`이 프로젝트 의존성으로 들어 있어
`npm install`만 하면 CLI(`kordoc`)와 MCP 서버(`kordoc-mcp`)가 모두 준비됩니다.

## CLI 사용법

```bash
# 문서 하나를 Markdown으로 출력 (stdout)
npx kordoc 문서.hwp

# 파일로 저장
npx kordoc 문서.hwp -o 문서.md

# 여러 파일을 디렉터리에 저장
npx kordoc *.pdf -d out/

# 스캔 PDF / 이미지 OCR (첫 실행 시 모델 약 18MB 자동 다운로드)
npx kordoc 스캔본.pdf --ocr

# RAG용 구조 청크 JSON
npx kordoc 문서.hwpx --format chunks -o 문서.json
```

전체 옵션은 `npx kordoc --help`로 확인할 수 있습니다.

## MCP 서버

`.mcp.json`에 kordoc MCP 서버가 등록되어 있어, 이 저장소를 여는
MCP 클라이언트(Claude Code 등)에서 바로 사용할 수 있습니다.

```json
{
  "mcpServers": {
    "kordoc": {
      "command": "npx",
      "args": ["-y", "kordoc-mcp"]
    }
  }
}
```

제공 도구: `parse_document`, `detect_format` 등.
직접 실행하려면 `npm run kordoc:mcp` (stdio 방식).

## 참고

- OCR·수식 인식 등 일부 기능은 optional dependency(`sharp`, `onnxruntime-node`,
  `@huggingface/transformers`)에 의존하며, 첫 사용 시 모델을 내려받습니다.
- `npm audit`에 뜨는 high 취약점 5건은 모두 위 optional OCR 의존성 체인
  (`adm-zip`, `sharp`)에서 나옵니다. `npm audit fix --force`는 kordoc을 2.5.2로
  다운그레이드하므로 적용하지 않았습니다.
