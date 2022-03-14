## /user
As a user without an account, I can create, edit, or delete my account
```
   GET: /api/users/:userId
   GET: /api/users/:userId/reservations
   GET: /api/users/:userId/reviews
   GET: /api/users/:userId/savedRestaurants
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
As a logged in user, I can host a restaurant, edit the restaurant, or delete the restaurant.
```
     GET: /api/restaurants/
     GET: /api/restaurants/:restaurantId
    POST: /api/restaurants/
     PUT: /api/restaurants/:restaurantId
  DELETE: /api/restaurants/:restaurantId
```

## /reservations
As a logged in user, I can book a reservation at a restaurant, edit that reservation, or delete a reservation.
```
     GET: /api/restaurants/:restaurantId/reservations
    POST: /api/restaurants/:restaurantId/reservations
     PUT: /api/restaurants/:restaurantId/reservations/:reservationId
  DELETE: /api/restaurants/:restaurantId/reservations/:reservationId
```

## /review
As a logged in user, I can create, edit or delete a review of a restaurant.
```
     GET: /api/restaurants/:restaurantId/reviews
    POST: /api/restaurants/:restaurantId/reviews
     PUT: /api/restaurants/:restaurantId/reviews/:reviewId
  DELETE: /api/restaurants/:restaurantId/reviews/:reviewId
```
