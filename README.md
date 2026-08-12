# Savory Table Collective

Build a modern, premium, fully responsive restaurant website.

PROJECT GOAL

Create a beautiful restaurant website that feels professional, luxurious, appetizing, and trustworthy. The website should work perfectly on desktop, tablet, and mobile.

The website should be designed to help visitors:

Discover the restaurant

View the menu

Make a reservation

Order food online

Learn about the restaurant

Find the restaurant location and contact information

Contact the restaurant easily

DESIGN STYLE

Use a modern premium restaurant aesthetic.

Design direction:

Elegant and sophisticated

Clean layouts

Large high-quality food imagery

Warm, inviting colors

Excellent typography

Subtle animations and hover effects

Plenty of whitespace

Premium restaurant feel without looking overly complicated

Suggested color palette:

Background: warm cream / off-white

Primary: deep charcoal or almost-black

Accent: rich gold / warm orange

Secondary: dark brown

Text: dark charcoal

Buttons: gold/orange with dark text

Use high-quality placeholder food images where real restaurant images are not available.

Make sure the contrast and typography are accessible.

WEBSITE STRUCTURE

Create the following pages:

1. HOME PAGE

Create an impressive hero section with:

Restaurant name:
"THE SAVORY TABLE"

Headline:
"Exceptional Food. Unforgettable Moments."

Subheadline:
"Experience carefully crafted dishes, warm hospitality, and an atmosphere designed for memorable dining."

Primary CTA:
"Reserve a Table"

Secondary CTA:
"View Menu"

Hero image:
Use a beautiful premium restaurant/food image.

Below the hero, add:

Featured Dishes

Display 4 popular dishes with:

Image

Dish name

Short description

Price

"Order Now" button

Example dishes:

Grilled Ribeye Steak

Truffle Pasta

Pan-Seared Salmon

Signature Chocolate Dessert

About Section

Create a short section introducing the restaurant.

Heading:
"Where Great Food Meets Great Moments"

Include an image and a short story explaining the restaurant's passion for quality ingredients, excellent cooking, and hospitality.

Add button:
"Discover Our Story"

Why Choose Us

Create 3–4 feature cards:

Fresh Ingredients

Expert Chefs

Warm Hospitality

Memorable Dining

Use elegant icons.

Customer Reviews

Create a testimonials section with 3–5 customer reviews.

Example:
"The food was incredible, the atmosphere was beautiful, and the service was exceptional. We will definitely be coming back."

Display:

Customer name

Star rating

Review

Reservation CTA

Create a visually attractive section encouraging users to book a table.

Heading:
"Your Table Is Waiting"

Button:
"Make a Reservation"

Newsletter

Add a simple newsletter signup section:
"Stay in the Loop"

Input:
"Enter your email"

Button:
"Subscribe"

Footer

Include:

Restaurant logo/name

Short description

Navigation links

Opening hours

Address

Phone number

Email

Social media icons

Copyright

2. MENU PAGE

Create a beautiful restaurant menu page.

Menu categories:

Starters

Soups & Salads

Main Courses

Pasta

Seafood

Desserts

Drinks

Each menu item should have:

Food image

Name

Description

Price

Dietary tags where appropriate

"Add to Order" button

Add category filter buttons at the top.

The menu should be easy to browse on mobile.

3. ONLINE ORDERING

Create an online ordering experience.

Users should be able to:

Browse menu

Add items to cart

Increase/decrease quantity

Remove items

See subtotal

See delivery/service fee

See total

Proceed to checkout

Create a cart sidebar or cart page.

Checkout should collect:

Full name

Phone number

Email

Delivery address

Order notes

Delivery or pickup selection

Payment method

Include a clear "Place Order" button.

For now, use mock/sample payment functionality if a real payment gateway is not configured.

Structure the application so a real payment provider can be integrated later.

4. RESERVATION PAGE

Create a reservation booking page.

Reservation form should include:

Name

Email

Phone

Date

Time

Number of guests

Special requests

Add a "Book Table" button.

After submission, show a beautiful confirmation message.

