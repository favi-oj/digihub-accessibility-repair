
# DigiHub HTML Accessibility Repair Assignment

## 1. Project Overview

This project demonstrates how inaccessible and non-semantic HTML markup can be improved using native HTML elements and accessibility best practices.

The original markup contained five examples of poor HTML accessibility. These examples were reviewed, repaired, and tested to improve usability for keyboard users, screen-reader users, and other users.

The repaired webpage uses meaningful HTML semantics without relying on additional JavaScript to imitate native browser controls.

## 2. Assignment Objectives

- Identify accessibility and semantic problems in HTML.
- Replace inappropriate elements with native HTML elements.
- Create a logical heading hierarchy.
- Provide meaningful image alternative text.
- Associate form labels explicitly with input controls.
- Use descriptive link text.
- Declare the document language.
- Demonstrate native keyboard accessibility.
- Understand the difference between buttons and links.
- Complete the MDN HTML accessibility skill exercises.


## 3. Project File Structure

```text
digihub-accessibility-repair/
├── original.html
├── index.html
├── services.html
├── README.md
├── images/
│   └── team.jpg
├── mdn-exercises/
│   ├── accessibility-1.html
│   ├── accessibility-2.html
│   ├── accessibility-3.html
│   ├── accessibility-4.html
│   └── accessibility-4-css.html
└── screenshots/
    └── Accessibility testing evidence
```

### File Descriptions

| File or Folder | Description |
|---|---|
| original.html | Preserves the intentionally inaccessible markup. |
| index.html | Contains the repaired accessible homepage. |
| services.html | Provides a working destination for the services link. |
| README.md | Documents the repairs, explanations, reflection and testing results. |
| images/ | Contains the team photograph. |
| mdn-exercises/ | Contains the four completed MDN exercises and CSS alternative. |
| screenshots/ | Contains repair, validation, accessibility and deployment evidence. |

## 4. Original and Repaired HTML Comparisons

### Example 1: Repairing the Inaccessible Login Control

#### Original Markup

```html
<div onclick="login()">Login</div>
```

#### Accessibility and Semantic Problem

The original markup uses a generic div element to represent an interactive Login control.

A div does not provide native button semantics and is not normally included in the keyboard tab order.

The onclick attribute does not automatically provide keyboard activation using Enter and Space.

Screen-reader users may not recognize the element as a button because it lacks native button semantics.

#### Repaired Markup

```html
<button
    type="button"
    popovertarget="login-message"
>
    Login
</button>

<div id="login-message" popover>
    <p>
        This is an accessibility demonstration. No account login has been performed.
    </p>

    <button
        type="button"
        popovertarget="login-message"
        popovertargetaction="hide"
    >
        Close
    </button>
</div>
```

#### Explanation of the Improvement

The repaired markup uses a native HTML button that provides appropriate button semantics and keyboard accessibility.

Keyboard users can focus the button using Tab and activate it using Enter or Space.

Screen-reader users can identify the control through its accessible name and native button role.

The HTML Popover API allows the button to display a demonstration message without custom JavaScript.

The popover can also be dismissed using its Close button or the Escape key in supported browsers.

This demonstrates that buttons are appropriate for performing actions, while links are appropriate for navigation.

The Login control is an accessibility demonstration and does not perform real account authentication.

---

### Example 2: Repairing the Non-Semantic Heading

#### Original Markup

```html
<div class="heading">About Us</div>
```

#### Accessibility and Semantic Problem

The original code uses a generic div element to represent a heading.

Although CSS could make the text visually resemble a heading, the div does not communicate heading semantics or a heading level to assistive technologies.

Screen-reader users cannot locate this element using normal heading navigation.

#### Repaired Markup

```html
<h2>About Us</h2>
```

#### Explanation of the Improvement

The native h2 element identifies About Us as a level-two heading.

The webpage contains an h1 element as its main heading, followed by h2 elements for major sections.

This creates a logical document structure.

Screen-reader users can navigate directly between headings, while sighted users can identify the different sections more easily.

