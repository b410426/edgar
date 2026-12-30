# 辯論準備爹爹：需求訪談、真實搜尋與範例架構卡片

## Problem Statement

使用者想準備辯論時，需要一個能問清楚需求、真的上網找資料，再依照自己提供的辯論稿架構整理內容的頁面。一般 AI 回答可能自行發明論證架構、缺少可查證的來源，重新整理後也會消失。使用者需要的是可以逐步討論、檢查來源、保存與刪除單張卡片的辯論準備工具。

## Solution

在舞台新增「辯論準備爹爹」。使用者輸入辯題後，「辯論資料助理」先追問需要性、解決力、持方、使用場合及分點數量。使用者回答後按「搜尋並生成卡片」，助理讀取範例、搜尋公開網頁，再依論證架構產生一組卡片：需求卡、定義卡、現況卡、使用者指定數量的論述卡，以及結尾卡。

每個架構環節一張卡；論述卡依「主張→法條／研究／報導→真實案例→小結」填寫。每張卡附來源連結；沒有證據的環節明確標記「缺證據」，不補編。卡片自動保存到內建資料庫，重新打開仍可查看，每張卡可在確認後單獨刪除。

## User Stories

1. As a debate student, I want a page named 辯論準備爹爹 in the stage navigation, so that I can find and open the debate preparation feature.
2. As a debate student, I want to enter a debate topic in my own words, so that I do not need to prepare a formal prompt first.
3. As a debate student, I want the assistant to ask about 需要性, so that it understands why the topic matters now.
4. As a debate student, I want the assistant to ask about 解決力, so that it understands how the proposed position addresses the problem.
5. As a debate student, I want the assistant to ask about 持方, so that the generated material supports the correct side.
6. As a debate student, I want the assistant to ask about the occasion and audience, so that the material suits my actual debate setting.
7. As a debate student, I want to choose how many 分點論述 I need, so that the output matches my speech length.
8. As a debate student, I want to submit my answers with a button, so that no agent request occurs merely because I opened or reloaded the page.
9. As a debate student, I want to skip optional follow-up questions and start searching, so that I can proceed when I do not have more information.
10. As a debate student, I want clear loading and disabled-button states, so that I know a request is running and cannot accidentally submit it twice.
11. As a debate student, I want the assistant to receive the full current conversation context in every request, so that its stateless replies still account for my needs.
12. As a debate student, I want a 需求卡 summarizing 需要性、解決力、持方 and my selected number of points, so that I can verify the assistant understood me before using the rest.
13. As a debate student, I want a 定義卡 with 開頭致意 and definitions of key terms, so that the material begins in the same way as my examples.
14. As a debate student, I want a 現況卡 explaining the current system or situation, so that the argument has the same background section as my examples.
15. As a debate student, I want one 論述卡 per selected point, so that each argument remains easy to review and use.
16. As a debate student, I want every 論述卡 to follow 主張→法條／研究／報導→真實案例→小結, so that the reasoning follows my examples rather than an invented structure.
17. As a debate student, I want a 結尾卡 containing 綜上所述 and a restatement of my position, so that the material has a complete conclusion.
18. As a debate student, I want the assistant to read the 範例 before generating cards, so that its writing follows my chosen argument structure.
19. As a debate student, I want the structure to follow the 範例 strictly, so that the assistant does not replace it with a generic debate template.
20. As a debate student, I want real searches of public web pages, so that the material is grounded in sources rather than presented as fabricated research.
21. As a debate student, I want source titles and clickable links on cards, so that I can inspect the evidence myself.
22. As a debate student, I want unsupported elements marked 缺證據, so that I can see what still needs research.
23. As a debate student, I want an honest message when no useful sources are found, so that the page does not fill gaps with made-up evidence.
24. As a debate student, I want a short visible error when the assistant or search cannot complete, so that I know what happened without seeing technical details.
25. As a debate student, I want generated cards saved automatically, so that I do not lose work after closing or refreshing the page.
26. As a debate student, I want previous cards displayed when I return, so that I can continue preparing an earlier topic.
27. As a debate student, I want cards grouped by their generation session, so that I can distinguish different debate preparations.
28. As a debate student, I want to delete one card after a confirmation prompt, so that I can remove an unwanted card without affecting the others.
29. As a debate student, I want the page to refresh when the database changes elsewhere, so that its displayed history stays current.
30. As a project owner, I want the assistant to have only search and read capabilities, so that it cannot change my project or saved records.
31. As a project owner, I want example files kept in the project, so that I can add or revise them later without rewriting the page.
32. As a project owner, I want no credentials embedded in the page, tool, or agent configuration, so that private information is not committed or sent unnecessarily.
33. As a project owner, I want the new page to follow the existing stage navigation and database conventions, so that it works like the rest of VCStage.

## Implementation Decisions

