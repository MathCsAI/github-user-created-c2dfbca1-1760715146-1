# GitHub User Account Info Fetcher

This is a single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for a responsive and professional user interface. It allows users to fetch the account creation date of any GitHub username using the GitHub API.

## Features

*   **GitHub User Lookup**: Enter a GitHub username and retrieve their account creation date.
*   **Dynamic Display**: The creation date is displayed in `YYYY-MM-DD UTC` format.
*   **API Integration**: Uses `fetch()` to interact with the official GitHub API (`https://api.github.com/users/{username}`).
*   **Optional Authentication**: Supports passing a GitHub Personal Access Token (PAT) via a URL query parameter (`?token=YOUR_TOKEN`) to increase API rate limits for requests.
*   **Loading States**: Provides visual feedback while data is being fetched.
*   **Error Handling**: Displays user-friendly messages for API errors (e.g., user not found, rate limit exceeded) and network issues.
*   **Responsive Design**: Built with Bootstrap 5 for optimal viewing across various devices.
*   **Vanilla Stack**: No build tools or complex frameworks, just plain HTML, CSS, and JavaScript.

## Setup and Usage

1.  **Clone or Download**:
    *   Save the `index.html` file to your local machine.
    *   Save the `README.md` and `LICENSE` files alongside it (optional for functionality, but good practice).

2.  **Open in Browser**:
    *   Simply open the `index.html` file in any modern web browser. No server is required, as all functionality is client-side.

3.  **Fetch GitHub User Info**:
    *   Enter a valid GitHub username (e.g., `octocat`, `github`) into the input field.
    *   Click the "Get Creation Date" button.
    *   The application will display the account's creation date (in `YYYY-MM-DD UTC` format) below the form, or an error message if the user is not found or an API error occurs.

4.  **Using a Personal Access Token (Optional)**:
    *   If you encounter API rate limit issues (especially for unauthenticated requests), you can generate a GitHub Personal Access Token (PAT) from your GitHub settings.
    *   Append `?token=YOUR_TOKEN_HERE` to the URL in your browser's address bar. For example: `file:///path/to/index.html?token=ghp_abcdef1234567890`.
    *   The application will automatically detect and use this token in the `Authorization` header for API requests.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **CSS3**: Styling, including custom styles for loading spinners and layout adjustments.
*   **JavaScript (ES6+)**: All client-side logic, API calls, DOM manipulation, and event handling.
*   **Bootstrap 5**: A popular CSS framework for responsive design and pre-built components. Loaded via CDN.

## Project Structure

```
.
├── index.html
├── README.md
└── LICENSE
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.

---

**Note**: This application makes direct calls to the GitHub API. Be mindful of GitHub's API rate limits. Unauthenticated requests are subject to stricter limits. Using a personal access token (as described above) can help mitigate this.