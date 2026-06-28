# Suggested Native API Contract for Hamilton Cargo

This file is a **proposed** backend API contract for a later fully native Android app.
It is not a claim that the live site already exposes these endpoints.

## Suggested endpoints
- `POST /api/quotes`
- `POST /api/bookings`
- `POST /api/payments`
- `POST /api/payments/{id}/verify`
- `GET /api/tracking/{trackingId}`
- `GET /api/routes`
- `GET /api/news`

## Example JSON fields
### Quote request
```json
{
  "pickup": "Adama",
  "delivery": "Djibouti",
  "weightTon": 20,
  "truckType": "heavy",
  "loadType": "standard"
}
```

### Booking response
```json
{
  "bookingReference": "HA-2026-65743",
  "totalAmountEtb": 27635,
  "minFirstPaymentEtb": 4145.25,
  "maxFirstPaymentEtb": 13817.5,
  "status": "Awaiting payment"
}
```

### Payment verification response
```json
{
  "verified": true,
  "trackingId": "HT-2026-903214",
  "message": "Payment verified and tracking number issued."
}
```
