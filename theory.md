1.  What is Emmet?
    Emmet is a plugin used in code editors like VS Code that helps write HTML and CSS faster. It uses short abbreviations that expand into full code snippets.  
    Example: `div.container>ul>li*3` → creates a full HTML structure instantly.

---

2.  Difference between a Library and a Framework

- **Library:** You call the code when you need it. (Example: React)
- **Framework:** It controls the flow; you fit your code into it. (Example: Angular)
  In short, libraries give freedom; frameworks give structure.

---

3.  What is CDN? Why do we use it?
    A **CDN (Content Delivery Network)** delivers files (like JS, CSS, or images) from servers closer to the user.  
    We use CDNs to:

- Speed up website loading
- Reduce server load
- Improve reliability

---

4.  Why is React known as React?
    React is called “React” because it reacts to data changes — when data updates, React re-renders only the necessary parts of the UI efficiently.

---

5.  What is crossorigin in the script tag?
    The `crossorigin` attribute is used when loading scripts from a different domain.  
    It helps browsers handle security, caching, and resource sharing between sites.

---

6.  What is the difference between React and ReactDOM?

- **React** → Handles component creation, state, and logic.
- **ReactDOM** → Handles rendering those components into the browser DOM.

---

7. Difference between react.development.js and react.production.js

- **Development:** Includes extra warnings, debugging info, and slower performance.
- **Production:** Optimized, smaller file, faster performance — used for live apps.

---

8. What is async and defer?

Both are attributes for loading external scripts without blocking HTML parsing.

| Attribute | When Script Executes       | Description                            |
| --------- | -------------------------- | -------------------------------------- |
| `async`   | As soon as script loads    | Doesn’t wait for HTML or other scripts |
| `defer`   | After HTML is fully parsed | Executes scripts in order              |