The heading hierarchy improves readability and navigation without requiring additional JavaScript.

#### Document Heading Hierarchy

```text
H1: Welcome to Our Company
    H2: About Us
    H2: Our Team
    H2: Login
    H2: Our Services
```

---

### Example 3: Repairing the Inaccessible Team Image

#### Original Markup

```html
<img 
    src="team.jpg"
    alt="Team members working together at a desk with headphones in a modern office setting."
    width="600"
    height="400"
>
```

#### Accessibility and Semantic Problem

The original image does not contain an alt attribute.

Users who cannot see the image may not understand its content. Screen readers may announce the image filename instead of a meaningful description.

The original markup also does not specify image dimensions.

#### Repaired Markup

```html
<img
    src="images/team.jpg"
    alt="Team members working together in an office"
    width="600"
    height="400"
>
```

#### Explanation of the Improvement

The repaired image includes meaningful alternative text describing the important content of the photograph.

This allows screen-reader users to understand what the image represents.

Alternative text can also provide useful information when the image fails to load.

The relative file path identifies the image within the project folder and makes the webpage portable.

The width and height attributes help the browser reserve space for the image and reduce unexpected layout shifts.

A meaningful image requires descriptive alternative text, while a genuinely decorative image can use an empty alt attribute.

---

### Example 4: Repairing the Inaccessible Name Input

#### Original Markup

```html
<div>
    Name
    <input type="text">
</div>
```

#### Accessibility and Semantic Problem

The original code displays the word Name beside a text input without using an explicitly associated HTML label.

Although sighted users may understand the purpose of the input, screen-reader users may not receive a meaningful accessible name.

The input also lacks id and name attributes.

Clicking the visible Name text does not automatically focus the original input field.

#### Repaired Markup

```html
<div>
    <label for="name">Name</label>
    <input
        type="text"
        id="name"
        name="name"
        autocomplete="name"
    >
</div>
```

#### Explanation of the Improvement

The repaired markup uses a native HTML label element with a for attribute that matches the input's id attribute.

This creates an explicit programmatic association between the label and the input.

Screen-reader users can identify the purpose of the input through its accessible name.

Keyboard users can navigate to the input using Tab and enter text.

Clicking the label automatically focuses the associated input, which provides an additional clickable area for users with limited motor control.

The name attribute identifies the input's value during form submission.

The autocomplete attribute provides a hint to compatible browsers for appropriate autofill.

These improvements preserve native form control behavior without requiring additional JavaScript.

---

### Example 5: Repairing Meaningless Link Text

#### Original Markup

```html
<a href="/services">Click here</a>
```

#### Accessibility and Semantic Problem

The original code uses a native anchor element with the link text "Click here."

Although the link supports keyboard focus and Enter activation, its text does not clearly communicate the destination.

Screen-reader users navigating through a list of links may not understand its purpose without reading additional surrounding content.

The root-relative file path may also lead to an incorrect destination when the website is hosted within a GitHub Pages project directory.

#### Repaired Markup

```html
<a href="services.html">Explore Our Services</a>
```

#### Explanation of the Improvement

The repaired link uses meaningful and descriptive text that clearly communicates its destination.

Screen-reader users can understand the purpose of the link when navigating independently between links.

Keyboard users can focus the link using Tab and activate it using Enter.

The relative file path connects the homepage to services.html within the same project folder.

The services page also provides a descriptive return link.

```html
<a href="index.html">Return to Homepage</a>
```

These improvements make website navigation more understandable and user-friendly while preserving native HTML link behavior.

## 5. Summary of Accessibility Repairs

| Example | Original Problem | Repaired Solution |
|---|---|---|
| Login | Interactive generic div | Native HTML button |
| About Us | Non-semantic heading | Semantic h2 heading |
| Team image | Missing alternative text | Meaningful alt attribute |
| Name input | Missing associated label | Explicit label with matching for and id |
| Services link | Meaningless link text | Descriptive link with a relative path |

