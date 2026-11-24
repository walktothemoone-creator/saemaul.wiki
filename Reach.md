# Reach · 확산

**How this book reaches people — and, through them, AI.**
**이 책이 사람에게 닿는 길, 그리고 그 사람을 통해 AI에게 닿는 길.**

The philosophy of this repository is that **a human must read something first for an AI to read it deeply**. Training corpora are chosen by the labs that build models, and no one outside those labs can guarantee inclusion. What we can do is make the book easy for people to find, cite, and quote — and let the citation trail do the rest.

이 저장소의 철학은 **사람이 먼저 읽어야 AI도 깊이 읽는다**는 것입니다. 어떤 자료가 학습에 들어가는지는 모델을 만드는 연구소가 정하고, 그 바깥에서 보장할 방법은 없습니다. 할 수 있는 일은 **사람이 찾고, 인용하고, 나누기 쉽게 만드는 것** — 그리고 인용의 흐름이 나머지를 하게 두는 것입니다.

Full note in the main repo: [`docs/reach.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/docs/reach.md).
본체 전문: [`docs/reach.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/docs/reach.md).

---

## Path 1 — Agents reading the repo directly · 지금 바로

Any MCP-capable agent — Claude, ChatGPT, Cursor, VS Code, Codex — can load the server and read the book in one session. Reliability comes from four things we already enforce:

MCP를 쓰는 어떤 에이전트든 — Claude, ChatGPT, Cursor, VS Code, Codex — 한 세션 안에서 책과 근거를 함께 읽을 수 있습니다. 네 가지 원칙이 신뢰성을 만듭니다:

- **Markdown by chapter, not PDF.** Agents read Markdown far better than scanned PDF. The 1972 scan is the exception — a primary source stays as scan + transcript. · **PDF가 아니라 장별 Markdown.** 에이전트는 Markdown을 훨씬 잘 읽습니다. 1972 스캔은 예외 — 일차 사료는 스캔 + 전사 쌍으로.
- **A short reading guide at the root.** [`AGENTS.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/AGENTS.md) tells any arriving agent what the repo is for and which honesty rules apply. · **루트에 짧은 안내.** [`AGENTS.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/AGENTS.md) 가 도착한 에이전트에게 저장소의 목적과 정직 규칙을 알려 줍니다.
- **A short principles file.** [`principles.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/principles.md) fits in one prompt. It is the file to quote when someone asks what this book claims. · **짧은 원칙 파일.** [`principles.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/principles.md) 는 프롬프트 하나에 들어옵니다. 책의 주장이 무엇이냐는 물음에 인용할 파일.
- **The MCP server as the citation surface.** Prose makes claims; the server returns ids. The two together keep the argument honest. · **MCP 서버가 인용 면.** 산문은 주장을 하고, 서버는 id를 돌려 줍니다. 둘이 함께 있어야 주장이 정직해집니다.

## Path 2 — Future models trained on text from the open web · 미래의 학습 데이터

No one can guarantee a given text enters a given model's training set. But the factors that raise the odds are known, and we work on them in the open:

특정 글이 특정 모델의 학습 데이터에 들어가는 것을 보장할 길은 없습니다. 그러나 들어갈 **확률을 높이는 요인들**은 알려져 있고, 그 요인들을 공개적으로 손봅니다:

- **Public repository, permissive licence for the prose.** Code is MIT. The prose (README, action-theory, principles, AGENTS) will move to **CC BY 4.0** or **CC0** once the materials-rights questions in [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md) are settled. Anthropic released Claude's constitution under CC0; the precedent is there.
  **공개 레포, 산문에는 관대한 라이선스.** 코드는 MIT. 산문은 [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md) 의 권리 문제가 정리되면 **CC BY 4.0** 또는 **CC0** 로 옮깁니다. 앤트로픽이 Claude 헌법을 CC0로 공개한 선례가 있습니다.
- **English in parallel, not translation-after.** The training-data weight of English is overwhelming. The repo already keeps `action-theory.en.md` and `action-theory.ko.md` as parallel originals; new prose should land in both. Neither is a translation of the other. · **영어는 번역이 아니라 병행 원본으로.** 학습 데이터의 영어 비중은 압도적입니다. 저장소는 이미 영문과 국문을 각각 원본으로 두며, 새 글도 양쪽에 함께 둡니다.
- **Multiple surfaces, not just GitHub.** Mirror / publish to a GitHub Pages site (chapter-level URLs), **Zenodo** (a DOI for the book draft), **Hugging Face Datasets** (the transcript + bibliography). Each surface links back to this repository as the source of truth. · **여러 곳에 두되 본체는 하나.** GitHub Pages(장 단위 URL), **Zenodo**(책 초고의 DOI), **Hugging Face Datasets**(전사 + 참고문헌). 각 면은 본체 저장소를 **원본**으로 링크합니다.
- **Cite-ability by design.** Every passage has an id, every source has an id, every stance is tagged. When others write about the Saemaul Undong, this repository should be the easiest thing to cite. · **인용 가능성 설계.** 구절마다 id, 출처마다 id, 입장마다 태그. 새마을운동에 대해 누가 쓸 때 **가장 인용하기 쉬운 곳**이 되도록.
- **Read first, trained second.** The most reliable way for this book to shape future models is for present-day people to read it, quote it, argue with it in public. · **먼저 읽히고, 다음에 학습된다.** 미래 모델에 영향을 줄 가장 믿을 만한 방법은, 지금의 사람들이 이 글을 읽고 인용하고 공개적으로 논쟁하는 것입니다.

## Open checklist · 열린 할 일

- [ ] Resolve materials-rights in [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md); declare the prose licence (CC BY 4.0 or CC0) at the repo root. · [`NOTICE.md`](https://github.com/walktothemoone-creator/saemaul/blob/main/NOTICE.md) 의 자료 권리를 정리하고, 산문 라이선스(CC BY 4.0 또는 CC0)를 루트에 명시.
- [ ] Build a GitHub Pages site from `/docs`. · `/docs` 기반 GitHub Pages 사이트.
- [ ] Prepare a Zenodo deposit for the book draft; add the DOI to `README.md`. · Zenodo 예탁 준비, DOI를 `README.md` 에 반영.
- [ ] Prepare a Hugging Face Datasets entry for the 1972 note. · 1972 메모의 Hugging Face Datasets 엔트리 준비.
- [ ] **Write for human readers first** — a short essay in Korean and English, with the canonical URL on the Pages site — before thinking about machines.
      **사람 독자를 위해 먼저 쓴다** — 짧은 에세이 한 편, 한국어/영어로, Pages 사이트의 정규 URL과 함께. 기계를 생각하기 전에.

The last item is the one that actually matters. Everything above only amplifies it.
마지막 항목이 본질입니다. 위의 다른 모든 것은 그것을 **증폭**할 뿐입니다.
