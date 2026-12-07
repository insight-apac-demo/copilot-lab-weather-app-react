# Section 6: Testing

**Time:** 10 minutes

## Objectives

- Write tests with Vitest and React Testing Library.
- Use GitHub Copilot to generate test cases.

## Activities and GitHub Copilot Prompts

### 6.1. Write a Simple Test

1. Install the Testing Tools

   - The Vite template does not include a test runner, so install Vitest and React Testing Library:

     ```bash
     npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom
     ```

   - Add a `test` script to the `scripts` section of `package.json`:

     ```json
     "test": "vitest --environment jsdom"
     ```

2. Create a Test File

   - Create `src/App.test.tsx`.
   - Add these imports at the top of the file:

     ```tsx
     import { describe, it, expect } from "vitest";
     import "@testing-library/jest-dom/vitest";
     ```

3. Type Test Description

   - Invoke the **Inline Chat** (`Ctrl+I` or `Cmd+I`) and perform a query with the **tests** command, like the following:

     ```md
     /tests Test if the App component renders correctly
     ```

   - Run the tests with `npm test`
   - If Copilot suggests Jest APIs (such as `jest.fn()`), ask it to use Vitest instead (for example, `vi.fn()`)
   - Try asking for additional tests to check that the forecast shows when you input a city

### 6.2. Writing Testable Code

1. Refactor for Easier Testing

   - Open the **Chat View** (`Ctrl+Alt+I` or `Cmd+Alt+I`) and perform a **workspace** query like the following:

     ```md
     How can I make the App component more testable?
     ```

   - Copilot will offer several suggestions that will make testing easier
   - Try implementing some of the sugggestions and then repeat the process outlined above in 6.1.

---

[Previous - Responsive Design and Accessibility](./05-responsive-design-and-accessibility.md) | [Next - Documentaion and readme generation](./07-documentation-and-readme-generation.md)
