# Ex09 Event Registration Web Application
## Date:11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Android compct-1:

index.html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="element-sec" src="img/413ee64db0-sec-chennai-1.png" />
<div class="text-wrapper" >ESPORTS EVENTS</div>
<img class="vintage-badge-hand" src="img/vintage-badge-hand-holding-joystick-vector-illustration-round-label-with-gamepad-74855-11224-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper-2" >REGISTER</div>
<div class="text-wrapper-3" >LOGIN</div></div>
</body>
</html>

global.css:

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css:

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 414px;
  min-height: 921px;
  position: relative;
}

.android-compact .element-sec {
  position: absolute;
  top: 0;
  left: 33px;
  width: 300px;
  height: 289px;
  aspect-ratio: 1.02;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 255px;
  left: 82px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .vintage-badge-hand {
  position: absolute;
  top: 338px;
  left: 114px;
  width: 200px;
  height: 200px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 675px;
  left: 114px;
  width: 189px;
  height: 70px;
  background-color: #d32828;
}

.android-compact .div {
  position: absolute;
  top: 758px;
  left: 100px;
  width: 223px;
  height: 62px;
  background-color: #544ac4;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 774px;
  left: 146px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 690px;
  left: 156px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

Android - compact-2:

index.html:


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >.</div>
<div class="div" >.</div>
<div class="text-wrapper-2" >.</div>
<div class="text-wrapper-3" >.</div>
<div class="rectangle" ></div>
<div class="text-wrapper-4" >FREE FIRE</div>
<div class="text-wrapper-5" >ESPORTS NAMES</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-6" >PUBG</div>
<div class="text-wrapper-7" >MLBB</div>
<div class="text-wrapper-8" >COC</div>
<img class="element-sec" src="img/413ee64db0-sec-chennai-1.png" />
<img class="vintage-badge-hand" src="img/vintage-badge-hand-holding-joystick-vector-illustration-round-label-with-gamepad-74855-11224-3.png" /></div>
</body>
</html>

global.css:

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css:

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .text-wrapper {
  top: 351px;
  position: absolute;
  left: 0;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 300px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  top: 254px;
  position: absolute;
  left: 0;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 300px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  top: 436px;
  position: absolute;
  left: 0;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 300px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  top: 533px;
  position: absolute;
  left: 0;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 300px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  top: 498px;
  height: 66px;
  background-color: #5192b1;
  position: absolute;
  left: 108px;
  width: 243px;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 509px;
  left: 158px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 194px;
  left: 63px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .rectangle-2 {
  top: 606px;
  height: 60px;
  background-color: #fc4ab4;
  position: absolute;
  left: 108px;
  width: 243px;
}

.android-compact .rectangle-3 {
  top: 700px;
  height: 56px;
  background-color: #95c95d;
  position: absolute;
  left: 108px;
  width: 243px;
}

.android-compact .rectangle-4 {
  top: 799px;
  height: 49px;
  background-color: #ab9deb;
  position: absolute;
  left: 108px;
  width: 243px;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 618px;
  left: 183px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 710px;
  left: 188px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-8 {
  position: absolute;
  top: 812px;
  left: 191px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .element-sec {
  position: absolute;
  top: 0;
  left: 63px;
  width: 300px;
  height: 201px;
  aspect-ratio: 1.02;
  object-fit: cover;
}

.android-compact .vintage-badge-hand {
  position: absolute;
  top: 264px;
  left: 115px;
  width: 200px;
  height: 200px;
  aspect-ratio: 1;
  object-fit: cover;
}

Android compact-3:

index.html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="element-sec" src="img/413ee64db0-sec-chennai-2.png" />
<img class="vintage-badge-hand" src="img/vintage-badge-hand-holding-joystick-vector-illustration-round-label-with-gamepad-74855-11224-2.png" />
<div class="text-wrapper" >REGISTRATION</div>
<p class="first-name-last-name" >First Name:<br/><br/>Last Name:<br/><br/>Register No:<br/><br/>Email Id:<br/><br/>Game Id:<br/><br/>Phone No:</p>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div></div>
</body>
</html>

global.css:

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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

/* @FONTWARNING[{"type": "restricted", "family": "Intel One Mono-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Intel One Mono-Regular";
  src: local("Intel One Mono-Regular");
}

style.css:

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 419px;
  min-height: 925px;
  position: relative;
}

.android-compact .element-sec {
  position: absolute;
  top: 0;
  left: 12px;
  width: 360px;
  height: 268px;
  aspect-ratio: 1.02;
  object-fit: cover;
}

.android-compact .vintage-badge-hand {
  position: absolute;
  top: 133px;
  left: 110px;
  width: 200px;
  height: 200px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 347px;
  left: 102px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #cf0e68;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .first-name-last-name {
  position: absolute;
  top: 436px;
  left: 24px;
  font-family: "Intel One Mono-Regular", Helvetica;
  font-weight: 400;
  color: #114143;
  font-size: 31px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  top: 436px;
  left: 210px;
  width: 186px;
  height: 44px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .div {
  top: 510px;
  left: 210px;
  width: 186px;
  height: 45px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-2 {
  top: 590px;
  left: 210px;
  width: 198px;
  height: 38px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-3 {
  top: 660px;
  left: 173px;
  width: 235px;
  height: 58px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-4 {
  top: 743px;
  left: 182px;
  width: 226px;
  height: 55px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-5 {
  top: 820px;
  left: 188px;
  width: 208px;
  height: 34px;
  position: absolute;
  background-color: #d9d9d9;
}

```

## OUTPUT:
<img width="1142" height="752" alt="Screenshot 2026-12-11 155537" src="https://github.com/user-attachments/assets/7b04b165-9cc0-46f2-819c-2a8b402996c6" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
