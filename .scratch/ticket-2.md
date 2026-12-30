## Parent

#1

## What to build

Create and register 辯論資料助理 through the VCStage Agent Builder workflow. It interviews the user about 需要性、解決力、持方、使用場合 and the desired number of 分點論述, then reads the supplied 範例 before generating material. It can search and read local reference files but cannot modify user data. Its generation replies use validated, machine-readable card data for 需求卡、定義卡、現況卡、論述卡 and 結尾卡, with source metadata and 缺證據 markers.

## Acceptance criteria

- [ ] The agent definition has the approved name, purpose, behavior, and read/search-only capabilities, with no private information.
- [ ] The agent is successfully sent to Agent Builder and its usable status is verified.
- [ ] A conversation verifies that it asks for 需要性、解決力、持方、使用場合 and point count before generation.
- [ ] It reads the current 範例 for each generation and follows their 論證架構 rather than inventing a different template.
- [ ] It performs real searches using the search tool and supplies verifiable source titles and URLs.
- [ ] Its generation response contains one card per required structure element, including the selected number of 論述卡 and a separate 結尾卡.
- [ ] Unsupported evidence is marked 缺證據 and missing search results are reported honestly.
- [ ] It does not modify saved records or other project data.
