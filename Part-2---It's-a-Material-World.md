Real World Angular - Part 2: It’s a material world!







Our lists from prior part does not have any style info on it. Let’s add some styling. We’re going to use material design as a basis for our styles. For the general layout of the pages, we’ll use flex.

This is Part 2 of the series, for prior parts :
•Part 0: From zero to cli-ng
•Part 1: Not another todo list!



...



If you’re new to material design, you can read more here -


Introduction - Material design - Material design guidelines


The foundational elements of print-based design - typography, grids, space, scale, color, and use of imagery - guide…
material.io
If you’re new flex, here is a nice article explaining it - https://medium.freecodecamp.com/understanding-flexbox-everything-you-need-to-know-b4013d4dc9af



...



Let’s add angular material to our project, along with hammerjs (used for gestures on touch devices)
npm install --save @angular/material hammerjs
npm install --save-dev @types/hammerjs

Since we’re going to use flex for our layout, let’s add Angular flex-layout to our project too
npm install --save @angular/flex-layout

Let’s import these modules in our app.module.ts
import 'hammerjs';
import { MaterialModule } from '@angular/material';
import { FlexLayoutModule } from '@angular/flex-layout';
...
@NgModule({
...
imports: [
...
  //Material
  MaterialModule.forRoot(),
  //Flex
  FlexLayoutModule.forRoot()
],
...

Since we’ll be using material icons, let’s add that to our index.html
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">









...



Coming Up:




Real World Angular Series:
•Part 0: From zero to cli-ng
•Part 1: Not another todo list! 
•Part 2: It’s a material world (this part)



...



References:

Sass: http://sass-lang.com/

Material Design: https://material.io/guidelines/

Angular Material: https://material.angular.io/

Angular Material 2 github: https://github.com/angular/material2

HammerJS: http://hammerjs.github.io/

Flexbox: https://css-tricks.com/snippets/css/a-guide-to-flexbox/

Flexbox: https://medium.freecodecamp.com/understanding-flexbox-everything-you-need-to-know-b4013d4dc9af

Angular Flex: https://github.com/angular/flex-layout
