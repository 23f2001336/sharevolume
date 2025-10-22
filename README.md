# SEC Company Shares Outstanding Viewer

This project provides a single-page, responsive web application built with HTML and Tailwind CSS to display common stock shares outstanding data fetched from the U.S. Securities and Exchange Commission (SEC) EDGAR API.

## Features

- **Dynamic Data Fetching:** Retrieves `EntityCommonStockSharesOutstanding` data for a specified CIK (Central Index Key).
- **Max/Min Values:** Highlights the maximum and minimum common stock shares outstanding values for fiscal years after 2020.
- **Responsive Design:** Utilizes Tailwind CSS for a clean, mobile-first, and responsive user interface.
- **CIK Parameter Support:** Allows fetching data for any 10-digit CIK by appending `?CIK=<your-cik>` to the URL (e.g., `index.html?CIK=0001018724`). The application updates without a full page reload.
- **Initial Load:** Defaults to Chevron Corporation (CIK `0000093410`) if no CIK parameter is provided.

## How to Use

1.  **Open `index.html`:** Simply open the `index.html` file in your web browser. By default, it will display data for Chevron Corporation.
2.  **Specify a CIK:** To view data for a different company, append a `?CIK=` query parameter to the URL in your browser's address bar.
    *   Example: `index.html?CIK=0001018724` (for Apple Inc.)

    *Note: The application uses a public CORS proxy (`https://corsproxy.io/`) for dynamic CIK fetches to circumvent potential browser same-origin policy restrictions when accessing the SEC API directly from client-side JavaScript. This proxy is not required for the initial Chevron data fetch which might work directly.*

## Project Structure

-   `index.html`: The core single-page application, containing all HTML, CSS (via Tailwind CDN), and JavaScript logic.
-   `README.md`: This file, providing project information.
-   `LICENSE`: The MIT License for this project.
-   `uid.txt`: An attached text file (content not directly used in the HTML rendering).

## Development Notes

-   The application adheres to SEC guidance for API usage, including setting a descriptive `User-Agent` header for requests originating from the client-side script.
-   Data is filtered for fiscal years greater than "2020" and includes only numeric values for shares outstanding.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
