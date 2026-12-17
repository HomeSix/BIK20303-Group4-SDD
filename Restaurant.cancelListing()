1. START
2. Restaurant selects a surplus food listing to cancel.
3. System retrieves the listing using the Listing ID and Restaurant ID.
4. System checks whether the listing exists and belongs to the restaurant.
5. IF the listing does not exist or its status is not "Posted", "Matched" or "Accepted":
   - Return FALSE.
6. System checks for all offers with "Queued" or "Pending" status.
7. System expires all queued and pending offers.
8. IF the listing status is "Accepted":
   - System retrieves the associated delivery.
   - System marks the delivery as failed with the reason "Cancelled by restaurant".
9. System updates the listing status to "Cancelled".
10. System returns TRUE.
11. END
