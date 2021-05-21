# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
  + ```POST /api/users``` - submit account creation form
  + ```PUT /api/users``` - Update account info
  + ```POST /api/users/login``` - login to account

## Regions
  + ```GET /api/regions``` - load regions for menu display
  + ```GET /api/regions/:id``` - load project feed for specific region

## Projects
  + ```POST /api/projects``` - create project
  + ```GET /api/projects/:id``` - view project
  + ```PUT /api/projects/:id``` - update project
  + ```POST /api/projects/:id/donations``` - donate to project
  + ```POST /api/projects/:id/cancel``` - cancel project

## Search
  + ```POST /api/search/``` - submit search form