## 6. Additional Accessibility Improvements

### Document Language

The repaired HTML documents declare English as their document language.

```html
<html lang="en">
```

This helps assistive technologies select appropriate pronunciation and language-processing rules.

### Semantic Document Structure

The repaired webpage uses the following native semantic elements:

- header
- nav
- main
- section
- footer

These elements provide a meaningful document structure and help users understand the organization of the webpage.

### Native Button Versus Link Behavior

| Feature | Button | Link |
|---|---|---|
| Primary purpose | Perform an action | Navigate to a destination |
| Native element | button | a with href |
| Tab focus | Yes | Yes |
| Enter activation | Yes | Yes |
| Space activation | Yes | Normally scrolls the page |
| Additional keyboard JavaScript required | No | No |

## 7. Keyboard Accessibility Testing

The repaired webpage was tested in Google Chrome using native keyboard navigation.

| Test | Expected Behavior | Result |
|---|---|---|
| Tab | Moves focus forward | Pass |
| Shift + Tab | Moves focus backward | Pass |
| Enter on navigation links | Navigates to relevant sections | Pass |
| Enter on Login button | Opens the popover | Pass |
| Space on Login button | Opens the popover | Pass |
| Escape | Closes the popover | Pass |
| Enter on Close button | Closes the popover | Pass |
| Name input | Accepts keyboard text entry | Pass |
| Enter on services link | Opens services.html | Pass |
| Enter on return link | Returns to index.html | Pass |
| Focus indicator | Visible on interactive controls | Pass |
| Keyboard traps | Users can continue navigating | Pass |

### Expected Keyboard Focus Order

1. About Us navigation link
2. Our Team navigation link
3. Login navigation link
4. Our Services navigation link
5. Name input
6. Login button
7. Explore Our Services link

When the Login popover is open, its Close button also becomes available for keyboard navigation.

## 8. Accessibility Tree Verification

Chrome DevTools was used to inspect the accessibility properties of the repaired HTML elements.

| Element | Expected Accessible Name | Expected Role |
|---|---|---|
| Login button | Login | button |
| About Us heading | About Us | heading, level 2 |
| Team image | Descriptive alternative text | image |
| Name input | Name | textbox |
| Services link | Explore Our Services | link |

The inspection demonstrates how native HTML elements provide meaningful roles and accessible names to assistive technologies.

### Screen-Reader Accessibility

The repaired elements are designed to support screen-reader navigation through native HTML semantics.

Meaningful headings, descriptive alternative text, explicit form labels, and descriptive link text help screen-reader users understand and navigate the webpage.

Screen-reader navigation techniques were reviewed.

Actual screen-reader testing status:
The repaired webpage was tested using NVDA in Google Chrome. The screen reader successfully identified the headings, image alternative text, associated form label, native button, and descriptive services link.


### Lighthouse Accessibility Audit

The initial Lighthouse accessibility audit returned a score of 94/100.

The audit identified insufficient touch target size or spacing as an accessibility issue.

After increasing the size and spacing of interactive elements using CSS, the final Lighthouse accessibility audit returned a score of 100/100.

The automated audit was supplemented with manual keyboard testing, Chrome DevTools accessibility inspection and NVDA screen-reader testing.

[Final Lighthouse Accessibility Report](screenshots/lighthouse-accessibility-final.png)

## 9. Compulsory Competency Requirements

- [x] Logical heading hierarchy.
- [x] Native button versus link behavior.
- [x] Meaningful image alternative text.
- [x] Explicitly associated form labels.
- [x] Meaningful link text.
- [x] Declared document language.
- [x] Native keyboard accessibility without
      unnecessary JavaScript.

All five original examples have been repaired using native HTML elements and appropriate accessibility attributes.

## 10. Screenshot Evidence

### Original Webpage

![Original inaccessible webpage](screenshots/original-webpage.png)

### Semantic Document Structure

![Semantic document structure](screenshots/semantic-structure.png)

### Login Button Repair

