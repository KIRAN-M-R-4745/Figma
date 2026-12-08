# Ex08 Event Registration Web Application
## Date:08/12/2026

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

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="LOGIN-PAGE" ><img class="college-logo" src="img/college-logo-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper" >LOGIN</div>
<div class="text-wrapper-2" >CANCEL</div>
<div class="text-wrapper-3" >USERNAME:</div>
<div class="text-wrapper-4" >PASSWORD:</div></div>
</body>
</html>


```

```
.LOGIN-PAGE {
  background-image: url(./img/LOGIN-PAGE.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.LOGIN-PAGE .college-logo {
  position: absolute;
  top: 68px;
  left: 4px;
  width: 436px;
  height: 86px;
  aspect-ratio: 5.07;
  object-fit: cover;
}

.LOGIN-PAGE .rectangle {
  position: absolute;
  top: 275px;
  left: 44px;
  width: 296px;
  height: 49px;
  background-color: #d9d9d9;
}

.LOGIN-PAGE .div {
  position: absolute;
  top: 388px;
  left: 44px;
  width: 296px;
  height: 55px;
  background-color: #d9d9d9;
}

.LOGIN-PAGE .rectangle-2 {
  position: absolute;
  top: 497px;
  left: 44px;
  width: 152px;
  height: 51px;
  background-color: #f0ff52;
}

.LOGIN-PAGE .rectangle-3 {
  position: absolute;
  top: 500px;
  left: 267px;
  width: 147px;
  height: 51px;
  background-color: #ff00fa;
}

.LOGIN-PAGE .text-wrapper {
  position: absolute;
  top: 500px;
  left: 56px;
  width: 152px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #009e6e;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.LOGIN-PAGE .text-wrapper-2 {
  position: absolute;
  top: 510px;
  left: 274px;
  width: 151px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #1b6421;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
}

.LOGIN-PAGE .text-wrapper-3 {
  position: absolute;
  top: 231px;
  left: 44px;
  width: 189px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ff0800;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
}

.LOGIN-PAGE .text-wrapper-4 {
  position: absolute;
  top: 352px;
  left: 49px;
  width: 199px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ff0000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="EVENT-PAGE" ><div class="text-wrapper" >COLLEGE EVENTS</div>
<div class="div" >*PYTHON SKILLS</div>
<div class="COMMUNICATION-SKILLS" >*COMMUNICATION<br/>SKILLS</div>
<div class="FRONT-END-PROGRAM" >*FRONT END <br/>&nbsp;&nbsp; PROGRAM</div>
<div class="text-wrapper-2" >*ELECTRICAL KNOWLEDGE</div>
<img class="images" src="img/images-14-1.png" /></div>
</body>
</html>

```
```
.EVENT-PAGE {
  background-image: url(./img/EVENT-PAGE.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  display: flex;
  flex-direction: column;
}

.EVENT-PAGE .text-wrapper {
  margin-left: 31px;
  width: 354px;
  height: 50px;
  margin-top: 77px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT-PAGE .div {
  margin-left: 12px;
  width: 350px;
  height: 53px;
  margin-top: 8px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ff2626;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT-PAGE .COMMUNICATION-SKILLS {
  margin-left: 12px;
  width: 422px;
  height: 110px;
  margin-top: 17px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ff01d4;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT-PAGE .FRONT-END-PROGRAM {
  margin-left: 12px;
  width: 392px;
  height: 99px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #00ffc3;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT-PAGE .images {
  margin-left: 84px;
  width: 271px;
  height: 181px;
  margin-top: 105px;
  aspect-ratio: 1.5;
  object-fit: cover;
}

.EVENT-PAGE .text-wrapper-2 {
  margin-left: 12px;
  width: 350px;
  height: 99px;
  margin-top: 37px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #05ff4c;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}
```

## OUTPUT:
![alt text](<Screenshot (44).png>)
![alt text](<Screenshot (43).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
