<html><head></head><body>
ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-01 | Definition Game | Open Definition game → change UI variant/theme → try Skip | Skip works. Background stays consistent. | Skip becomes stuck. White background appears on a random side. | Fail | P2 | — | Likely z-index or disabled state not cleared; check theme toggle side effects.
TS-02 | Responsive Home | Resize to mobile width (<640 px) | Logo and hero text remain readable at small sizes | Logo + homepage text too small when condensed | Fail | P3 | — | Add responsive type scale or clamp on H1 + logo.
TS-03 | Daily SLICE Rotation | In Daily SLICE rotation, click Delete on an item | Item is removed and list updates | Delete does nothing | Fail | P1 | — | Confirm handler wired; check HTTP  method and success path.
TS-04 | Sorting Game | Start Sorting game → move cards near bottom-right → try Skip | Skip is clickable and visible above cards | A card covers the Skip button | Fail | P2 | — | Raise z-index on sticky actions; add safe area.
TS-05 | Account Page | Open Account page | Clean layout and consistent spacing | Spacing and styling are off | Fail | P3 | adrewer | Needs layout pass with consistent grid and tokens.
TS-06 | Matching (Memory) Game | Open Matching game → play a round | Cards sized to grid; flip animation present | Cards oversized; flip effect missing | Fail | P2 | adrewer | Restore flip CSS and enforce fixed card aspect ratio.
TS-07 | Explore → Game → Exit | From Explore, open any game → close/exit | Return to Explore list | Kicked back to Home instead | Fail | P2 | — | Preserve referrer route in state or use modal route.

</body></html>