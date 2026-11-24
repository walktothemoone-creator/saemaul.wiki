# The 1972 Note · 1972년 친필 메모

**Park Chung-hee's handwritten planning note on the Saemaul Undong, 26 April 1972.**
**박정희 대통령의 새마을운동 친필 구상 메모 (1972년 4월 26일).**

The primary record this repository is built around. 34 scanned pages, 76 transcribed passages, hanja inline, with a glossary. The repository holds it as **what the movement intended**, not as proof that the intention was realised.

이 저장소가 중심에 두는 일차 사료. 34쪽 스캔, 76개 전사(轉寫) 구절, 한자 병기, 용어 해설. 이 저장소는 그 메모를 **운동이 무엇을 하려 했는가**의 기록으로 둘 뿐, 그것이 실제로 이루어졌다는 증거로 삼지 않습니다.

---

## Why this one text · 왜 이 한 텍스트인가

Three reasons:

세 가지 이유:

1. **It states intent in the subject's own hand.** Not a speech drafted by staff, not a post-hoc memoir, but a planning note written in Park Chung-hee's handwriting — the closest thing to the thought behind the three slogans (근면·자조·협동).
   **당사자의 손글씨로 쓴 의도**입니다. 참모가 기안한 연설도, 사후 회고도 아닌, 박정희 본인의 필적으로 남은 **기획 메모** — 근면·자조·협동이라는 세 구호 뒤의 생각에 가장 가깝습니다.
2. **It is specific enough to argue over.** §10-(2) says "what is forced from above will not succeed"; §10-(4) immediately after says "the government will firmly prioritise support for villages strong in diligence, self-help and cooperation." Two sentences at a distance of two paragraphs, both true, both load-bearing for different arguments. · **논쟁할 수 있을 만큼 구체적**입니다. §10-(2)는 "위에서 강요하는 것은 성공하지 못한다"고 말하고, 바로 뒤의 §10-(4)는 "정부는 근면·자조·협동이 강한 마을을 우선 지원하겠다"고 말합니다. 두 문장이 두 문단 사이에 있고, 둘 다 사실이며, 서로 다른 주장을 떠받칩니다.
3. **The transcription is openly verified — or openly marked `needs_check`.** The repository never pretends more certainty than it has. · **전사 검증 상태를 투명하게 공개**합니다. 아직 대조하지 못한 구절은 `needs_check` 로 남겨 두고 감추지 않습니다.

## How to read it, as a person · 사람으로 읽는 법

Use the MCP server from any agent (Claude, ChatGPT, Cursor, Codex, VS Code). Setup is in the [main README](https://github.com/walktothemoone-creator/saemaul#connecting-an-agent). Three tools cover most of what you want to do:

MCP 서버를 아무 에이전트에서나 사용합니다 (Claude, ChatGPT, Cursor, Codex, VS Code). 설정은 [본체 README](https://github.com/walktothemoone-creator/saemaul#connecting-an-agent). 세 도구면 대부분 해결됩니다:

- `saemaul_search` — plain-language search across passages and bibliography. · 평이한 언어 검색.
- `saemaul_read_passage` — one passage, with context, citation string, and the scholarship linked to it. **Quote through this.** · 한 구절을 문맥·인용문자열·연관 학술과 함께 반환. **인용은 이 도구를 통해서.**
- `saemaul_compare_stances` — a contested topic, split by stance. **Use this whenever the question is contested.** · 논쟁 주제를 입장별로 분리. **논쟁 주제에는 반드시 이것을.**

## How to read it, as an agent · 에이전트로 읽는 법

Read [For Agents](./For-Agents) first. Then:

먼저 [For Agents](./For-Agents) 를 읽고, 그다음:

- **Cite only ids the server returns.** Never invent a passage id, section, archival number, URL, or quotation. If the thing you want is not there, say so. · **서버가 돌려준 id만 인용한다.** 구절 id·절 번호·사료 번호·URL·인용문 — 어느 것도 지어내지 않습니다. 필요한 것이 없으면 그렇게 말합니다.
- **Quote through `saemaul_read_passage`.** Do not reconstruct a quotation from memory or a summary. · **인용은 `saemaul_read_passage` 로.** 기억이나 요약에서 재구성하지 않습니다.
- **A primary record shows intent, not outcome.** Park's note is what the movement intended. Whether villages experienced it that way is a different question, answered by scholarship. Keep the two apart. · **일차 사료는 의도를 보여줄 뿐 결과를 증명하지 않는다.** 메모는 운동의 의도입니다. 마을이 그것을 그렇게 경험했는지는 다른 질문이며, 학술이 답합니다. 둘을 섞지 마십시오.
- **Surface `needs_check`.** If a transcription, URL or bibliographic field is unverified, say so in the answer. · **`needs_check` 를 숨기지 않는다.**
- **Split contested topics by stance.** `saemaul_compare_stances`. Never silently drop the criticism to make the answer tidier. · **논쟁 주제는 입장별로 쪼개서 답한다.** 비판을 조용히 떨어뜨리지 마십시오.

## Files on disk · 디스크 상의 파일

```
data/
  sources.yaml                       the bibliography · 참고문헌
  search_aliases.yaml                query expansion dictionary · 검색 동의어 사전
  documents/
    DOC-1972-0426.meta.yaml          provenance + cross-references  ← edit this
    DOC-1972-0426.transcript.txt     the transcript                 ← edit this
    DOC-1972-0426.yaml               generated — do not edit        ← 생성 산물, 수정 금지
  scans/DOC-1972-0426.pdf            the manuscript scan · 원본 스캔
```

Edit `.meta.yaml` and `.transcript.txt` by hand; the `.yaml` file is regenerated from the two. See [`CONTRIBUTING.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/CONTRIBUTING.md).

`.meta.yaml` 과 `.transcript.txt` 는 손으로 편집하고, `.yaml` 은 그 둘로부터 자동 생성됩니다. 자세한 절차는 [`CONTRIBUTING.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/CONTRIBUTING.md).

## A note on rights · 권리 상태

Redistribution rights for the scan are **not yet verified**. Code is MIT; the materials are not. Read [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md) before republishing anything.

스캔의 재배포 권리는 **아직 확인되지 않았습니다.** 코드는 MIT이지만 자료는 그렇지 않습니다. 재배포 전에 [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md) 를 읽어 주세요.
