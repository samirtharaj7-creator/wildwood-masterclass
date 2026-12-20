# Wildwood: free webinar on type 2 diabetes

A one-page site for Wildwood Health Institute. Visitors watch the webinar on the page, then book a discovery call.

**Live page:** https://webinar.wildwoodhealth.com/

## Add the webinar video

Open `index.html` and put the 11-character YouTube ID in `CONFIG.webinarVideoId`, near the bottom. While it is empty, the page says the video is coming soon.

- Calls are booked on the GoHighLevel calendar "Wildwood - Call with our team", embedded in the page.
- The guest videos are listed in `STORIES`, just below `CONFIG`.
- `watch.html` was the review address and now sends people to the main page.
- The earlier sign-up page for the January 12 live webinar is in the git history (commit `1bb2c09`).
