# Relationships — Conceptual

- User may have one Provider profile.
- Provider offers Services and has Skills/Certifications.
- Client creates ServiceRequests.
- A ServiceRequest may become a Booking.
- Booking may have one or more Payment attempts.
- Successful Payment may create an Escrow.
- Booking completion may authorize Review.
- Reviews and other verified events feed Trust.
- A Dispute can reference a Booking and associated financial objects.
- Messages belong to Conversations between participants.
- Critical actions generate Audit events.
