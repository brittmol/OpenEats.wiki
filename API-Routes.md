## /user
As a user without an account, I can create or delete my account
```
   GET: /api/users
   GET: /api/users/:userId
  POST: /api/users
   PUT: /api/users/:userId
DELETE: /api/users/:userId
```

## /session
As a user with an account, I can log in and log out of my account
```
  POST: /api/session
DELETE: /api/session
```

## /restaurants
As a logged in user, I can host a spot, edit the spot, or delete the spot.
```
     GET: /api/spots/
     GET: /api/spots/:spotId
    POST: /api/spots/
     PUT: /api/spots/:spotId
  DELETE: /api/spots/:spotId
```

## /booking
As a logged in user, I can book a spot, edit that booking, or delete a booking.
```
     GET: /api/bookings
    POST: /api/bookings
     PUT: /api/bookings/:bookingId
  DELETE: /api/bookings/:bookingId
```

## /review
As a logged in user, I can create, edit or delete a review on a spot.
```
     GET: /api/user/review
     GET: /api/spot/:spotId/reviews
    POST: /api/spot/:spotId/reviews
     PUT: /api/user/:userId/reviews/:reviewId
  DELETE: /api/user/:userId/reviews/:reviewId
```
