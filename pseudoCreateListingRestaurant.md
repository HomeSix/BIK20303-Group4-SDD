### Restaurant.createListing()

```text
1.  START
2.  INPUT listingData
3.  SET listing = NEW SurplusListing(listingData)
4.  SET listing.restaurantID = this.restaurantID
5.  IF listing.pickupAddress is empty THEN
6.      SET listing.pickupAddress = this.address
7.  ENDIF
8.  SET listing.postedAt = NOW()
9.  IF listing.validateListing() == FALSE THEN
10.     DISPLAY validation messages on the form
11.     RETURN NULL
12.     GOTO END
13. ENDIF
14. SET listing.status = "Posted"
15. SAVE listing
16. CALL MatchingEngine.matchListing(listing)    // opens Smart matching (R3)
17. RETURN listing
18. END
```
