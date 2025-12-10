ALPHA TESTING #1
ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-01 | Definition Game | Open Definition Game → change UI variant/theme → try Skip | Skip works, background stays consistent | Skip becomes stuck; white background appears randomly | P | P2 | AD | Likely z-index or disabled state not cleared; check theme toggle effects
TS-02 | Responsive Home | Resize to mobile width (<640 px) | Logo and homepage text remain readable | Logo and homepage text too small when condensed | P | P3 | AD | Add responsive type scale or clamp on H1 and logo
TS-03 | Daily SLICE Rotation | Click Delete on an item | Item removed and list updates | Delete does nothing | P | P1 | AD | Confirm handler wired; check HTTP method and success path
TS-04 | Sorting Game | Move cards near bottom-right → try Skip | Skip visible and clickable above cards | Card covers Skip button | P | P2 | AD | Raise z-index on sticky actions; add safe area
TS-05 | Account Page | Open Account page | Clean layout and spacing | Styling and spacing off | P | P3 | AD | Needs consistent grid and token usage
TS-06 | Matching Game | Open Matching game → play a round | Cards sized to grid; flip animation present | Cards oversized; flip effect missing | P | P2 | AD | Restore flip CSS and enforce fixed aspect ratio
TS-07 | Explore → Game → Exit | Open game from Explore → close/exit | Return to Explore list | Redirects to Home instead | P | P2 | AD | Preserve referrer route in state or use modal route
TS-08 | App Load | Launch the app in browser | Home screen loads without console errors | Loads successfully | Pass | P1 | AD | Confirmed on Chrome and Safari
TS-09 | Navigation | Use navbar links (Home → Explore → About → Account) | Each page loads correct content | Navigation works correctly | Pass | P2 | AD | Routing and links verified
TS-10 | Game Start | Click “Play” on any daily game | Game loads with UI and logic visible | Game starts properly | Pass | P1 | AD | Basic playthrough confirmed
TS-11 | Form Input | Sign up or log in with test credentials | Valid inputs submit, invalid show error | Works as expected | Pass | P2 | AD | Basic validation confirmed
TS-12 | Explore Page | Open Explore tab | Displays list of games with preview cards | Cards render correctly | Pass | P3 | AD | Load time under 2s
TS-13 | Footer/Links | Scroll to bottom of any page | Footer visible with working links | All links redirect properly | Pass | P3 | AD | Tested on Chrome
TS-14 | Logout | Log out from Account page | Returns to Home and clears session | Works as expected | Pass | P2 | AD | State resets correctly

RELEASE TESTING #2
ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-01 | Times Up! Game | Open Times Up! → observe layout and colors | Layout consistent with other games; timer and cards centered | Minor misalignment and inconsistent styling | P | P3 | RL | Adjust margins and ensure shared component styles applied
TS-02 | Add Friends | Navigate to Add Friends page → test input and layout | Input field and friend list aligned properly | Elements misaligned; spacing inconsistent | P | P2 | RL | Apply consistent container width; review flex alignment
TS-03 | Explore Page (Mobile) | Open Explore on mobile view | Content centered and responsive | Page content shifted off-center | P | P2 | AD | Update grid layout or margin-auto rules
TS-04 | Back Button (Mobile) | Navigate to any game → check back button on mobile | Back button uses consistent icon style | Displays as emoji arrow instead of icon asset | P | P3 | RL | Replace emoji with SVG/icon for consistent UI
TS-05 | Countdown Timer | Start Times Up! → observe countdown on mobile and desktop | Countdown centered in both layouts | Countdown off-center on both | P | P2 | RL | Fix centering via flex or absolute positioning
TS-06 | Profile Picture Menu | Open Account → select profile picture menu | Menu aligned and image preview displayed correctly | Misaligned menu and cropped image | P | P2 | AD | Fix image scaling and dropdown alignment

RELEASE TESTING #3

ID | Area | Steps (what you did) | Expected | Actual | Status | Sev | Owner | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
TS-01 | Profile Picture Page | Open Account → navigate to Profile Picture page | Page centered and aligned with other account screens | Page appears off-center | P | P3 | AD | Adjust horizontal centering; check container margins
TS-02 | Times Up! Page | Open Times Up! after final edits | Clean layout with no extra UI elements | Random grey bar appears at top of page | P | P2 | AD | Inspect for stray header or leftover container style
TS-03 | Countdown (Mobile) | Start Times Up! → check countdown on mobile | Countdown centered on mobile | Countdown remains off-center on mobile | P | P2 | AD | Fix mobile override; adjust flex/absolute alignment
TS-04 | Explore Page | Open Explore page on mobile and desktop | Page evenly centered across viewports | Page still slightly right-leaning | P | P3 | AD | Re-check container width and justify-content rules


