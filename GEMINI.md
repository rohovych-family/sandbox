# Code Generation Prompt

**1. Programming Language:**

*   [Specify the programming language, e.g., Python, JavaScript, C++, etc.]

**2. Goal of the Code:**

*   [Clearly and concisely describe what you want the code to do. What is the primary function or feature you want to implement?]

**3. Existing Code (if any):**

*   [If you have existing code that the new code should be based on or interact with, paste it here. This helps provide context.]

**4. Specific Requirements & Constraints:**

*   [List any specific requirements, such as:
    *   **Libraries/Frameworks:** (e.g., "Use the 'requests' library in Python", "Use React for the frontend")
    *   **Input/Output:** (e.g., "The function should take a string as input and return a boolean", "The script should read from a file named 'data.csv'")
    *   **Performance:** (e.g., "The code should be optimized for speed")
    *   **Style:** (e.g., "Follow PEP 8 conventions")]

**5. Example Usage (optional but recommended):**

*   [Provide an example of how you would use the code. This helps clarify your requirements.]

---

### Example Filled-Out Template:

**1. Programming Language:**

*   TypeScript

**2. Goal of the Code:**

*   Create a function that takes a URL as input and returns the number of words on the web page.

**3. Existing Code (if any):**

*   (None)

**4. Specific Requirements & Constraints:**

*   Use the `axios` library for HTTP requests and `cheerio` for HTML parsing.
*   The function should be named `countWordsOnPage`.
*   The function should be asynchronous and return a Promise.
*   Handle potential errors, such as invalid URLs or network issues.

**5. Example Usage (optional but recommended):**

*   `const url = "https://www.example.com";`
*   `countWordsOnPage(url).then(wordCount => {`
*   `  console.log(`The page has ${wordCount} words.`);`
*   `});`
