# Report and project revisions
## Tasks
During Module 2, we focused on colors, typography, and their accessibility. <br/>
As part of our design system development, we created a color page and a typography page.
## Feedback
Template Page:
* The identifier does not show the active page.

Color page: 
* Lacks neutral tones for the background.
* There are no class names for each color.
* There is no class name for each color.
* Avoid using multiple class names for colors that have both text and background use.
* Each color should be identified with a hex code.
* It's difficult to understand which colors can be used for text on top of which backgrounds.
* Labels do not meet accessibility standards.

Typography Page:
* The body text typeface is not accessible.
* There are no A-Z examples in both all caps and lowercase for each typeface.
* Each typeface should have a class name.
* There's no defined selection of fonts.
* There's no evidence of what each font is used for.
* Utility classes for each font were not displayed.
* It's not possible to identify the difference between fonts by visuals alone.

Code:
* There are no variables for the appropriate properties.
* Not every class has a namespace.
* HTML and CSS rulesets do not have comments to describe them.
* BEM is not correct and consistent.


## Revisions
Color Page:
* The color page now includes neutral tones for the background, such as a light background color (#f3f5f7) as the primary background.
* Each color now has a class name. 
Example:
Variable name and assigned color: `--clr-primary-bgcolor: #f3f5f7`
* Multiple class names are added for colors that have both text and background use:<br/>
Example:
Color as font color:
      ```css
      .u-primary-font-color {
        color: var(--clr-primary-font-color);
      }
      ```
Same color as a background color:
      ```css
      .u-primary-font-color-bg {
        background-color: var(--clr-primary-font-color);
      }
      ```
* Hex code is added to each color for easy identification.
* Labels are added according to accessibility standards.

Typography Page:
* "Montserrat", sans-serif is added as an accessible body text typeface.
* A-Z examples in both all caps and lowercase for each typeface are added.
* Each typeface now has a class name. 
Example:  `--ff-sans-serif: "Montserrat", sans-serif;`
* Utility classes for each font are displayed. 
Example:
    ```html
    <h1 class="u-ff-sans-serif u-fs-h1 u-fw-bold u-letter-spacing-heading u-primary-font-color">
      Header
    </h1>
    ```
* Mentioned what each font is used for, such as headers, sub-headers, and paragraphs.
* Changed layout to identify differences between fonts visually.

Code:
* Variables are added for the appropriate properties.
* HTML and CSS ruleset comments are added to describe them.
* BEM is used correctly and consistently.



## Reflection

In this module, I learned about CSS variables and utility classes and how to use them in the design system. It is very important to select colors and typography for our website that are accessible. Previously, when we were developing websites, we did not think much about these aspects and just used random colors and fonts. However, here we learned the importance of using the right colors and fonts in the right places. We also learned the importance of using BEM conventions.

In the future, I will ensure that the chosen typefaces and colors closely match the client's expectations and enhance the website's theme. It's crucial that all colors and text options are both attractive and easy for users to read.

The instructions were clear, but it would be better if we had an example of the final output layout. However, since we are given feedback and time to revise, it is not a big issue.

Overall, making websites is always about learning, and I need to keep getting better to make sites that are easier for people to use.