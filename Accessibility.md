[WCAG 2.1 - AA - compliance report](/.attachments/220718_wcag_report-75d3cab7-2b5d-4ffd-bacf-201c1f3f232d.pdf)


## **Section 1: Alternatives**
- [X] [Dev][Prod][AUTO][MANUAL] Alt text (1.1.1): All images and non-text content that conveys necessary meaning or information needs a text alternative.
- [ ] [N/A] Video & Audio alternatives (1.2.1): All video-only and audio-only content has a text transcript. Transcripts are clearly labeled and available near the media.  
--> Not used in the app
- [ ] [N/A] Closed captioning (1.2.2): All video with sound has closed captioning.  
--> Not used in the app
- [ ] [N/A] Audio description (1.2.3): For any video where, meaningful information is not available audibly, add a transcript or an audio description describing that information.
--> Not used in the app
- [ ] [N/A] Live captions (1.2.4): More formal, live presentations must have closed captions.
--> Not used in the app
- [ ] [N/A] Audio description (1.2.5): An audio description is optional under 1.2.3 level A but not in 1.2.5 AA. The best route is to provide both a transcript (optional) and an audio description, but the audio description is required.
--> Not used in the app
----
## **Section 2: Presentation**
- [x] [Dev][AUTO] Website and web applications structure (1.3.1): Use proper HTML markup techniques to structure all web content and applications.
--> ARC Toolkit was used to detect errors and clear them changing the aria labels of most elements. Only some warnings remain.
- [x] [Dev][UX][Prod][MANUAL] Meaningful order (1.3.2): Present content in a meaningful order and sequence so that it is read properly with tab index.
- [x] [Dev][UX][Prod][MANUAL] Sensory characteristics (1.3.3): When providing detailed instructions for an element in the screen, it must contain additional information that allows the item to be located and identified without any knowledge of its shape, size, or relative position.
--> Multiple ways to quickly identify buttons are implemented, including: different colours, descriptive verb, relevant symbols.
- [x] [Prod][UX][Prod][MANUAL] Use of color (1.4.1): Do not rely on color alone to convey information.
--> Symbols and descriptive verbs are used along coloured buttons.
- [x] [N/A] Audio control (1.4.2): Any audio must be able to be paused, stopped, or muted.
- [x] [Dev][UX][AUTO] Color contrast (1.4.3): There must be a color contrast ratio of at least 4.5:1 between regular text and background and 3:1 for large text.
- [x] [Dev][UX][MANUAL] Text resizes (1.4.4): Text must be able to be resized up to 200% without negatively affecting the ability to read content or use functions.
- [x] [Dev][UX][Prod][MANUAL] Images of text (1.4.5): Do not use images of text unless necessary (e.g., logo).
--> There is no images of text except the logo of Unit4.
---
## **Section 3: User Control**
- [X] [Dev][UX][Prod][AUTO][MANUAL] Keyboard only (2.1.1): All content and functions on a website or web application must be accessible by keyboard only (i.e., no mouse).
- [x] [Dev][UX][Prod][MANUAL] No keyboard trap (2.1.2): Keyboard-only users must never get stuck on any part of the website; they must be able to navigate forwards and backwards.
- [ ]**[N/A]** [Dev][Prod][MANUAL] Adjustable time (2.2.1): If there are any time limits on a website or application, users most have the ability to turn it off, adjust it or extend it.
--> Not used in the app
- [ ]**[N/A]** [Dev][UX][Prod][MANUAL] Pause, stop, hide (2.2.2): If there is content that blinks, scrolls, moves, users must have the ability to pause, stop, or hide it.
--> Not used in the app
- [ ]**[N/A]** [Prod][MANUAL] Three flashes or below (2.3.1): Web sites or applications do not contain anything that flashes more than three times in any one second period.
--> Not used in the app
- [ ]**[N/A]** [Dev][UX][Prod][MANUAL] Skip navigation link (2.4.1): A “Skip to Content” or “Skip Navigation” link allows users to bypass the header / menu and go straight to the main content. *Note: we can't add this functionality in App Studio.
--> Not used in the app
---
## **Section 4: Understandable**
- [X] [UX][Prod][MANUAL] Page titles (2.4.2): Each page of a website needs to have a unique and descriptive page title.
- [X] [Dev][UX][Prod][MANUAL] Focus order (2.4.3): Users must be able to navigate through a website in a logical, sequential order that preserves meaning (correct tab index).
- [X] [UX][Prod][MANUAL] Link anchor text (2.4.4): The purpose of each link should be clear based on its anchor text (e.g., don’t use “click here”, etc.).
- [X] [UX][Prod][MANUAL] Multiple ways (2.4.5): There are multiple ways to access different screens/information on a website or application (e.g., search bar, nav menus, sitemap, breadcrumbs, etc.).
--> It's not possible to save the selected language while going back and forth between the pages without using the panels
- [X] [Dev][UX][MANUAL] Descriptive headings and labels (2.4.6): Headings and programmatic labels must be clear and descriptive. They do not need to be lengthy.
- [X] [Dev][UX][MANUAL] Focus indicator (2.4.7): Any “user interface control” that receives focus from a keyboard user should have a focus indicator that indicates that focus visually.
- [X] [Dev][AUTO] Website language (3.1.1): Set the language for all websites and applications, better to allow it to be adjusted to the user’s system language if possible.
- [X] [Dev][AUTO][MANUAL] Language changes (3.1.2): Indicate any language changes for an entire screen or within the content.
----
## **Section 5: Predictability**
- [X] [Prod][AUTO] No focus change (3.2.1): Nothing changes merely because an item receives focus; a user must actively choose to activate an item (e.g., hit enter to submit) before a change takes place.
- [X] [Prod][AUTO] No input change (3.2.2): Nothing changes just because information is inputted into a field (e.g., form doesn’t auto submit once all fields are filled out).
- [X] [UX][Prod][MANUAL] Consistent navigation (3.2.3): Keep navigation links / layout consistent throughout all Screens of the website or application (i.e., same links in the same order).
- [X] [Dev][MANUAL] Consistent identification (3.2.4): Components that have the same function within a website or application are identified consistently (but not necessarily identically).
- [X] [Dev][UX][MANUAL] Error identification (3.3.1): Make any form errors easy to identify, understand, and correct.
- [X] [Dev][AUTO] Form labels and instructions (3.3.2): Programmatically label all form or input fields so that a user knows what input and what format is expected. Also, provide sufficient instructions and descriptions where applicable.
- [X] [Dev][Prod][MANUAL] Error suggestions (3.3.3): If an input error is  automatically detected, then suggestions for correcting the error should be provided.
- [X] [Dev][Prod][MANUAL] Error prevention on important forms (3.3.4): For screens that create legal commitments or financial transactions or any other important data submissions, one of the following is true: 1) submissions are reversible, 2) the user has an opportunity to correct errors, and 3) confirmation is available that allows an opportunity to review and correct before submission.
- [ ]**[N/A]** [Dev][AUTO] Parsing (4.1.1): Make sure HTML code is clean and free of errors, particularly missing bracket closes. Also, make sure all HTML elements are properly nested.  
- [ ]**[N/A]** [Dev][AUTO] Name, role, value (4.1.2): For all user interface components (including forms, links, components generated by scripts), the name, role, and value should all be able to be programmatically determined; make sure components are compatible with assistive technology.
---
## **WCAG 2.1 AA Checklist** 

