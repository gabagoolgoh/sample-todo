# Invariants

## 002 — Show how many are left

Under item 002 the remaining count must stay a server-rendered value computed in <code>render()</code> from <code>not todo.done</code>, never <code>len(todos)</code> or the <code>STARTERS</code> tuple, because done to-dos remain in the list and every control that flips <code>done</code> — including the existing <em>Done</em> button — must change the number on the next reload with no client code; keep the exact wording "N left", "1 left" and "Nothing left" so the <code>TestClient</code> tests and the spec's <em>Done when</em> hold. The test-first run failed before <code>render()</code> emitted the count, and counting the whole list or updating only on add still fails once anything is marked done, so the count cannot move out of <code>render()</code>; the detail stays in the 002 spec and checklist.
