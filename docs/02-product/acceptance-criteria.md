# Acceptance Criteria (MVP / V1)

Har feature ke liye pass/fail QA verification rules neeche diye gaye hain. Koi bhi ticket tabhi `Done` mark hoga jab uske saare criteria pass hon.

---

## 1. Authentication & Profile (`F-01`)
- [ ] **AC-1.1:** Valid 10-digit Indian mobile number par OTP 10 seconds ke andar deliver hona chahiye.
- [ ] **AC-1.2:** Expired (> 5 mins) ya galat OTP dalne par login reject ho aur clear error message dikhe.
- [ ] **AC-1.3:** Username (`@handle`) sirf lowercase letters, numbers, aur underscores (`3–20` chars) allow kare; duplicate handle par real-time warning dikhe.
- [ ] **AC-1.4:** App kill karke reopen karne par user session logged-in rahe (refresh token rotation ke saath).

---

## 2. Video Upload & Transcoding (`F-02`)
- [ ] **AC-2.1:** Supported formats (`MP4`, `MOV`) aur duration (`3s` se `60s`, max file size `100MB`) hi upload accept hon; limit exceed hone par client-side validation error dikhe.
- [ ] **AC-2.2:** Network interrupt hone par upload pause/retry ho sake bina app crash hue.
- [ ] **AC-2.3:** Upload ke 45 seconds ke andar 720p, 480p, aur 360p HLS variants aur cover thumbnail generate ho jayein.
- [ ] **AC-2.4:** Agar AI moderation flagged content (NSFW/explicit violence) detect kare, toh video public feed mein publish na ho aur creator ko status `Under Review / Rejected` dikhe.

---

## 3. Vertical Feed & Playback (`F-03`)
- [ ] **AC-3.1:** Cold start ke baad pehla video 1.5 seconds ke andar (4G network par) play hona shuru ho jaye.
- [ ] **AC-3.2:** Slow network (3G / 1 Mbps) par player automatically lower bitrate (360p) par switch kare bina infinite buffering ke.
- [ ] **AC-3.3:** App background mein jaane ya screen lock hone par video audio turant pause ho jaye.
- [ ] **AC-3.4:** Rapidly 20 videos swipe karne par memory leak ya frame drop (< 50 fps) na ho.

---

## 4. Engagement & Counters (`F-04`)
- [ ] **AC-4.1:** Like button ya double-tap karne par UI 100ms ke andar update ho; offline hone par action queue ho ya clear toast message dikhe.
- [ ] **AC-4.2:** Ek user ek video par multiple times tap karke like count artificially inflate na kar sake (idempotent API).
- [ ] **AC-4.3:** Comment mein XSS/HTML tags sanitize hon; banned profanity words filter/block hon; max length `500` characters enforce ho.
- [ ] **AC-4.4:** Shared deep-link mobile browser mein open karne par video preview dikhe aur installed app mein direct post open ho.

---

## 5. Search & Follow Graph (`F-05`)
- [ ] **AC-5.1:** Search query submit karne par P95 API response time `300ms` se kam rahe.
- [ ] **AC-5.2:** Kisi creator ko follow karne par unke naye public posts `Following` tab mein dikhne lagein; unfollow karne par hat jayein.
- [ ] **AC-5.3:** Blocked users search results, comments, aur feed recommendations mein bilkul na dikhein.

---

## 6. Moderation, Privacy & Non-Functional (`F-06`)
- [ ] **AC-6.1:** Report submit hone ke 1 second ke andar video reporting user ki current feed se remove ho jaye.
- [ ] **AC-6.2:** User Settings se "Delete Account" trigger karne par account turant deactivate ho aur DPDP compliance ke tahat 30 days mein permanent data deletion schedule ho.
- [ ] **AC-6.3:** Sabhi API endpoints HTTPS (TLS 1.2+) par run hon aur unauthorized requests par `401/403` status return karein.
