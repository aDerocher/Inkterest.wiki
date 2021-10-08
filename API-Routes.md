# API Documentation

## `/` (Home page)
* POST /login
* POST /signup

## `/users` 
* GET /users/
* POST /users/:id/follow
* DELETE /users/:id/follow

## `/canvases`
* To view all the users canvases:
  * GET /users/:id
* To create a new canvas:
  * POST /users/:id/new-canvas
* To view 1 canvas of a user:
  * GET /users/:id/canvases/:id
* To add 1 Ink to a new or existing canvas:
  * POST /canvases/:id

## `/inks`
* To view 1 specific Ink:
  * GET /inks/:id
* To edit an existing ink:
  * PATCH /inks/:id
* To delete an ink:
  * DELETE /inks/:id
* To create a new ink:
  * POST /users/:id/new-ink