- Add a stage page registered in the existing navigation configuration. It provides a topic input, a conversation area, explicit 問助理 and 搜尋並生成卡片 actions, a generated-card area, and saved history.
- Use the existing named-agent request interface with the literal agent name 辯論資料助理. Do not call the agent on page load, automatically retry failed requests, or rely on hidden cross-request memory.
- Serialize the topic, accumulated user answers, requested number of points, and the current generation step into each agent request. Keep user-provided material clearly separated from instructions and label it as data.
- Create a dedicated 辯論資料助理 through the VCStage Agent Builder workflow. Its definition directs it to ask about 需要性、解決力、持方、使用場合 and point count before generation; read the supplied 範例; use real search; follow the 論證架構; cite sources; and mark missing evidence.
- The agent receives search and local read-file capabilities only. It receives no data-modifying tools. Agent Builder availability requires the VCStage app to be running and the user to be logged in.
- Store the two supplied 範例 as project reference files and allow additional plain-text examples to be added later. The agent must read them for every generation request rather than assuming their content is permanently remembered.
- Provide one web-search tool through the existing project tool contract. It accepts a query, returns a bounded list of result titles, URLs, and snippets, and reports network, parsing, rate-limit, and empty-result failures explicitly.
- Implement keyless search using a public endpoint with explicit timeouts and bounded output. This is best-effort infrastructure; the feature must honestly expose failures and must not represent model-generated text as search evidence.
- Keep search results separate from generated prose. Source URLs displayed by the page must originate from tool results or be verifiable against them.
- Use a fixed card sequence: 需求卡, 定義卡 (including 開頭致意), 現況卡, the selected number of 論述卡, and a separate 結尾卡 (including 綜上所述). There is no fixed six-card maximum; point count determines the total.
- Require the agent to return machine-readable card data in addition to readable text, with each card containing a kind, title, body, sources, and missing-evidence markers. Validate this data before saving or rendering it. Invalid or incomplete responses produce a visible error and are not silently substituted with invented cards.
- Render all agent- and search-derived text as text, not executable markup. Only validated HTTP/HTTPS source URLs become links, opened separately with safe link behavior.
- Persist sessions and cards in the built-in database through new migrations and the existing page database interface. A session stores the topic, needs, answers, and creation time. A card stores its session, kind, sequence, title, body, source metadata, missing-evidence markers, and creation time.
- Saving occurs only after a complete, valid generation response. Deleting a card affects exactly the selected card and always requires user confirmation. The page does not automatically modify or delete records based on agent prose.
- Use the existing database-watch mechanism to reload visible saved cards after changes.
- Document any deviation from the template workflow in the project README as required by VCStage.

## Testing Decisions

- The primary seam is the complete page workflow: enter a topic, answer the assistant, generate cards, observe sources and missing-evidence labels, reload the page, and confirm persistence. Test externally visible behavior rather than internal prompts or model reasoning.
- Add a browser test harness only if needed to automate that highest seam; the repository currently has none. Manual browser verification remains an accepted verification path for this VCStage page.
- Exercise the search tool through the existing real tool-execution seam. Cover a normal result, an empty result, malformed data, timeout/network failure, and bounded output. Assert returned fields and errors, not the tool's parsing implementation.
- Exercise database behavior through the existing database interface with a temporary stage/database. Cover session creation, ordered card reads, persistence, and deletion of exactly one card. Never require deletion of real user records during tests.
- Exercise the agent request boundary with controlled responses for clarification, valid cards, invalid structured data, unavailable agent, and no search results. Verify that failures are visible and invalid data is not saved.
- Verify that no request is triggered on page load, repeated submission is prevented while busy, and user input is displayed as text.
- There is no existing automated project test suite or prior page-test pattern to reuse. Python test dependencies are already declared, and the existing tool/database seams support isolated tests.

## Out of Scope

- A general-purpose chatbot unrelated to debate preparation.
- Debate scoring, judging, delivery practice, speech playback, or voice input.
- Bulk deletion or clearing all history.
- Editing saved cards or choosing only selected cards to save; generation saves the valid set automatically.
- Reliable SLA-backed web search, paid search credentials, or bypassing access restrictions on websites.
- Treating AI knowledge as searched evidence when real search fails.
- Automatic changes to any project data based solely on agent responses.
- Importing large collections of speeches beyond the supplied examples and user-added reference files.
- Changes to unrelated VCStage pages or platform components.

## Further Notes

- The supplied examples are in 01-juvenile-records and 02-gender-reassignment under the project's debate examples collection. Their content was preserved while headings were formatted for readability.
- One earlier interpretation (one web page per card, maximum six cards) was explicitly replaced by the final model: one argument-structure element per card, with a user-selected number of points.
- The opening greeting belongs to 定義卡; 綜上所述 belongs to the separate 結尾卡.
- 需要性、解決力、持方 are both interview inputs and content of the 需求卡.
- Follow the root glossary vocabulary and the VCStage safety rules. There are currently no project ADRs affecting this feature.
