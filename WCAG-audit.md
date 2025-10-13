<img width="832" height="243" alt="image" src="https://github.com/user-attachments/assets/d9beb74f-d14e-4f0e-8208-7aef12dbe35e" />

Geslaagde controles:
[aria-*] attributes match their roles

[aria-*] attributes have valid values

[aria-*] attributes are valid and not misspelled

Image elements have [alt] attributes

[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.
ARIA attributes are used as specified for the element's role

Elements use only permitted ARIA attributes

Background and foreground colors have a sufficient contrast ratio

Document has a <title> element

`<html>` element has a [lang] attribute

`<html>` element has a valid value for its [lang] attribute

Links are distinguishable without relying on color.

Lists contain only `<li>` elements and script supporting elements (`<script> and <template>`).

List items (`<li>`) are contained within <`ul>`, `<ol>` or `<menu>` parent elements

Touch targets have sufficient size and spacing.

Uses ARIA roles only on compatible elements

Image elements do not have [alt] attributes that are redundant text.


# Problemen:
Handmatig
Properly ordered headings that do not skip levels convey the semantic structure of the page, making it easier to navigate and understand when using assistive technologies. [Learn more about heading orde](https://dequeuniversity.com/rules/axe/4.10/heading-order)

<img width="662" height="131" alt="image" src="https://github.com/user-attachments/assets/0aed52b7-c89b-419f-9103-2686fc2e75fb" />

<img width="165" height="123" alt="image" src="https://github.com/user-attachments/assets/f1b10fc0-623d-4319-b327-136b9284248b" />


[aria-hidden="true"] elements contain focusable descendents
Focusable descendents within an [aria-hidden="true"] element prevent those interactive elements from being available to users of assistive technologies like screen readers. [Learn how aria-hidden affects focusable elements](https://dequeuniversity.com/rules/axe/4.10/aria-hidden-focus).

<frame> or <iframe> elements do not have a title
<img width="451" height="125" alt="image" src="https://github.com/user-attachments/assets/c50d227b-600f-4877-bc6e-0d57e4d4de38" />



Links do not have a discernible name
Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users. [Learn how to make links accessible](https://dequeuniversity.com/rules/axe/4.10/link-name).
<img width="664" height="190" alt="image" src="https://github.com/user-attachments/assets/0ffb1d9c-89af-4d8d-bc7a-92b27fcc2524" />


Interactive controls are keyboard focusable:
website is niet helemaal toegankelijk voor keyboard gebruikers.
Aangezien de tab volgorde niet goed is en je niet ziet wat je heb geselect. Verder is alles wat je wil bereiken niet bereikbaar met tabs.

Screenreader:
Website is niet gemaakt voor screenreading. Aangezien de screenreader random tekst op een niet logische volgorde leest.