- [Native Login button](screenshots/login-button.png)
- [Keyboard focus on Login](screenshots/login-keyboard-focus.png)
- [Login accessibility properties](screenshots/login-accessibility.png)
- [Login keyboard activation](screenshots/login-keyboard-activation.png)

### Heading Repair

- [Repaired heading](screenshots/heading-repaired.png)
- [Heading accessibility properties](screenshots/heading-accessibility.png)
- [Logical heading hierarchy](screenshots/heading-hierarchy.png)

### Image Repair

- [Repaired team image](screenshots/team-image-repaired.png)
- [Image accessibility properties](screenshots/team-image-accessibility.png)
- [Alternative text fallback](screenshots/image-alt-fallback.png)
- [Image verification](screenshots/team-image-verification.png)

### Form Label Repair

- [Repaired Name input](screenshots/form-label-repaired.png)
- [Input focus](screenshots/form-label-focus.png)
- [Input accessibility properties](screenshots/form-label-accessibility.png)
- [Label association verification](screenshots/form-label-verification.png)

### Link Repair

- [Repaired services link](screenshots/services-link-repaired.png)
- [Services destination page](screenshots/services-page.png)
- [Link keyboard focus](screenshots/services-link-focus.png)
- [Link accessibility properties](screenshots/services-link-accessibility.png)
- [Link verification](screenshots/services-link-verification.png)

### Comprehensive Accessibility Testing

- [Login popover demonstration](screenshots/login-demonstration.png)
- [Popover keyboard navigation](screenshots/login-popover-keyboard.png)
- [Accessibility tree](screenshots/accessibility-tree.png)
- [Lighthouse accessibility audit](screenshots/lighthouse-accessibility.png)

### Learning Reflection

- [Reflection source](screenshots/reflection-source.png)
- [Reflection preview](screenshots/reflection-preview.png)

### GitHub Pages Deployment Evidence

- [GitHub Pages deployment](screenshots/github-pages-deployment.png)
- [Live repaired homepage](screenshots/live-homepage.png)
- [Live services page](screenshots/live-services-page.png)
- [Live original comparison page](screenshots/live-original-page.png)
- [Online HTML validation](screenshots/online-index-validation.png)
- [Online desktop accessibility audit](screenshots/online-lighthouse-desktop.png)
- [Online mobile accessibility audit](screenshots/online-lighthouse-mobile.png)
- [Online keyboard accessibility](screenshots/online-keyboard-accessibility.png)

## 11. MDN HTML Accessibility Skill Exercises

As part of this assignment, I completed the four HTML accessibility skill exercises provided by MDN Web Docs.

### Official Exercise Source

[MDN Test Your Skills: HTML Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/Test_your_skills/HTML)

The exercise starting materials were obtained from MDN Web Docs and adapted for this educational project.

### Exercise 1: Semantic HTML

I replaced non-semantic markup with appropriate headings, paragraphs, lists, and native buttons.

This exercise demonstrated how semantic HTML communicates the meaning and structure of content to browsers and assistive technologies.

- [Completed HTML file](mdn-exercises/accessibility-1.html)
- [Exercise screenshot](screenshots/mdn-exercise-1.png)
- [Accessibility evidence](screenshots/mdn-exercise-1-accessibility.png)

### Exercise 2: Accessible Forms

I associated the three form inputs with explicit labels using matching for and id attributes.

I also grouped the related inputs using a fieldset and provided a descriptive legend.

This exercise demonstrated the importance of accessible form labels and grouping related form controls.

- [Completed HTML file](mdn-exercises/accessibility-2.html)
- [Exercise screenshot](screenshots/mdn-exercise-2.png)
- [Accessibility evidence](screenshots/mdn-exercise-2-accessibility.png)

### Exercise 3: Accessible Links

I replaced generic link descriptions with meaningful link text.

I included the PDF file type and size and identified the Word document format.

This exercise demonstrated how descriptive links help users understand destinations before activating them.

The example destinations are illustrative and are not included in the local project.

