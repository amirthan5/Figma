# Ex09 Event Registration Web Application
# Date: 05/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:

index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Event Registration 26-27</title>
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="iphone">
<img
      class="rectangle"
      src="img/rectangle-1.svg"
      alt=""
      aria-hidden="true"
    >
<header class="site-header">
<img
        class="sec-header"
        src="img/sec-header-1.png"
        alt="Saveetha Engineering College, Autonomous, TNEA Code 1216"
      >
</header>
<section class="event-registration" aria-labelledby="event-title">
<h1 class="text-wrapper" id="event-title">Event Registration 26-27</h1>
<nav class="registration-actions" aria-label="Account actions">
<button
          class="div text-wrapper-2"
          type="button"
          aria-label="Register for the event"
        >
Register
        </button>
<button
          class="rectangle-2 text-wrapper-3"
          type="button"
          aria-label="Log in to your account"
        >
Login
        </button>
</nav>
</section>
</main>
</body>
</html>
```

global.css

```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}
```

style.css

```
.iphone {
  background-color: #ffffff;
  width: 100%;
  min-width: 393px;
  min-height: 852px;
  position: relative;
}

.iphone .rectangle {
  position: absolute;
  top: 0;
  left: 0;
  width: 393px;
  height: 852px;
}

.iphone .text-wrapper {
  position: absolute;
  top: 245px;
  left: 0;
  width: 393px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .div {
  position: absolute;
  top: 410px;
  left: 57px;
  width: 290px;
  height: 83px;
  background-color: var(--color-icon-default-default);
  border-radius: 20px;
  border: 1px solid;
  border-color: #000000;
}

.iphone .rectangle-2 {
  position: absolute;
  top: 538px;
  left: 57px;
  width: 290px;
  height: 83px;
  background-color: var(--color-icon-default-default);
  border-radius: 20px;
  border: 1px solid;
  border-color: #000000;
}

.iphone .text-wrapper-2 {
  position: absolute;
  top: 428px;
  left: 68px;
  width: 268px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone .text-wrapper-3 {
  position: absolute;
  top: 556px;
  left: 63px;
  width: 268px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone .sec-header {
  position: absolute;
  top: 105px;
  left: 0;
  width: 393px;
  height: 86px;
  aspect-ratio: 4.97;
  object-fit: cover;
}
.iphone {
  position: relative;
  width: 100%;
  min-width: 393px;
  min-height: 852px;
  overflow: hidden;
  background-color: #ffffff;
}

.iphone .rectangle {
  position: absolute;
  inset: 0;
  z-index: 0;
  width: 393px;
  height: 852px;
  pointer-events: none;
}

.iphone .site-header {
  position: absolute;
  top: 105px;
  left: 0;
  z-index: 1;
  width: 393px;
  height: 86px;
}

.iphone .sec-header {
  display: block;
  width: 393px;
  height: 86px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone .event-registration {
  position: relative;
  z-index: 1;
  min-height: 852px;
}

.iphone .text-wrapper {
  position: absolute;
  top: 245px;
  left: 0;
  width: 393px;
  margin: 0;
  color: #ffffff;
  font-family: "Irish Grover-Regular", Helvetica, sans-serif;
  font-size: 40px;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0;
  text-align: center;
}

.iphone .registration-actions {
  margin: 0;
  padding: 0;
}

.iphone .div,
.iphone .rectangle-2 {
  position: absolute;
  left: 57px;
  width: 290px;
  height: 83px;
  padding: 0;
  border: 1px solid #000000;
  border-radius: 20px;
  color: #ffffff;
  background-color: var(--color-icon-default-default);
  font-family: "Irish Grover-Regular", Helvetica, sans-serif;
  font-size: 40px;
  font-weight: 400;
  line-height: normal;
  letter-spacing: 0;
  text-align: center;
  white-space: nowrap;
  cursor: pointer;
  appearance: none;
  -webkit-appearance: none;
}

.iphone .div {
  top: 410px;
}

.iphone .rectangle-2 {
  top: 538px;
}

.iphone .text-wrapper-2,
.iphone .text-wrapper-3 {
  display: flex;
  align-items: center;
  justify-content: center;
}

.iphone .text-wrapper-2 {
  top: 410px;
}

.iphone .text-wrapper-3 {
  top: 538px;
}

.iphone .div:hover,
.iphone .rectangle-2:hover {
  background-color: var(--color-primitives-gray-900);
}

.iphone .div:focus-visible,
.iphone .rectangle-2:focus-visible {
  outline: 3px solid #ffffff;
  outline-offset: 3px;
}

.iphone .div:active,
.iphone .rectangle-2:active {
  transform: translateY(1px);
}

@media (max-width: 392px) {
  .iphone {
    min-width: 0;
  }

  .iphone .rectangle,
  .iphone .site-header,
  .iphone .sec-header,
  .iphone .text-wrapper {
    width: 100%;
  }

  .iphone .div,
  .iphone .rectangle-2 {
    left: 14.5%;
    width: 71%;
  }
}
```

styleguide.css

```
:root {
  --color-icon-default-default: var(--color-primitives-gray-900);
  --color-primitives-gray-900: rgba(30, 30, 30, 1);
  --color-primitives-white-1000: rgba(255, 255, 255, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-icon-default-default: var(--color-primitives-gray-900);
}

[data-color-mode="SDS-dark"] {
  --color-icon-default-default: var(--color-primitives-white-1000);
}
```

# OUTPUT:
<img src="Output.png">

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
