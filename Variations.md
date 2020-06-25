# Variations
"Variations" hold data regarding past variations on the Hip Hop Xpress. You can view them on the Hip Hop Xpress website [here](https://publish.illinois.edu/hiphopxpress/sample-page/).

## The Variation object
```json
{
  "id": 0,
  "name": "B.E.A.T.S. Trailer",
  "date": "2012-2018",
  "description": [
    "With the Airstream trailer no longer available, Dr. Patterson located...",
    "This trailer, too, required rental of a vehicle to pull it to various...",
  ],
  "images": [
    {
      "url": "https://publish.illinois.edu/.../IPoweredTrailer.jpg",
      "caption": "",
      "componentImage": true,
    },
    {
      "url": "https://publish.illinois.edu/.../HipHopXpressSideViewTrailer.jpg",
      "caption": "",
      "componentImage": false,
    },
  ]
}
```

## Endpoints

### Overview
A quick overview of all endpoints related to Variations on the Hip Hop Xpress
```javascript
   POST /v1/variations
    GET /v1/variations

    GET /v1/variations/:id
    PUT /v1/variations/:id
 DELETE /v1/variations/:id

   POST /v1/variations/:id/images
    GET /v1/variations/:id/images

   POST /v1/variations/:id/description
    GET /v1/variations/:id/description
```

### Usage
All use cases for the Variations endpoints:

**Collection wide:**
* [Create variation: `POST /v1/variations`](#create-variation)
* [Retrieve all variations: `GET /v1/variations`](#retrieve-all-variations)

**Variation specific:**
* [Retrieve a variation: `GET /v1/variations/:id`](#retrieve-variation)
* [Update a variation: `PUT /v1/variations/:id`](#update-variation)
* [Delete a variation: `DELETE /v1/variations/:id`](#delete-variation)

**Variation data specific:**
* [Add images for variation: `POST /v1/variations/:id/images`](#add-images)
* [Retrieve images for variation: `GET /v1/variations/:id/images`](#retrieve-images)
* [Add text to variation description: `POST /v1/variations/:id/description`](#add-to-description)
* [Retrieve variation's description`GET /v1/variations/:id/description`](#retrieve-description)

### Create variation

### Retrieve all variations

### Retrieve variation

### Update variation

### Delete variation

### Add images

### Retrieve images

### Add to description

### Retrieve description



