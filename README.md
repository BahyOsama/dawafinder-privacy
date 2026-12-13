# dawafinder-privacy
Privacy Policy for DawaFinder | رادار الدواء
# Privacy Policy — DawaFinder | رادار الدواء

**Last Updated: December 2026**
**Effective Date: December 2026**

---

## 1. Introduction

Welcome to **DawaFinder** ("we," "our," or "us"), operated as a unified medicine
availability platform for Egypt. DawaFinder helps users search for medicines,
locate nearby pharmacies, donate medicines, and enables pharmacies and
pharmaceutical companies to manage inventory.

This Privacy Policy explains how we collect, use, store, share, and protect your
personal information when you use the DawaFinder mobile application and related
services (collectively, the "Service").

By using DawaFinder, you agree to the practices described in this policy. If you
do not agree, please do not use the Service.

**This policy is drafted to align with:**
- Egypt's Personal Data Protection Law No. 151 of 2020 (PDPL)
- Google Play Developer Program Policies (Data Safety & Health Apps)
- Apple App Store Review Guidelines (Privacy)
- GDPR principles for users located in the European Economic Area (EEA)

---

## 2. Who We Are

**Data Controller:** DawaFinder

**Contact for Privacy Matters:**
📧 privacy@dawafinder.app

**App Name:** DawaFinder | رادار الدواء

**Platform:** Mobile application (Android & iOS)

---

## 3. Information We Collect

We follow the principle of **data minimization** — we collect only what is
necessary to operate DawaFinder.

### 3.1 Information You Provide Directly

| Category | Examples | Why We Need It |
|---|---|---|
| **Account Information** | Full name, email address, phone number, password (hashed) | To create and secure your account |
| **Profile Information** | Profile photo, city, governorate | To personalize your experience and show nearby pharmacies |
| **Donation Information** | Medicine name, quantity, expiry date, photos of donated medicines | To list and manage medicine donations |
| **Pharmacy / Company Information** | Business name, license number, address, working hours | To verify and display pharmacy or company listings |
| **Communications** | Messages sent to our support team | To respond to your inquiries |

### 3.2 Information Collected Automatically

| Category | Examples | Why We Need It |
|---|---|---|
| **Device Information** | Device model, operating system, app version, unique device identifiers | For app functionality, security, and crash reporting |
| **Usage Data** | Search queries, medicines viewed, features used, timestamps | To improve search results and understand how the app is used |
| **Log Data** | IP address, access times, error logs | For security, fraud prevention, and troubleshooting |

### 3.3 Information Collected with Your Permission

| Permission | What We Access | Purpose | You Can Disable It |
|---|---|---|---|
| **Location** (approximate & precise) | Your device's GPS location | To show nearby pharmacies and medicine availability in your area | Yes — in device settings |
| **Camera** | Camera feed | To scan medicine barcodes and upload photos of donated medicines | Yes — in device settings |
| **Photo Library / Storage** | Selected images | To upload medicine images or your profile picture | Yes — in device settings |
| **Microphone** (optional) | Voice input | For voice search of medicine names | Yes — in device settings |
| **Notifications** | Push notification token | To alert you when a medicine you searched for becomes available | Yes — in device settings |

**We never access your camera, microphone, location, or photo library in the
background. Permissions are requested only when you use the relevant feature,
and only for the minimum scope necessary.**[reference:0]

### 3.4 Health-Related Information

DawaFinder is a **medicine availability platform** — it is **not** a medical
records system, and we do **not** store your personal medical history, diagnoses,
or prescriptions.

However, because you may search for medicines or donate medicines, some
information you provide could **imply health conditions**. Under Egypt's PDPL,
health data is classified as **sensitive personal data** and requires additional
protection.[reference:1][reference:2]

**Our commitment:**
- We do **not** use your search queries to build a personal health profile.
- Search queries are **aggregated and anonymized** before being used for
  analytics or trending features.
- Donation listings show only the medicine name, quantity, and expiry date —
  **never the donor's identity** unless the donor chooses to disclose it.
- We do **not** sell health-related data to third parties.

---

## 4. How We Use Your Information

We use your information only for the following purposes:

1. **To provide the Service** — enabling medicine search, pharmacy location,
   donation listings, and inventory management.
2. **To personalize your experience** — showing pharmacies and medicines relevant
   to your location.
3. **To send alerts you request** — notifying you when a medicine becomes
   available (only if you enable this feature).
4. **To verify pharmacies and companies** — confirming business licenses to
   protect users from fraudulent listings.
5. **To improve the Service** — analyzing aggregated usage patterns to make
   search faster and more accurate.
6. **To ensure security** — detecting and preventing fraud, abuse, and
   unauthorized access.
7. **To comply with legal obligations** — responding to lawful requests from
   Egyptian authorities when required by law.

**We do NOT use your data for:**
- Advertising or targeted marketing
- Selling to data brokers
- Building personal health profiles
- Any purpose unrelated to the Service

---

## 5. How We Share Your Information

We **never sell** your personal data. We share information only in these limited
circumstances:

### 5.1 With Other Users (Public Information)

- **Pharmacy and company listings** (name, address, working hours, contact
  details) are **publicly visible** — this is essential to the Service.
- **Donation listings** show the medicine name, quantity, expiry date, and
  photos — **not** the donor's personal contact details unless the donor
  chooses to share them.