- [x] [Dev][UX][Prod][MANUAL] **Orientation** (1.3.4): All website and applications do not lock on portrait or landscape, unless necessary.

- [x] [Dev][Prod][MANUAL] **Input** (1.3.5): Make it so forms can autocomplete information for users.
- [x] [Dev][UX][MANUAL] **Reflow** (1.4.10): Ensure someone can zoom in on all websites or application screens without requiring scrolling or causing poor experience.
- [x] [UX][AUTO] **Non-text contrast** (1.4.11): All meaningful non-text content on all websites and applications should have 3:1 color contrast with the background.
- [ ] [Dev][UX][MANUAL] **Text spacing** (1.4.12): Make sure the text spacing is able to be adjusted without causing a poor experience. 

--> Can’t apply appropriate CSS changes to test this requirement :

Line height (line spacing) to at least 1.5 times the font size;
Spacing following paragraphs to at least 2 times the font size;
Letter spacing (tracking) to at least 0.12 times the font size;
Word spacing to at least 0.16 times the font size.

- [x] [Dev][UX][Prod][MANUAL] **Content on hover or focus** (1.4.13): Make it so any additional content (e.g., pop-ups, submenus) can be dismissed or remain visible if the user desires.
- [x] [Dev][Prod][MANUAL] **Keyboard shortcuts** (2.1.4): If there is a keyboard shortcut, make sure a user can either 1) turn it off, 2) there’s a way to add another key in the shortcut, and/or 3) have the shortcut only active while focusing on a specific component.
- [x] [Dev][MANUAL] **Pointer gestures** (2.5.1): Provide simple alternatives (e.g., single tap vs. swipe) to potentially complex finger motions on touch screens.
- [x] [Dev][MANUAL] **Pointer cancellation** (2.5.2): Provide a way to cancel the trigger action when you click down on a mouse or press down/touch with your finger.
- [ ] [Dev][MANUAL] **Label in Name** (2.5.3): Make sure any programmatic labels you make are aligned with the corresponding visual text.

--> App Studio limitations
- [x] [Dev][MANUAL] **Motion Actuation** (2.5.4): For any functions that are activated by motion, provide a simpler, alternative means of action. Also, give users the option to turn off motion activation.
- [x] [Dev][AUTO] **Status Messages** (4.1.3): When a status message appears, it should be coded with role or properties so that people using assistive technologies (e.g., screen readers) are alerted without losing focus.

---

# Accessibility testing with tools

## Accessibility insights

![accesibility ingsights 1.png](/.attachments/accesibility%20ingsights%201-85cf8071-5f7c-4129-bc20-5bee793db554.png)

[Full Report](/.attachments/FastPass_20220715_ReactRenderViewee258-5771955d-8334-4e57-8d0b-a81a20bcd62d.pdf)

## ARC Toolkit

![image.png](/.attachments/image-1d55d493-0132-4450-b7ea-8ef85228281f.png)

## Axe DevTools

![axe devtools.png](/.attachments/axe%20devtools-5dc7328d-3419-4eb6-8f08-228228e5582e.png)

The issues from Axe DevTools are referring to the color contrast which we cannot change on AppStudio.