Example:
"Your reservation request has been received. We look forward to welcoming you."

Structure the reservation functionality so it can later connect to a real database/backend.

5. ABOUT PAGE

Create an elegant About Us page.

Include:

Restaurant story

Chef section

Restaurant philosophy

Quality ingredients

Restaurant interior imagery

Team section

Timeline/history

Create a premium visual presentation rather than a simple wall of text.

6. CONTACT PAGE

Create a contact page containing:

Restaurant address

Phone

Email

Opening hours

Contact form

Map placeholder

Social media links

Contact form fields:

Name

Email

Phone

Message

Add a "Send Message" button.

7. GALLERY PAGE

Create a restaurant photo gallery.

Include categories:

Food

Restaurant

Events

Behind the Scenes

Use a responsive masonry/grid layout.

Images should open in a lightbox when clicked.

NAVIGATION

Create a sticky navigation bar.

Navigation links:

Home

Menu

About

Gallery

Reservations

Contact

Add prominent buttons:
"Order Online"
"Reserve a Table"

On mobile:

Use a hamburger menu

Make navigation touch-friendly

Keep the Order and Reservation actions easily accessible

The restaurant logo/name should be on the left.

FUNCTIONALITY

Implement the following:

Responsive navigation

Mobile hamburger menu

Menu category filtering

Shopping cart

Add/remove products

Quantity controls

Order summary

Checkout form

Reservation form

Contact form

Newsletter signup

Gallery lightbox

Smooth scrolling

Button hover animations

Loading states

Form validation

Success/error notifications

Responsive design

Accessible buttons and forms

ADMIN/DATA STRUCTURE

Build the project in a way that makes it easy to connect to a backend later.

Create reusable data structures/components for:

Menu items

Categories

Orders

Reservations

Customers

Testimonials

Restaurant information

If Supabase is available, structure the project so Supabase can be connected for:

Menu management

Orders

Reservations

Customer information

Contact submissions

Do not hard-code the architecture in a way that makes future backend integration difficult.

COMPONENTS

Create reusable components for:

Navbar

Footer

Hero section

Menu card

Food card

Category filter

Cart

Cart item

Reservation form

Contact form

Testimonial card

Gallery

Newsletter section

CTA section

Button

Modal

Toast notifications

Keep the code clean, modular, and maintainable.

UX REQUIREMENTS

The website should feel fast and premium.

Important:

Do not overcrowd the page.

Use strong visual hierarchy.

Make CTAs obvious.

Make food images large and attractive.

Make prices easy to see.

Make ordering and reservations extremely simple.

Ensure everything works well on mobile.

Avoid unnecessary animations.

Use subtle transitions instead of excessive effects.

SEO

Add basic SEO support.

Include:

Page titles

Meta descriptions

Proper heading hierarchy

Image alt text

Restaurant structured data/schema where appropriate

Open Graph metadata

The website should be optimized for local restaurant searches.

TECHNICAL REQUIREMENTS

Use a modern frontend architecture.

Prefer:

React

TypeScript

Tailwind CSS

Reusable components

Clean component structure

Responsive layouts

Use Lucide or another clean icon library.

Do not use excessive custom CSS when Tailwind utilities/components can handle it.

Keep the application production-ready and easy to maintain.

IMPORTANT DESIGN REQUIREMENT

Do NOT make this look like a generic AI-generated restaurant template.

The website should feel like a real premium restaurant brand.

Use:

Strong typography

Beautiful food photography

Elegant spacing

Sophisticated cards

Premium buttons

Subtle animations

High-quality visual hierarchy

The homepage should immediately communicate:

"THIS IS A HIGH-QUALITY RESTAURANT."

Make the website visually impressive enough that a restaurant owner could confidently use it as their real website.

Start by building the complete frontend with all pages, navigation, components, sample menu data, sample reviews, sample restaurant information, responsive design, cart functionality, reservation UI, and ordering flow.

Make sure there are no broken links, empty sections, or unfinished placeholder components.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://savory-table-site.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/eee6d1b0-3b36-4c89-9b1e-eab447cc46de).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
