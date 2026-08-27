# Project: Company Website for a Hotel

### Project Objective

Build a professional, modern, and responsive **company website for a hotel** using Laravel.

The purpose of this project is to practice **Laravel website structure, routing, controllers, Blade templates, layouts, reusable components, and basic frontend design**.

**Do not use a database.** All information can be static or stored in arrays.

---

## 1. Home Page

Create an attractive landing page for the hotel.

The page should contain:

* Large hero section with a **high-quality hotel image**
* Hotel name and a short tagline
* Short introduction about the hotel
* A prominent **“Book Your Stay”** or **“Make a Reservation”** button
* Brief section showing hotel highlights, for example:

  * Comfortable Rooms
  * Swimming Pool
  * Restaurant
  * Free Wi-Fi
  * Conference Facilities
* Featured rooms section with images
* Short “About Our Hotel” section
* Customer testimonials
* Call-to-action section encouraging visitors to make a reservation
* Footer containing contact information and useful links

The hero image should be **high resolution and visually attractive**, preferably showing the hotel exterior, reception, room, or another premium hotel scene.

---

## 2. About Us Page

Create a page explaining the hotel.

Include:

* Hotel story
* Mission
* Vision
* Hotel values
* Why customers should choose the hotel
* A large, high-quality hotel image
* A small section introducing the hotel team or management

The page should feel like a real company's **About Us** page rather than just a block of text.

---

## 3. Rooms Page

Create a page displaying the hotel's available room types.

For example:

* Standard Room
* Deluxe Room
* Executive Room
* Family Room
* Presidential Suite

Each room should have:

* High-quality image
* Room name
* Short description
* Number of guests
* Bed type
* Price per night
* Important facilities
* **“View Details”** button

The rooms can be represented using an array rather than a database.

For example, the page should conceptually work like:

```text
Rooms
 ├── Standard Room
 ├── Deluxe Room
 ├── Executive Room
 ├── Family Room
 └── Presidential Suite
```

---

## 4. Room Details Page

When a visitor selects a room, they should be taken to a separate room details page.

Example URL structure:

```text
/rooms/1
/rooms/2
/rooms/3
```

The page should display:

* Large room image
* Room name
* Price
* Detailed description
* Room capacity
* Bed type
* Room size
* Available facilities
* Additional room images
* “Book This Room” button
* Link back to all rooms

If a visitor enters an invalid room ID, the website should display a friendly **“Room Not Found”** page instead of breaking.

---

## 5. Services Page

Create a page showing the services offered by the hotel.

Examples:

* Restaurant
* Swimming Pool
* Airport Transfer
* Room Service
* Laundry
* Conference Room
* Gym
* Free Wi-Fi
* Spa

Each service should have:

* Image or suitable visual
* Service name
* Short description

The design should make the services visually attractive rather than displaying only a list of text.

---

## 6. Gallery Page

Create a hotel photo gallery.

Include high-quality images showing things such as:

* Hotel exterior
* Reception
* Bedrooms
* Restaurant
* Swimming pool
* Conference room
* Garden
* Guest areas

Images should be **large, sharp, and professionally presented**.

The gallery should have a visually appealing grid layout.

---

## 7. Contact Us Page

Create a contact page containing:

* Hotel address
* Phone number
* Email address
* Opening/contact hours
* Simple contact form

The contact form can be **visual only** for this project.

It does not need to save anything to a database.

The page should also contain a section for the hotel's location/map, but an actual map integration is not required.

---

## 8. Reservation Page

Create a simple reservation page.

The visitor should be presented with a form containing:

* Full name
* Phone number
* Email
* Check-in date
* Check-out date
* Number of guests
* Room type
* Special request

For this project, the form does **not** need to save data.

After submission, simply display a friendly confirmation message such as:

> Thank you for your reservation request. Our team will contact you shortly.

---

# Website Navigation

The website should have a consistent navigation bar across all pages.

Suggested navigation:

```text
Home
About
Rooms
Services
Gallery
Contact
Book Now
```

The navigation should work correctly between pages.

The current page should be visually identifiable if possible.

---

# Shared Website Layout

All pages should share the same general structure:

```text
Header / Navigation
        ↓
Page Content
        ↓
Footer
```

The developer should avoid copying the entire header and footer into every Blade file.

Create a **reusable Blade layout** and use it across the website.

---

# Design Requirements

The website should look like a **real hotel company's website**, not a basic student HTML page.

### Images

* Use **high-quality images**
* Avoid blurry or stretched images
* Images should have appropriate dimensions for their purpose
* Use different images throughout the website
* Maintain consistent image aspect ratios where appropriate
* Add meaningful `alt` text to images

### Responsive Design

The website should work properly on:

* Desktop
* Laptop
* Tablet
* Mobile phone

The navigation and image galleries should adapt to smaller screens.

### Visual Design

She should choose her own:

* Hotel name
* Logo/text branding
* Color palette
* Typography
* Layout
* Images
* Icons

The goal is **not to copy a specific hotel website**. She should make her own design decisions.

---

# Laravel Requirements

The project should demonstrate basic Laravel concepts.

She should use:

* Laravel routes
* Controllers
* Blade templates
* Blade layouts
* Blade components where appropriate
* Route parameters
* Passing data from controllers to views
* Blade loops
* Blade conditional statements
* Static arrays for hotel/room data

### No need for:

* Database
* Migrations
* Models
* Eloquent
* Authentication
* APIs
* Laravel packages
* Payment integration
* Admin dashboard

---

# Expected Website Flow

A visitor should be able to navigate naturally through the website:

```text
Home
 │
 ├── About
 │
 ├── Rooms
 │     │
 │     ├── Standard Room
 │     ├── Deluxe Room
 │     ├── Executive Room
 │     └── Room Details
 │              │
 │              └── Book This Room
 │
 ├── Services
 │
 ├── Gallery
 │
 ├── Contact
 │
 └── Book Now
```

### Important condition

The website should **not feel like a collection of unrelated pages**. All pages should feel like parts of the same professional hotel website.

The main goal of the exercise is for her to independently figure out **how to structure the Laravel project, create the routes, decide which routes need controllers, organize Blade views, pass information between the controller and views, and create reusable layouts/components**.
