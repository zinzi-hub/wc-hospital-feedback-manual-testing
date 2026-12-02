# WC Hospital Feedback - Test Plan

**App:** https://wc-hospital-feedback.vercel.app/
**Tester:** Zinzi May
**Type:** Manual Testing - Week 1

## 1. Objective
To verify that the WC Hospital Feedback app works correctly for a member of the public to view information, sign up / sign in, and submit feedback about Western Cape public hospitals.

To find defects early and check that error messages are clear.

## 2. Scope

### In Scope
- Home page - content, Live Insights, How it works, What you can report
- Get started / Sign Up / Sign In
- Submit feedback - select hospital, category, describe visit
- Navigation and mobile responsiveness

### Out of Scope
- Admin dashboard / Department of Health monthly reports backend
- AI sentiment analysis accuracy - checked only as displayed
- Performance under heavy load and automated testing

## 3. Test Approach - Manual Testing
- **Positive Testing:** Valid inputs should work - e.g. valid signup, valid feedback submission.
- **Negative Testing:** Invalid inputs should show a clear error and not save bad data - e.g. unregistered email on Sign In, empty feedback form.
- **Boundary Value Analysis:** Test at the edges - e.g. empty comment, very long comment.
- **Equivalence Partitioning:** One test per group - e.g. one valid email, one invalid email.

## 4. Test Environment
- Laptop - Chrome browser
- Mobile phone - Chrome / Safari, mobile view
- Test data: Test email accounts created for testing only

## 5. Entry Criteria
- App link is working
- Test Plan and Test Cases are written

## 6. Exit Criteria
- All 17 test cases executed
- All High priority test cases passed, or defects logged
- Defect log created

## 7. Risks
- Cannot create a real account without a valid email. Mitigation: Use a test email.
- App changes during testing. Mitigation: Note date / time tested.

## 8. Deliverables
- This Test Plan
- 17 test cases
- Test execution records
- Defect log