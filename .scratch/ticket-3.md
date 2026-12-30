## Parent

#1

## What to build

Make the first complete page workflow available: a user opens 辯論準備爹爹 from stage navigation, enters a debate topic, asks 辯論資料助理 for clarification, and submits answers. The page generates and validates a 需求卡, saves the preparation session and card automatically, and shows the saved work after reopening. This slice delivers the conversation and saved 需求卡; the remaining structure cards are delivered by the next ticket.

## Acceptance criteria

- [ ] 辯論準備爹爹 appears in the existing stage navigation and opens successfully.
- [ ] New migrations create session and card storage through the established migration mechanism without changing applied migrations.
- [ ] The user can enter a topic, explicitly ask the assistant, submit answers, and receive a 需求卡.
- [ ] Every agent request contains the current topic and accumulated answers so stateless replies retain context.
- [ ] No agent request occurs on page load; explicit actions prevent duplicate submission while busy and do not automatically retry failures.
- [ ] A valid 需求卡 and its session are saved automatically through the existing page database interface.
- [ ] Saved sessions and cards are displayed after reopening, grouped by preparation session and ordered correctly.
- [ ] Database changes made elsewhere refresh the visible history through the existing watch mechanism.
- [ ] Agent, validation, and database failures produce short visible messages and invalid responses are not saved.
- [ ] Agent-derived content is rendered as text rather than executable markup.
- [ ] The end-to-end conversation, save, and reload behavior is verified from the page.
