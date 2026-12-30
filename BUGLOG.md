# Bug log

Task 2: Booking Engine Bug Fixes

Test result before fixes: 39 tests, 22 pass, 17 fail.
Test result after fixes: 39 tests, 25 pass, 14 fail.
The three target tests below now pass, with no new failures.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | On Saturday 19 Dec 2026, pitch VN-C1 showed only 17 slots. The last slot was 10 pm to 11 pm, and the 11 pm to midnight slot was missing. | `src/slots.js`, `openHours`: it always used `venue.closes` (23:00) and ignored `venue.lateClose`, which closes at 24:00 on Friday and Saturday. | Choose `venue.lateClose.closes` when the weekday is listed in `venue.lateClose.days`; otherwise use the normal `venue.closes`. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | On Thursday 24 Dec 2026, the 5 pm to 6 pm box cricket slot showed the off-peak price instead of the peak price. Peak pricing started only from 6 pm. | `src/pricing.js`, `priceFor`: the condition was `hour > 17`, so hour 17 (5 pm) was not treated as peak. | Changed the condition to `hour >= 17`, so peak pricing starts at 5 pm. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | A customer entering a mobile number with the +91 country code was rejected with an invalid phone number error. | `src/phone.js`, `normalisePhone`: it removed spaces only. The +91 prefix and hyphens stayed in the text, so the 10-digit check failed. | Remove spaces and hyphens, then remove a leading +91, 91, or 0 prefix before checking and storing the 10-digit number. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Screenshots

- C2 before: `docs/before-c2-saturday.png`
- C2 after: `docs/after-c2-saturday.png`
- C3 before: `docs/before-c3-thursday.png`
- C3 after: `docs/after-c3-thursday.png`
- C5 before: `docs/before-c5-phone.png`
- C5 after: `docs/after-c5-phone.png`

## One thing I learned

Small boundary mistakes can break real bookings. I learned to check the exact closing day, the exact hour when peak pricing starts, and the different ways customers type the same phone number, then prove each fix with a test and before/after screenshots.