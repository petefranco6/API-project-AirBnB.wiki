## AirBnb Store Shape:

```js
store = {
  session: {},
  spots: {
    // Notice there are two slices of state within spots. This is to handle your two different routes for getting a spot.
    // Refer to your API Docs to get more information.
    spots: [spotData],
    ownedSpots:[],
    spot:{}
    },
    // Notice singleSpot has more data that the allSpots slice. Review your API Docs for more information.
  bookings: {
      bookings:[]
   }
};
```