### 5.2 With Service Providers

We use trusted third-party services to operate DawaFinder:

| Provider | Purpose | Data Location |
|---|---|---|
| **Supabase** | Database, authentication, file storage | Hosted on AWS (region selected by us)[reference:3] |
| **Google Play Services** | App distribution, crash reporting | Global |
| **Apple App Store Services** | App distribution | Global |
| **Sentry** (if enabled) | Crash and error monitoring | Global |

These providers process data **only on our instructions** and are bound by
contractual confidentiality obligations. Supabase maintains **ISO 27001**
certification and supports **GDPR-compliant data processing agreements
(DPA)**.[reference:4]

### 5.3 For Legal Reasons

We may disclose information if required by Egyptian law, court order, or
regulatory authority, or if necessary to protect the safety of users or the
public.

### 5.4 Business Transfers

If DawaFinder is acquired or merged, user information may be transferred as part
of the transaction. We will notify you before your data becomes subject to a
different privacy policy.

---

## 6. Data Storage and Security

### 6.1 Where We Store Data

Your data is stored on **Supabase** infrastructure, hosted on **Amazon Web
Services (AWS)** . We select the hosting region to balance performance for
Egyptian users with legal requirements.[reference:5]

### 6.2 How We Protect Data

We implement **industry-standard technical and organizational measures**,
including:

- **Encryption in transit** (TLS/HTTPS for all communications)
- **Encryption at rest** (database and file storage encryption)
- **Row-Level Security (RLS)** in the database — users can only access their own
  data[reference:6]
- **Hashed passwords** (we never store plain-text passwords)
- **API keys and secrets** stored securely, never in the mobile app
- **Regular security reviews** and dependency updates
- **Access controls** limiting who within our team can access user data

### 6.3 Data Retention

We retain your personal data only as long as necessary:

| Data Type | Retention Period |
|---|---|
| Account information | Until you delete your account |
| Search queries (anonymized) | Up to 12 months for analytics |
| Donation listings | Until the donation is completed or expires |
| Pharmacy/company listings | Until the account is closed |
| Security logs | Up to 90 days (unless required for an investigation) |

When you delete your account, we delete or anonymize your personal data within
**30 days**, except where we are legally required to retain it.

---

## 7. Your Rights

Under Egypt's PDPL and applicable privacy laws, you have the right to:

| Right | What It Means |
|---|---|
| **Access** | Request a copy of the personal data we hold about you |
| **Correction** | Ask us to correct inaccurate or incomplete data |
| **Deletion** | Ask us to delete your account and personal data |
| **Restriction** | Ask us to limit how we use your data |
| **Objection** | Object to certain types of processing |
| **Portability** | Receive your data in a machine-readable format |
| **Withdraw Consent** | Revoke any permission you previously granted (e.g., location, camera) |

**To exercise any of these rights**, email us at **privacy@dawafinder.app**.
We will respond within **30 days**. You may also delete your account directly
from the app's Settings screen.

**For users in the EEA:** You have additional rights under GDPR, including the
right to lodge a complaint with your local data protection authority.[reference:7]

---

## 8. Children's Privacy

DawaFinder is **not intended for children under 13 years of age**. We do not
knowingly collect personal data from children. If we learn that a child under 13
has provided us with personal data, we will delete it promptly.

If you are a parent or guardian and believe your child has used DawaFinder,
please contact us at **privacy@dawafinder.app**.

**For users in Egypt:** Children's data is classified as sensitive personal data
under the PDPL, and we take additional precautions to prevent its
collection.[reference:8]

---

## 9. International Data Transfers

DawaFinder is operated from Egypt. Your data may be transferred to and processed
in countries where our service providers operate (including the United States
and the European Union, depending on the Supabase region we select).

When we transfer data outside Egypt, we ensure appropriate safeguards are in
place, including standard contractual clauses and reliance on providers with
adequate data protection certifications (such as Supabase's ISO 27001 and GDPR
compliance).[reference:9]

---

## 10. Third-Party Links and Services

DawaFinder may contain links to third-party websites or services (e.g., Google
Maps for directions, WhatsApp for contacting pharmacies). We are **not
responsible** for the privacy practices of these third parties. We encourage you
to read their privacy policies before providing any personal information.

---

## 11. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. When we do:

- We will update the **"Last Updated"** date at the top of this page.
- For **material changes**, we will notify you through the app or by email
  before the change takes effect.
- Your continued use of DawaFinder after the effective date constitutes
  acceptance of the updated policy.

We encourage you to review this page periodically.

---

## 12. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy
or your personal data, please contact us:

📧 **Email:** dev.bahy1@gmail.com

🌐 **Website:** https://dawafinder.app

📍 **Location:** Cairo, Egypt

We aim to respond to all privacy-related inquiries within **30 days**.

---

## 13. Governing Law

This Privacy Policy is governed by the laws of the **Arab Republic of Egypt**,
including the Personal Data Protection Law No. 151 of 2020 and its executive
regulations.[reference:10]

Any disputes arising from this policy shall be subject to the exclusive
jurisdiction of the courts of Cairo, Egypt.

---

**© 2026 DawaFinder. All rights reserved.**

*DawaFinder — Your Medicine, Everywhere.*
*رادار الدواء — دواؤك، في كل مكان.*
