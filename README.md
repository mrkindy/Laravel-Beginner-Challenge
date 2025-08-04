# Laravel Beginner Challenge: Build a Simple Blog App

Welcome to your first practical Laravel challenge!  
This task is designed to reinforce the key concepts of Laravel by building a basic personal blog application.

The repository starts off empty with just this README file.  
Your goal is to create the application, push your implementation, and submit a Pull Request for review.

---

## Project Overview: Personal Blog Website

Your task is to develop a lightweight blog system with the following three core pages:

- A homepage that lists all blog posts
- A dedicated page for viewing each article
- A static page such as “About Me”

Additionally, implement a basic login-only authentication system for the blog owner (no registration needed), allowing access to:

- Manage categories (create / edit / delete)
- Manage tags
- Manage articles

For authentication, you can use [Laravel Breeze](https://laravel.com/docs/10.x/starter-kits#laravel-breeze) (with Tailwind CSS) or any other starter kit you're comfortable with. The UI design is not a priority here.

---

## Database Requirements

- Each article must have a title (required), body content (required), and an optional image
- An article should belong to one category only but may be associated with multiple tags

---

## What You Should Practice

### ✅ Routing & Controllers

- Define routes with closures or `Route::view`
- Link routes to controller methods
- Use dynamic route parameters
- Apply route names
- Group routes under common prefixes or middleware

### ✅ Blade Templating

- Render dynamic content using Blade syntax
- Use conditionals and loops (`@if`, `@foreach`, etc.)
- Create reusable layouts using `@extends`, `@section`, and `@yield`
- Include partials with `@include`
- Build and reuse Blade components

### ✅ Authentication

- Use the default User model to fetch user data
- Protect routes using `auth` middleware
- Check authentication status in controllers and views

### ✅ Working with Databases

- Define tables using Laravel migrations
- Connect controllers to models and views using MVC
- Implement relationships: `belongsTo`, `hasMany`, `belongsToMany`
- Use eager loading to prevent N+1 query issues

### ✅ Complete CRUD Operations

- Utilize `Route::resource` and resourceful controllers
- Build forms with validation (Form Request or controller-level)
- Handle file uploads and store images in the filesystem
- Paginate data in tables

---

Good luck and have fun learning Laravel! 🚀
