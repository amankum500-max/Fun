# User Flows (MVP / V1)

Is document mein platform ke 6 core end-to-end user journeys define kiye gaye hain. Har flow mein happy path, edge cases, aur system actions shamil hain.

---

## Flow 1: Onboarding & Authentication (Phone/OTP & Guest Browse)
1. **App Launch:** User app open karta hai -> Splash screen -> Language selector (Hindi, English, Regional) dikhta hai.
2. **Guest Preview (Optional):** User bina login ke "Explore Feed" par tap karke max 5 videos dekh sakta hai. Like, comment, follow, ya upload par tap karte hi login sheet open hoti hai.
3. **Login Input:** User 10-digit mobile number (ya Google/Email) enter karta hai -> "Send OTP" tap karta hai.
4. **OTP Verification:** SMS/WhatsApp par 6-digit OTP aata hai -> Auto-read ya manual entry -> Backend token verify karta hai.
   - *Error State:* Galat OTP par inline error dikhta hai; 30 sec baad "Resend OTP" active hota hai; 5 failed attempts par 15-min cooldown lagta hai.
5. **New vs Returning User Check:**
   - **Returning User:** Seedha Personalized Home Feed par land karta hai.
   - **New User:** Profile Setup screen par jaata hai -> Unique `@handle` (real-time availability check), Display Name, aur optional Avatar set karta hai -> 3+ Interest Categories (Comedy, Tech, Education, Music, Sports) select karta hai -> Home Feed par land karta hai.

---

## Flow 2: Vertical Feed Consumption & Discovery
1. **Feed Load:** App `/feed/home` se first batch (5–10 video items) fetch karta hai aur pehla video auto-play hota hai (muted/unmuted state user preference ke hisaab se).
2. **Pre-fetching:** Jab user Video #1 dekh raha hota hai, player background mein Video #2 aur #3 ke initial HLS segments buffer karta hai.
3. **Swipe Navigation:**
   - Swipe Up -> Next video play hota hai; pichle video ka watch-time event Kafka (`feed.impressions`) ko bheja jaata hai.
   - Swipe Down -> Previous video par wapas jaata hai.
4. **Tab Switch:** Top bar se user `Following` (sirf followed creators) aur `For You` (ranked discovery) ke beech switch kar sakta hai.
5. **Empty / Offline State:** Internet drop hone par cached videos play hote hain; cache khatam hone par "No Internet — Retry" banner dikhta hai.

---

## Flow 3: Short Video Creation & Upload Pipeline
1. **Create Trigger:** Bottom navigation bar ke `+` button par tap -> Camera & Mic permissions check hoti hain.
2. **Capture / Select:**
   - **Record:** 15s, 30s, ya 60s timer select karke hold/tap se record karta hai (speed, basic filter, aur audio track selection ke saath).
   - **Gallery Upload:** Phone gallery se MP4/MOV video select karta hai -> Trim tool se max 60s clip cut karta hai.
3. **Edit & Preview:** Auto-captions toggle, text overlay, aur cover frame select karta hai -> "Next" tap karta hai.
4. **Post Metadata:** Caption (max 300 chars), `#hashtags`, language tag, aur visibility (`Public` / `Followers Only`) set karta hai -> "Post" tap karta hai.
5. **Background Upload & Processing:**
   - Client pre-signed S3 URL request karta hai aur chunked upload shuru karta hai (top progress bar ke saath).
   - Upload complete hote hi `media.uploaded` event trigger hota hai -> Transcoding (360p, 480p, 720p HLS) + AI NSFW/Safety check chalta hai.
   - Pass hone par post creator ke profile aur followers feed mein live ho jaata hai; fail hone par creator ko policy reason notification milta hai.

---

## Flow 4: Engagement (Like, Comment, Share, Bookmark)
1. **Like:** Double-tap on video ya Heart icon tap -> Optimistic UI update (turant red heart + count +1) -> Async API call (`user.engagement`).
2. **Comment:** Comment icon tap -> Bottom drawer khulta hai -> Top comments load hote hain -> User text enter karke send karta hai -> Comment list mein top par add hota hai (creator reply aur comment delete/report options ke saath).
3. **Share:** Share icon tap -> Native share sheet khulti hai (WhatsApp, Instagram, Copy Link) with deep-link URL (`https://app.domain.com/v/{post_id}`) aur optional watermarked download.
4. **Bookmark:** Save icon tap -> Video user ke private "Saved" collection mein add ho jaata hai.

---

## Flow 5: Search & Creator Profile Follow
1. **Search Open:** Search icon tap -> Trending hashtags aur suggested creators dikhte hain.
2. **Query & Results:** User keyword type karta hai -> Debounced autocomplete (300ms) -> Results 3 tabs mein dikhte hain: `Top`, `Creators`, `Videos`, `Tags`.
3. **Profile Visit:** Creator handle par tap -> Profile screen (Bio, Follower/Following count, Likes count, Video Grid) open hoti hai.
4. **Follow Action:** "Follow" button tap -> Optimistic state change to "Following" -> Follow graph update hota hai aur creator ko notification jaati hai.

---

## Flow 6: Trust, Safety, Report & Block
1. **Report Trigger:** Video ke `...` (More) menu ya Long-press par tap -> "Report" select karta hai.
2. **Reason Selection:** Category choose karta hai (Spam, Nudity/Sexual Content, Hate Speech, Violence, Copyright, Misinformation) -> Optional note likh kar submit karta hai.
3. **Immediate Action:** Reported video user ki feed se turant hide ho jaata hai; high-severity reports moderation queue mein top priority par jaate hain.
4. **Block User:** Profile ya menu se "Block" confirm karne par blocked user ke posts, comments, aur profile search results hide ho jaate hain aur unfollow force hota hai.