- [Completed HTML file](mdn-exercises/accessibility-3.html)
- [Exercise screenshot](screenshots/mdn-exercise-3.png)
- [Accessibility evidence](screenshots/mdn-exercise-3-accessibility.png)

### Exercise 4: Accessible Images

I provided descriptive alternative text for informative gallery images and an empty alt attribute for the decorative star.

I also explored using a CSS background image as an alternative implementation for purely decorative content.

This exercise demonstrated the difference between informative and decorative images.

- [Completed HTML file](mdn-exercises/accessibility-4.html)
- [CSS alternative](mdn-exercises/accessibility-4-css.html)
- [Exercise screenshot](screenshots/mdn-exercise-4.png)
- [Accessibility evidence](screenshots/mdn-exercise-4-accessibility.png)
- [CSS alternative screenshot](screenshots/mdn-exercise-4-css.png)

### Exercise Testing Results

| Exercise | Topic | Result |
|---|---|---|
| 1 | Semantic HTML | Pass |
| 2 | Accessible forms | Pass |
| 3 | Accessible links | Pass |
| 4 | Accessible images | Pass |

The results were self-assessed through comparison with the official MDN solutions and manual accessibility testing.

### Skills Developed

- Using appropriate native semantic HTML.
- Creating logical heading hierarchies.
- Associating labels with form controls.
- Grouping related controls using fieldset and legend.
- Writing meaningful link descriptions.
- Identifying linked document formats and sizes.
- Distinguishing informative and decorative images.
- Testing accessibility using keyboard navigation and browser accessibility inspection.

## 12. Learning Reflection

Completing the HTML Accessibility Repair assignment and the MDN HTML accessibility exercises helped me understand that web development is not only about creating websites that look good but also about making them accessible to people with different abilities.

### Lesson 1: The Importance of Semantic HTML
One important lesson I learned is that HTML elements should be selected based on their meaning and purpose rather than their appearance. During the assignment, I replaced a generic div with an h2 heading. I learned that semantic headings help screen-reader users navigate a webpage and understand how its content is organized. The first MDN exercise also helped me understand the importance of using proper paragraphs, lists, headings and buttons.

### Lesson 2: Native HTML and Keyboard Accessibility
I learned that native HTML elements provide accessibility features without requiring unnecessary JavaScript. For example, replacing the clickable Login div with a native button allowed users to focus on the control using Tab and activate it using Enter or Space. I also learned that buttons should be used to perform actions, while links should be used for navigation. This will help me choose appropriate HTML elements in future projects.

### Lesson 3: Creating Accessible Forms
Another lesson I learned is that placing text beside an input field does not automatically make it accessible. By using a label with a matching for and id attribute, I was able to associate the Name label with its input. The MDN form exercise also taught me how fieldset and legend can group related form controls and provide additional context for screen-reader users.

### Lesson 4: Providing Appropriate Alternative Text
I learned that informative images require meaningful alternative text, while decorative images can use an empty alt attribute. During the MDN image exercise, I provided descriptive alternative text for the informative photographs and used an empty alt attribute for the decorative star. I also explored using CSS for decorative images. This helped me understand that alternative text should depend on the purpose of an image.

### Lesson 5: Meaningful Links and Accessibility Testing
I learned that link text should clearly communicate its destination instead of using general phrases such as “Click here.” The MDN link exercise also showed me the importance of identifying document formats and file sizes when relevant. Through keyboard testing, Chrome DevTools, NVDA and Lighthouse, I gained a better understanding of how to identify accessibility problems that may not be obvious from the visual appearance of a webpage.

### Conclusion
Overall, this assignment improved my understanding of accessible and semantic HTML. In future web development projects, I will consider accessibility from the beginning rather than treating it as an additional feature. I will also use native HTML elements, meaningful descriptions and appropriate accessibility testing to create websites that are easier for different users to access and navigate.

## 13. HTML Validation Results

All seven repaired HTML documents were checked using the W3C Nu HTML Checker to identify HTML markup errors and warnings.

