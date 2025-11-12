<html><head></head><body>
ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-01 | Definition Game | Open Definition Game → change UI variant/theme → try Skip | Skip works, background stays consistent | Skip becomes stuck; white background appears randomly | Fail | P2 | — | Likely z-index or disabled state not cleared; check theme toggle effects
TS-02 | Responsive Home | Resize to mobile width (<640 px) | Logo and homepage text remain readable | Logo and homepage text too small when condensed | Fail | P3 | — | Add responsive type scale or clamp on H1 and logo
TS-03 | Daily SLICE Rotation | Click Delete on an item | Item removed and list updates | Delete does nothing | Fail | P1 | — | Confirm handler wired; check HTTP method and success path
TS-04 | Sorting Game | Move cards near bottom-right → try Skip | Skip visible and clickable above cards | Card covers Skip button | Fail | P2 | — | Raise z-index on sticky actions; add safe area
TS-05 | Account Page | Open Account page | Clean layout and spacing | Styling and spacing off | Fail | P3 | adrewer | Needs consistent grid and token usage
TS-06 | Matching Game | Open Matching game → play a round | Cards sized to grid; flip animation present | Cards oversized; flip effect missing | Fail | P2 | adrewer | Restore flip CSS and enforce fixed aspect ratio
TS-07 | Explore → Game → Exit | Open game from Explore → close/exit | Return to Explore list | Redirects to Home instead | Fail | P2 | — | Preserve referrer route in state or use modal route

</body></html>

<html><head></head><body>
ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-08 | App Load | Launch the app in browser | Home screen loads without console errors | Loads successfully | Pass | P1 | adrewer | Confirmed on Chrome and Safari
TS-09 | Navigation | Use navbar links (Home → Explore → About → Account) | Each page loads correct content | Navigation works correctly | Pass | P2 | adrewer | Routing and links verified
TS-10 | Game Start | Click “Play” on any daily game | Game loads with UI and logic visible | Game starts properly | Pass | P1 | — | Basic playthrough confirmed
TS-11 | Form Input | Sign up or log in with test credentials | Valid inputs submit, invalid show error | Works as expected | Pass | P2 | — | Basic validation confirmed
TS-12 | Explore Page | Open Explore tab | Displays list of games with preview cards | Cards render correctly | Pass | P3 | — | Load time under 2s
TS-13 | Footer/Links | Scroll to bottom of any page | Footer visible with working links | All links redirect properly | Pass | P3 | — | Tested on Chrome
TS-14 | Logout | Log out from Account page | Returns to Home and clears session | Works as expected | Pass | P2 | adrewer | State resets correctly

</body></html>