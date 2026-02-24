# AIWS - Exercise 6: Interactive Event Management System using jQuery

## Overview
An Event Management System consisting of two interconnected web pages built with **jQuery**, demonstrating selectors, DOM manipulation, traversing methods, event handling, effects, attribute methods, and data passing between pages.

## Files

### 1. `events.html` — Interactive Event Details Display
Displays three events inside separate `<div>` elements with the class `event`. Each event contains:
- **Event Title** (`<h3>`)
- **Date** (`<p>`)
- **Hidden details section** (`<div>`) with venue, time, description, speaker, and a **Register** button
- **"Show Details"** button

**jQuery Features Demonstrated:**
- `slideToggle()` effect to show/hide event details
- Button text toggles between "Show Details" and "Hide Details"
- `css()` method to change the background color of the selected event
- Traversing methods (`closest()`, `children()`, `find()`) to access and highlight the `<h3>` element
- `text()` method to retrieve the Event Title and display it in an `alert()` box
- "Register" button redirects to the registration form, passing the Event Name via URL query parameter

### 2. `registration.html` — Interactive Event Registration Form
A registration form with the following fields:
- **Participant Name** (Text Field)
- **Email** (Text Field)
- **Event Name** (Auto-filled from selected event, `readonly`)
- **Mobile Number** (Text Field)
- **Submit** and **Reset** buttons

**jQuery Features Demonstrated:**
- jQuery selectors to access all form elements
- `val()` to retrieve entered values on Submit
- Validation: empty field checks, email format regex, mobile number digits-only (minimum 10 digits)
- `css()` method to display red error messages and highlight invalid fields with red borders
- Green success message: *"Registration Successful for [Name]"*
- `prop("disabled", true)` to disable Submit button and change text to "Registered"
- Reset button clears all fields, removes messages, and re-enables Submit

## How to Run
1. Open `events.html` in a web browser.
2. Click **"Show Details"** on any event to view details.
3. Click **"Register"** to navigate to the registration form with the event name pre-filled.
4. Fill in the form and click **Submit** to validate and register.

## Technologies Used
- HTML5
- CSS3
- jQuery 3.7.1 (CDN)
