# Providers

Provider profile, categories, skills, certifications, availability, verification state and service zones.

Verification levels and verifier are decided in Q-003 (2026-12-26): see
`docs/06-features/providers/q-003-kyc-kyb-decision.md`.

- **L1 identity** (document + liveness/screening) for every provider before the first booking;
  **L2 licence/diploma** only for regulated categories (list fixed by compliance with counsel);
  **L3 KYB** (RCCM, IFU, legal representative, address) for registered businesses; clients stay
  at verified phone + email.
- A provider may create and edit a profile while `PENDING` but is not bookable until `VERIFIED`
  at the level the category requires. Each category carries its required verification level; a
  regulated category cannot go live until its required document type is defined with counsel.
- **Verifier:** an eKYC vendor for L1 (must cover CNIB and the new AES biometric card), a NAFA
  admin for licences, business files and exceptions. Fallback if no vendor contract before
  launch: manual NAFA admin review. Vendor contract, processor terms and ARCOD transfer
  authorisation are launch gates.
- **Public profile:** a badge ("Identité vérifiée", "Professionnel vérifié", "Entreprise
  vérifiée") and the verification date/category; never a document or ID number.
- **Evidence:** private encrypted object storage (shared with dispute evidence); raw image
  deleted after the decision (configured delay, e.g. 30 days, confirmed with counsel); result,
  type, date, reviewer and a reference kept.
- The schema stays v1.2: `provider_verifications.verification_type` carries the level/type; the
  required level per category is a future category attribute (with `CAT-001`).
