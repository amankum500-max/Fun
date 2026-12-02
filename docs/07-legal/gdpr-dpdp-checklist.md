# GDPR & India DPDP Act Compliance Checklist

Is checklist ka purpose yeh ensure karna hai ki launch se pehle platform **India ke Digital Personal Data Protection (DPDP) Act** aur **EU/UK GDPR** ke core data privacy requirements ko meet kare.

---

## 1. Lawful Basis & Explicit Consent
- [ ] **Clear Notice (DPDP Section 5 / GDPR Art. 13):** Onboarding aur data collection points par plain language mein bataya gaya hai ki kaunsa personal data kis purpose ke liye collect ho raha hai.
- [ ] **Itemized Consent:** Analytics, personalized feed recommendations, aur marketing/notifications ke liye alag-alag, clear, opt-in consent checkboxes/toggles hain (pre-ticked boxes nahi hain).
- [ ] **Consent Withdrawal:** User Settings se kabhi bhi apni consent withdraw kar sakta hai utni hi aasani se jitni aasani se di thi.
- [ ] **Language Support:** Notice aur consent screens English ke saath Indian regional languages mein available hain.

---

## 2. Children & Verifiable Parental Consent
- [ ] **Age Gate:** Account creation mein birth year / age check implemented hai.
- [ ] **Minor Safeguards (DPDP Section 9 / GDPR Art. 8):** Under-18 (India) ya under-16/country threshold (EU) users ke liye verifiable parental/guardian consent flow design kiya gaya hai.
- [ ] **Harmful Tracking Off:** Minor accounts par behavioral ad tracking, profiling, ya targeted push alerts default off hain.

---

## 3. Data Principal / Data Subject Rights
- [ ] **Access & Portability:** User apna profile, posts, aur account data export/view kar sakta hai.
- [ ] **Correction & Erasure:** User profile details edit kar sakta hai aur "Delete Account" ke zariye account + personal data deletion request raise kar sakta hai.
- [ ] **Grievance Redressal (DPDP):** Designated Grievance Officer ya privacy contact email/form active hai aur response SLA define hai.

---

## 4. Security, Retention & Cross-Border Transfer
- [ ] **Encryption:** Data in-transit (TLS 1.2+) aur data at-rest (AES-256 / managed KMS) encrypted hai.
- [ ] **Access Control & Audit Logs:** Production DB aur moderation tools par role-based access (RBAC), MFA, aur access logs active hain.
- [ ] **Data Retention & Deletion Pipeline:** Inactive logs, OTPs, deleted posts, aur account deletion jobs ke clear retention periods aur automated cleanup scripts define hain.
- [ ] **Cross-Border Transfer:** Agar data India (`ap-south-1`) se bahar transfer/process hota hai, toh applicable restricted/allowed jurisdiction rules aur Standard Contractual Clauses (SCCs) / vendor DPAs verify kiye gaye hain.
- [ ] **Breach Response Plan:** Data breach detect hone par incident response workflow, notification timelines, aur audit trail ready hain.
