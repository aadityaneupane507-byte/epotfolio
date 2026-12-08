# CET138 Full Stack Development — Assignment 1
## ePortfolio Project Report

**Student:** Aditya Neupane  
**Email:** aadityaneupane507@gmail.com  
**Module:** CET138 Full Stack Development  
**Assessment:** Assignment 1 — ePortfolio (30% of module mark)  
**Project title:** Building Digital Experiences That Work  
**Student ID:** [Insert your student ID if required]  
**Submission date:** [Insert date]

---

## Executive summary

This project is a responsive, interactive ePortfolio designed to demonstrate my understanding of the technologies used to develop dynamic web applications. It addresses all five required portfolio sections: full stack development, HTML, CSS, the Bootstrap framework and JavaScript. Each section contains an explanation and practical evidence through code examples or working demonstrations.

The website uses semantic HTML for structure, a separate CSS file for custom styling and responsive presentation, Bootstrap 5.3.3 for its grid and interface components, and JavaScript for interactive behaviour. Demonstrations include a CSS colour playground, Bootstrap modal, JavaScript task tracker with browser storage and a client-side form validation example.

## 1. Project introduction and objectives

The assignment scenario asks for a portfolio that could be shown to employers applying for junior full stack developer positions. The purpose of my ePortfolio is therefore to communicate technical understanding, provide practical evidence and present the work in a clear, professional format.

### Objectives
- Explain the role of front end, back end and databases in a web application.
- Demonstrate semantic HTML and explain why meaningful structure matters.
- Apply CSS styling and responsive layout techniques.
- Use Bootstrap's responsive grid and reusable components.
- Use JavaScript events, DOM manipulation, browser storage and form validation.
- Produce a navigable portfolio that works across desktop and mobile screen sizes.

## 2. About the developer

My name is **Aditya Neupane**. I am a student interested in information technology and practical web development. I created this portfolio to present the knowledge and skills I have developed in the CET138 Full Stack Development module.

I enjoy learning by writing code, testing features and improving projects step by step. This portfolio demonstrates my understanding of the main front-end technologies and how they contribute to a web application. I aim to continue developing my programming, problem-solving and software development skills.

**Contact:** aadityaneupane507@gmail.com

## 3. Section 1 — What is full stack development?

Full stack development is the development of the different layers of a web application. A typical application includes a front end, a back end and a data layer. These layers communicate to provide a complete service to the user.

### Front end
The front end is the client-facing part of an application, normally displayed in a web browser. It includes the page content, navigation, forms, buttons and visual layout. HTML provides structure, CSS controls appearance and JavaScript adds behaviour. Bootstrap is a front-end framework that can help developers build responsive interfaces.

### Back end
The back end runs on a server and handles application logic. It can receive client requests, validate information, authenticate users, apply business rules and return responses. Examples of server-side technologies include Node.js, Python, PHP, Java and C#.

### Database
A database stores application information so it can be created, read, updated and deleted. Relational database examples include MySQL and PostgreSQL. MongoDB is an example of a document-oriented database.

### Example of a full stack request
1. A user submits a form in the browser.
2. The front end sends a request to a server endpoint.
3. The server validates the request and may read or update a database.
4. The server returns a response.
5. The browser displays a success message or an error.

**Evidence in the website:** the section includes front-end, back-end and database explanations, plus a visual four-stage request flow. It also explains why sensitive validation must be enforced on the server. The submitted portfolio itself is a front-end demonstration and does not claim to contain a production server or database.

## 4. Section 2 — HTML

HTML stands for HyperText Markup Language. It is the standard markup language used to structure web content. HTML elements are represented by tags and can define headings, paragraphs, images, links, lists, forms and other content.

### Semantic HTML
Semantic elements communicate the purpose of page regions. Examples include:
- `header` — introductory content or a page header.
- `nav` — a group of navigation links.
- `main` — the main content of the page.
- `section` — a thematic grouping of related content.
- `article` — self-contained content.
- `footer` — closing or supplementary page information.

