# Keyboard shortcuts

Keep shortcuts consistent between helpers of the same type. When maintaining a module, check its peers and keep the shortcut labels on buttons aligned with the handlers.

## Math helpers

This mapping applies to `math_helper.html`, `math_helper_100.html`, `nasobilka_helper.html`, and `delenie_helper.html`.

| Key | Action | Button |
|---|---|---|
| Enter | Check the current answer | Kontrola |
| N / n | Advance to the next problem | Ďalej |
| H / h | Show help for the current problem | Pomoc |
| F / f | Finish the session and show its summary | Koniec |

- Keep the visible shortcut labels `Enter`, `N`, `H`, and `F` on the corresponding buttons.
- Next stays disabled until the current answer has been checked. Showing help alone does not enable it.
- Enter checks the answer; use N to advance. Preserve native Enter activation on focused buttons and links.
- Math shortcuts must work while entering a numeric answer and when focus is elsewhere on the page. Preserve existing input-specific behavior, such as the column method in `math_helper_100.html`.
- In the division helper, quiz shortcuts are inactive while a summary or medal popup is open. Escape closes its medal popup without resetting the session.
- Finish each session once: repeated F presses must not award extra medals, and a pending retry timer must not affect a new session.
- The division helper uses the same shortcuts in its "Delenie so zvyškom" mode: Enter checks both the quotient and remainder; N, H, and F retain the actions above.
- In remainder mode, the first H/Pomoc shows guidance with blanks; a correct answer using only this stage earns 1 point. The second reveals the worked solution and diagrams, so a subsequent correct answer earns 0 points. Both stages keep the answer fields editable. N still requires Kontrola first. Exact mode retains its single-click help and 1-point assisted scoring.

## Text-answer quizzes

`verb_helper.html` and `iy_helper.html` have their own quiz controls. Preserve their current behavior and keep letter keys available for text answers. The math N/H/F mapping must not be applied to text-entry quizzes.

## Maintenance decision

The division helper follows the existing math shortcuts at the user's request. The general keyboard guidance in `CLAUDE.md` has been updated to include this math-specific convention. Future shortcut changes should keep the affected helpers and their documentation consistent.
