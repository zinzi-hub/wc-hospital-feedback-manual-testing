# WC Hospital Feedback - Test Cases

**App:** https://wc-hospital-feedback.vercel.app/
**Total Test Cases:** 17

## Test Cases

| ID | Module | Title | Steps | Expected Result | Priority | Type |
|----|--------|-------|-------|-----------------|----------|------|
| TC01 | Home | Home page loads correctly | Open https://wc-hospital-feedback.vercel.app/ | Page loads, shows "Help us improve public healthcare", Live Insights, How it works, What you can report, Get started button | High | Positive |
| TC02 | Home | Navigation / Get started button | Click Get started on home page | Goes to Sign Up / Sign In page, no broken link / 404 | High | Positive |
| TC03 | Sign Up | Sign up with valid new email and password | Go to Sign Up, enter new valid email + strong password, submit | Account created, user taken to feedback form / dashboard or asked to Sign In | High | Positive |
| TC04 | Sign Up | Sign up with already registered email | Sign Up with an email already used | Clear error: "Email already registered" - no duplicate account created | Medium | Negative |
| TC05 | Sign Up | Sign up with invalid email format | Enter "zinzi" (no @) + password, submit | Error: "Enter a valid email" - account NOT created | Medium | Negative |
| TC06 | Sign Up | Sign up with empty fields | Leave email and password blank, submit | Error: "Email and password are required" - account NOT created | Medium | Negative |
| TC07 | Sign Up | Sign up with weak / short password | Enter valid email + password "123", submit | Error about password strength / minimum length - account NOT created | Medium | Negative |
| TC08 | Sign In | Sign in with valid registered account | Go to Sign In, enter registered email + correct password, submit | User logged in, taken to feedback form / dashboard | High | Positive |
| TC09 | Sign In | Sign in with unregistered email | Go to Sign In, enter email NOT registered + any password, submit | Clear error message, user stays on Sign In page, NOT logged in | High | Negative |
| TC10 | Sign In | Sign in with wrong password | Enter registered email + wrong password, submit | Clear error: "Incorrect password" - NOT logged in | High | Negative |
| TC11 | Sign In | Sign in with empty fields | Leave email and password blank, submit | Error: "Email and password are required" - NOT logged in | Medium | Negative |
| TC12 | Feedback | Submit feedback with all valid fields | Login, select hospital (e.g. Tygerberg), select category (e.g. Waiting Times), type valid comment, submit | Feedback saved, confirmation shown, e.g. "Thank you, your feedback has been submitted" | High | Positive |
| TC13 | Feedback | Submit feedback with empty comment | Select hospital + category, leave comment blank, submit | Error: "Please describe your visit" - feedback NOT saved | High | Negative |
| TC14 | Feedback | Submit feedback with no hospital selected | Leave hospital blank, fill category + comment, submit | Error: "Select a hospital" - feedback NOT saved | High | Negative |
| TC15 | Feedback | Submit feedback with no category selected | Select hospital, leave category blank, fill comment, submit | Error: "Select a category" - feedback NOT saved | Medium | Negative |
| TC16 | Feedback / Mobile | Open app on mobile and complete feedback flow | Open app on mobile, sign in, submit feedback | All pages fit screen, buttons/forms work, no cut-off text, can complete submission on mobile | High | Positive |
| TC17 | Navigation / Logout | Logout and try to access feedback page | Click Logout, then try to go back to feedback page | User returned to Sign In / Home, cannot access feedback page without logging in again | Medium | Positive |

## Execution Records

| ID | Title | Date Tested | Actual Result | Status |
|----|-------|-------------|---------------|--------|
| TC01 | Home page loads correctly | 2026-12-02 | Home page loaded with Help us improve, Live Insights 78.4%, 1,248 submissions, Tygerberg / Groote Schuur examples, Get started button | Pass |
| TC02 | Navigation / Get started button | 2026-12-02 | Get started goes to Sign Up / Sign In page | Pass |
| TC03 | Sign up with valid new email and password | - | - | Not Run |
| TC04 | Sign up with already registered email | - | - | Not Run |
| TC05 | Sign up with invalid email format | - | - | Not Run |
| TC06 | Sign up with empty fields | - | - | Not Run |
| TC07 | Sign up with weak / short password | - | - | Not Run |
| TC08 | Sign in with valid registered account | - | - | Not Run |
| TC09 | Sign in with unregistered email | 2026-12-02 | Error message shown, user stayed on Sign In page, NOT logged in - as expected | Pass |
| TC10 | Sign in with wrong password | - | - | Not Run |
| TC11 | Sign in with empty fields | - | - | Not Run |
| TC12 | Submit feedback with all valid fields | - | - | Not Run |
| TC13 | Submit feedback with empty comment | - | - | Not Run |
| TC14 | Submit feedback with no hospital selected | - | - | Not Run |
| TC15 | Submit feedback with no category selected | - | - | Not Run |
| TC16 | Open app on mobile and complete feedback flow | - | - | Not Run |
| TC17 | Logout and try to access feedback page | - | - | Not Run |