Semantic HTML improves readability and maintainability and helps assistive technologies interpret page structure.

### Code example
```html
<header>
  <h1>My portfolio</h1>
</header>
<main>
  <section>
    <h2>Welcome</h2>
    <p>I am learning web development.</p>
    <a href="#contact">Contact me</a>
  </section>
</main>
<footer>Copyright 2026</footer>
```

### Practical evidence
The website uses semantic elements for the navigation, header, main content, sections and footer. The HTML also includes labels for form controls, descriptive page metadata and a viewport setting for mobile devices. The rendered HTML preview shows how the markup becomes visible content in a browser.

## 5. Section 3 — CSS

CSS stands for Cascading Style Sheets. It controls the presentation of HTML elements, including colours, typography, spacing, borders and layout.

A CSS rule contains a selector and a declaration block. For example:
```css
.card-example {
  background: #19243a;
  padding: 24px;
  border-radius: 16px;
}
```
The class selector `.card-example` targets elements with that class. The declarations set the background, internal spacing and rounded corners.

### Layout and responsive design
CSS Flexbox is useful for arranging items along one dimension, while CSS Grid is useful for two-dimensional layouts. Media queries allow styles to change based on viewport conditions. This is important because users may visit a website using a desktop, tablet or phone.

### Practical evidence
The project keeps styling in `css/style.css`. It uses custom properties, grid and responsive media queries, plus consistent spacing, typography, contrast and component styling. The CSS playground allows a visitor to choose a colour and see the sample card update. JavaScript changes the card's inline background style in response to the colour input event.

## 6. Section 4 — Bootstrap Framework

Bootstrap is a front-end framework that provides a responsive grid system, CSS utility classes and reusable components. It helps developers build consistent interfaces more quickly.

### Grid system
Bootstrap uses containers, rows and columns. Responsive column classes define how content is arranged at different breakpoints. For example, two `col-md-6` columns each use half of the row width at the medium breakpoint and above, and can stack on smaller screens.

```html
<div class="container">
  <div class="row">
    <div class="col-md-6">First column</div>
    <div class="col-md-6">Second column</div>
  </div>
</div>
```

### Components and benefits
Bootstrap includes components such as navigation bars, cards, buttons, alerts and modal dialogs. Its benefits include responsive behaviour, reusable patterns, consistency and faster prototyping. Developers still need HTML and CSS knowledge to customise components and make them accessible.

### Practical evidence
This project loads Bootstrap 5.3.3 CSS and the JavaScript bundle from the official jsDelivr CDN. The navigation bar uses Bootstrap's responsive collapse behaviour, the content uses the grid classes, and the portfolio demonstrates Bootstrap cards, alerts, buttons and a working modal. The modal can be opened and closed using Bootstrap's component behaviour.

## 7. Section 5 — JavaScript

JavaScript is a programming language that adds dynamic behaviour to websites. It can respond to events, change page content, validate data, perform calculations and communicate with APIs.

### DOM and events
The Document Object Model (DOM) represents the page as objects. JavaScript can select elements using methods such as `querySelector()` and respond to user actions using event listeners.

```javascript
const button = document.querySelector("#addTask");
button.addEventListener("click", () => {
  console.log("The button was clicked");
});
```
This code selects a button and registers a click event. When the user clicks it, the callback function executes.

### Practical evidence
The JavaScript file `js/script.js` provides three main demonstrations:
1. **Task tracker:** users can add, complete and remove tasks. The tasks are saved in `localStorage`, so they persist after refreshing the same browser.
2. **CSS playground:** an input event updates the sample card's background colour.
3. **Form validation:** the contact form checks that the name, email and message appear valid and displays feedback. It does not send data to a server.

These examples demonstrate DOM selection, event handling, arrays, functions, conditional logic, JSON conversion and browser storage.

## 8. How the technologies work together