### Validation Tool

[W3C Nu HTML Checker](https://validator.w3.org/nu/)

### HTML Validation Results

| Document | Validation Status | Evidence |
|---|---|---|
| index.html | No errors or warnings | [Screenshot](screenshots/index-validation.png) |
| services.html | No errors or warnings | [Screenshot](screenshots/services-validation.png) |
| accessibility-1.html | No errors or warnings | [Screenshot](screenshots/mdn-exercise-1-validation.png) |
| accessibility-2.html | No errors or warnings | [Screenshot](screenshots/mdn-exercise-2-validation.png) |
| accessibility-3.html | No errors or warnings | [Screenshot](screenshots/mdn-exercise-3-validation.png) |
| accessibility-4.html | No errors or warnings | [Screenshot](screenshots/mdn-exercise-4-validation.png) |
| accessibility-4-css.html | No errors or warnings | [Screenshot](screenshots/mdn-exercise-4-css-validation.png) |

The original.html document was intentionally preserved as an example of inaccessible markup for comparison purposes.

### Final Accessibility Improvements

The Login demonstration was updated to prevent unintended form submission while preserving
native button behavior and explicit label association.

Additional CSS was introduced to improve touch target accessibility and responsive image sizing.

### Lighthouse Accessibility Results

| Audit | Score |
|---|---|
| Initial homepage accessibility audit | 94/100 |
| Final homepage accessibility audit | 100/100 |
| Improvement | 6 points |

### Lighthouse Findings and Corrections

#### Identified Issue

Touch targets did not have sufficient size or spacing.

#### Cause

Some interactive elements had small clickable areas or insufficient spacing between controls.

This could make navigation difficult for touchscreen users and people with limited motor control.

#### Corrections Implemented

- Minimum touch target width of 48 CSS pixels.
- Minimum touch target height of 48 CSS pixels.
- Additional padding around interactive controls.
- Improved spacing between navigation links.
- Visible keyboard focus indicators.
- Responsive image sizing.

The native HTML elements, accessible names, explicit form labels and keyboard behavior were preserved.

No additional JavaScript was required.

#### Retesting Results

The Lighthouse accessibility audit was repeated after implementing the corrections.

The accessibility score improved from 94/100 to 100/100.

The touch target accessibility issue was resolved.

### Supporting Evidence

- [Final Lighthouse audit](screenshots/lighthouse-accessibility-final.png)
- [Touch target verification](screenshots/touch-target-verification.png)
- [Mobile touch target testing](screenshots/touch-target-mobile.png)
- [Login verification](screenshots/login-final-verification.png)
- [Accessibility verification](screenshots/final-accessibility-verification.png)
- [Mobile accessibility testing](screenshots/mobile-accessibility.png)

### Validation Conclusion

The repaired HTML documents successfully passed HTML validation without errors or warnings.

Manual keyboard testing, NVDA screen-reader testing, accessibility tree inspection and Lighthouse audits were used to evaluate the repaired webpage.

The final homepage achieved a Lighthouse accessibility score of 100/100.

Although these results demonstrate improvements in HTML quality and accessibility, automated testing does not guarantee complete accessibility or WCAG compliance.



### Online HTML Validation

Following successful GitHub Pages deployment, all seven repaired HTML documents were checked using the W3C Nu HTML Checker by website address.

| Document | Online Validation Result |
|---|---|
| index.html | No errors or warnings |
| services.html | No errors or warnings |
| accessibility-1.html | No errors or warnings |
| accessibility-2.html | No errors or warnings |
| accessibility-3.html | No errors or warnings |
| accessibility-4.html | No errors or warnings |
| accessibility-4-css.html | No errors or warnings |


### Online Lighthouse Accessibility Results

| Audit | Score |
|---|---|
| Initial local homepage | 94/100 |
| Final local homepage | 100/100 |
| Live homepage desktop | 100/100 |
| Live homepage mobile | 100/100 |
| Live services page | 100/100 |

The published website retained the accessibility improvements implemented during local development.

The live homepage achieved a Lighthouse accessibility score of 100/100 on both desktop and mobile.

The services page also achieved an accessibility score of 100/100.

Automated accessibility testing was supplemented with manual keyboard and responsive layout testing.

### Online Testing Evidence

- [Homepage online validation](screenshots/online-index-validation.png)
- [Services online validation](screenshots/online-services-validation.png)
- [MDN Exercise 1 validation](screenshots/online-mdn-exercise-1-validation.png)
- [MDN Exercise 2 validation](screenshots/online-mdn-exercise-2-validation.png)
- [MDN Exercise 3 validation](screenshots/online-mdn-exercise-3-validation.png)
- [MDN Exercise 4 validation](screenshots/online-mdn-exercise-4-validation.png)
- [MDN CSS alternative validation](screenshots/online-mdn-exercise-4-css-validation.png)
- [Online desktop Lighthouse audit](screenshots/online-lighthouse-desktop.png)
- [Online mobile Lighthouse audit](screenshots/online-lighthouse-mobile.png)
- [Online services Lighthouse audit](screenshots/online-lighthouse-services.png)
- [Online keyboard testing](screenshots/online-keyboard-accessibility.png)
- [Online mobile testing](screenshots/online-mobile-accessibility.png)

### Deployment Verification

The published website was tested to confirm that the accessibility improvements implemented during local development were preserved after deployment.

Manual keyboard testing, responsive layout testing, HTML validation and Lighthouse accessibility audits were used to evaluate the published website.

## 14. Project Links

### GitHub Repository

[HTML Accessibility Repair Repository](https://github.com/favi-oj/digihub-accessibility-repair)

### Live Website

[Repaired Accessible Homepage](https://favi-oj.github.io/digihub-accessibility-repair/)

### Original and Repaired Pages

- [Original Inaccessible HTML](https://favi-oj.github.io/digihub-accessibility-repair/original.html)
- [Repaired Accessible Homepage](https://favi-oj.github.io/digihub-accessibility-repair/)
- [Accessible Services Page](https://favi-oj.github.io/digihub-accessibility-repair/services.html)

The original HTML page intentionally preserves the inaccessible markup provided in the assignment for comparison purposes.

### Live MDN Accessibility Exercises

- [Exercise 1: Semantic HTML](https://favi-oj.github.io/digihub-accessibility-repair/mdn-exercises/accessibility-1.html)
- [Exercise 2: Accessible Forms](https://favi-oj.github.io/digihub-accessibility-repair/mdn-exercises/accessibility-2.html)
- [Exercise 3: Accessible Links](https://favi-oj.github.io/digihub-accessibility-repair/mdn-exercises/accessibility-3.html)
- [Exercise 4: Accessible Images](https://favi-oj.github.io/digihub-accessibility-repair/mdn-exercises/accessibility-4.html)
- [Exercise 4: CSS Decorative Image Alternative](https://favi-oj.github.io/digihub-accessibility-repair/mdn-exercises/accessibility-4-css.html)

The example destinations used in MDN Exercise 3 are illustrative and are not included in this project.

### Deployment Information

- Hosting platform: GitHub Pages
- Deployment source: main branch
- Deployment directory: Repository root
- Entry document: index.html
- Protocol: HTTPS
- Deployment status: Successfully published

## 15. Resources

- [MDN Web Docs](https://developer.mozilla.org/)
- [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
- [W3C Nu HTML Checker](https://validator.w3.org/nu/)

## 16. Conclusion

This project demonstrates how native HTML elements and appropriate accessibility attributes can improve the usability and semantic structure of a webpage.

The five original examples were repaired by implementing a native button, semantic heading, meaningful alternative text, explicitly associated form label, and descriptive navigation link.

The repaired webpage also demonstrates document language, logical heading hierarchy, semantic document structure, and native keyboard interaction.

These improvements provide a more accessible experience without unnecessary JavaScript.