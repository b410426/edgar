## Parent

#1

## What to build

Complete the 搜尋並生成卡片 workflow. After the interview, an explicit action makes 辯論資料助理 search public web pages and produce 定義卡（含開頭致意）、現況卡、the selected number of 論述卡、and a separate 結尾卡（含綜上所述）. Every card follows the 範例, includes verifiable sources and 缺證據 markers where needed, and is saved automatically. Users can delete exactly one saved card after confirmation.

## Acceptance criteria

- [ ] An explicit 搜尋並生成卡片 action generates the complete ordered card sequence for the current session.
- [ ] 定義卡 contains 開頭致意 and key-term definitions; 現況卡 explains the current system or situation.
- [ ] Each 論述卡 follows 主張→法條／研究／報導→真實案例→小結 and the user-selected point count determines how many appear.
- [ ] 結尾卡 contains 綜上所述 and restates the selected 持方.
- [ ] Displayed sources originate from real search results; valid HTTP/HTTPS links open safely and other content is rendered as text.
- [ ] Unsupported argument elements are marked 缺證據; unavailable search results are reported without fabricated evidence.
- [ ] Only a complete, valid generation response is saved; malformed or incomplete responses remain unsaved and show a visible error.
- [ ] The full card set persists after reload and remains grouped with its session and 需求卡.
- [ ] A confirmation-protected delete action removes exactly the selected card and no other session or card.
- [ ] Busy, unavailable-agent, search-failure, validation-failure, save, reload, and single-card-delete behavior are verified through external behavior.