| Technology | Responsibility | Evidence in this project |
|---|---|---|
| HTML | Content structure and meaning | Semantic page sections, headings, links and forms |
| CSS | Visual presentation and responsive layout | Custom theme, grid, spacing and media queries |
| Bootstrap | Responsive framework and reusable components | Responsive navbar, grid, cards, alert and modal |
| JavaScript | Dynamic behaviour and interaction | Task tracker, colour input and form validation |

The browser parses HTML to create the document structure, applies CSS to style it and executes JavaScript to respond to user interaction. Bootstrap provides additional layout and component styles and scripts. In a larger full stack system, the front end would communicate with a back-end service through APIs, and the back end would interact with a database where persistent application data is required.

## 9. Testing plan and evaluation

The following tests should be carried out in a modern browser before submission. Record any issues found and correct them before creating the final ZIP.

| Test | Expected result | Result |
|---|---|---|
| Open `index.html` | Website loads and all sections appear | To be tested |
| Use navigation links | Each link moves to the correct section | To be tested |
| Resize to mobile width | Navbar collapses and layout adapts | To be tested |
| Change CSS colour picker | Sample card background changes | To be tested |
| Open Bootstrap modal | Modal appears and closes correctly | To be tested |
| Add a task | Task appears in the task list | To be tested |
| Complete/remove a task | Task status changes or item disappears | To be tested |
| Refresh after adding tasks | Tasks remain in the same browser | To be tested |
| Submit invalid contact details | Validation feedback appears | To be tested |
| Submit valid contact details | Success feedback appears; no data is sent | To be tested |

### Evaluation and limitations
The project provides explanations and practical evidence for all five assessment sections. It is responsive and uses separate files for HTML, CSS and JavaScript, which supports maintainability. Bootstrap is genuinely included through its official CDN, rather than only being described.

The task tracker uses localStorage, which is browser-specific and is not a shared database. The contact form performs client-side validation only and does not send messages. The portfolio does not include a server-side application, authentication system or production database. These are deliberate limitations of this educational portfolio and are stated clearly so that the project does not claim functionality it does not have.

## 10. Conclusion

This ePortfolio demonstrates my understanding of full stack development and the four front-end technologies required by the assignment. I have explained how the front end, back end and database contribute to a web application, and provided examples of semantic HTML, CSS styling, Bootstrap components and JavaScript interaction.

Building the website helped me connect the concepts with practical implementation. It also highlighted the importance of responsive design, semantic structure, maintainable code and testing. My next learning steps are to develop a server-side application, connect it to a database and build a complete application with secure user authentication.

## 11. References

The following official documentation was used as a technical reference. Review the sources yourself and add the date you accessed them if your institution requires an access date.

1. MDN Web Docs, **HTML: HyperText Markup Language**: https://developer.mozilla.org/en-US/docs/Web/HTML
2. MDN Web Docs, **CSS: Cascading Style Sheets**: https://developer.mozilla.org/en-US/docs/Web/CSS
3. MDN Web Docs, **JavaScript**: https://developer.mozilla.org/en-US/docs/Web/JavaScript
4. Bootstrap, **Documentation**: https://getbootstrap.com/docs/5.3/getting-started/introduction/
5. MDN Web Docs, **Client-side form validation**: https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation

## 12. Final submission checklist

- [ ] Add your student ID if required by your college.
- [ ] Add the correct submission date.
- [ ] Open the website and test every item in the testing table.
- [ ] Check that the Bootstrap CDN can load when connected to the internet.
- [ ] Check all text, spelling, navigation and contact details.
- [ ] Review the work and be prepared to explain the code and demonstrations.
- [ ] Compare the final project with any additional Canvas guidance and submit the ZIP file.

**Important:** This project is designed to address the Excellent descriptors in the supplied grading grid, but no mark can be guaranteed. The final result depends on the lecturer's judgement, the full module guidance, your testing evidence and your ability to explain and demonstrate your own work. Personalise the report, test the site yourself and follow your institution's academic integrity rules.
