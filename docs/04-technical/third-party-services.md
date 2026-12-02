# Third-Party Services & Vendor Selection

Platform mein kaunse external vendors/services use honge aur unke selection criteria kya hain, woh neeche listed hain.

## Service Categories
- **Cloud & Object Storage:** Primary cloud (`ap-south-1`), object storage, managed relational DB, cache, aur event broker.
- **CDN & Media Delivery:** Global/India edge CDN for low-latency video segments aur static assets.
- **OTP & Messaging:** SMS / WhatsApp transactional OTP provider with fallback routing aur delivery tracking.
- **Push Notifications:** Firebase Cloud Messaging (Android) aur Apple Push Notification service (iOS).
- **AI Safety & Moderation:** Automated media/text screening APIs for NSFW, violence, hate speech, aur spam detection.
- **Analytics & Crash Reporting:** Product event analytics aur mobile crash/ANR monitoring SDKs.

## Vendor Evaluation Criteria
- **India Latency & Residency:** Indian users ke liye fast delivery aur data residency/compliance alignment.
- **Pricing Predictability:** Bandwidth, SMS, aur API call volume badhne par clear unit economics aur rate caps.
- **Fallback & Abstraction:** Critical dependencies (jaise SMS OTP ya AI moderation) ke peeche clean service wrapper ho taaki vendor switch ya fallback aasan rahe.
