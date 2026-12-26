# Demo Café – Point of Sale System

A responsive, browser-based Point of Sale (POS) demo for a café. Users can browse and search products, build a sale, apply a discount, adjust the service charge, and calculate customer payments and change.

## Features

- **Product catalogue:** Displays six café products with prices and available stock.
- **Product search:** Search product names without case sensitivity. Search terms can match the beginning of any word in a product name.
- **Cart management:** Add products, increase or decrease quantities, and remove an item when its quantity reaches zero.
- **Stock protection:** Prevents adding more units to a sale than are currently available.
- **Discount control:** Enter a discount rate from 0% to 100%.
- **Editable service charge:** Set the service charge rate for each sale from 0% to 100%. The default rate is 10%.
- **Clear price breakdown:** Shows the original subtotal, discount, subtotal after discount, service charge, and final total.
- **Payment validation:** Checks that the cash amount is valid and sufficient before completing a sale.
- **Change calculation:** Calculates the change due to the customer.
- **Sale completion and reset:** Deducts sold quantities from stock and resets the cart, discount, service charge, and cash input for the next sale.
- **Clear sale:** Clears the current cart and resets the sale inputs.
- **Light and dark themes:** Switch between light and dark appearance. The selected theme is saved in the browser when local storage is available.
- **Responsive layout:** Adapts to desktop, tablet, and mobile screen sizes.

## Price Calculation

The system applies the discount before calculating the service charge.

1. **Original Subtotal** = Sum of each product's price multiplied by its quantity.
2. **Discount Amount** = Original Subtotal × Discount Rate ÷ 100.
3. **Subtotal After Discount** = Original Subtotal − Discount Amount.
4. **Service Charge** = Subtotal After Discount × Service Charge Rate ÷ 100.
5. **Final Total** = Subtotal After Discount + Service Charge.
6. **Change** = Cash Received − Final Total.

### Example

For a sale with an original subtotal of LKR 600, a 10% discount, and a 10% service charge:

| Description | Amount |
|---|---:|
| Original Subtotal | LKR 600.00 |
| Discount (10%) | − LKR 60.00 |
| Subtotal After Discount | LKR 540.00 |
| Service Charge (10%) | LKR 54.00 |
| **Final Total** | **LKR 594.00** |

The service charge is calculated on the discounted subtotal. It is not deducted from the discount.

## Product Catalogue

The demo starts with the following products and stock quantities:

| Product | Price | Initial Stock |
|---|---:|---:|
| Flat White | LKR 850.00 | 10 |
| Iced Latte | LKR 950.00 | 8 |
| Ceylon Tea | LKR 450.00 | 20 |
| Butter Cake | LKR 600.00 | 3 |
| Chicken Wrap | LKR 1,450.00 | 5 |
| Smoothie Bowl | LKR 1,800.00 | 2 |

## Getting Started

This project is a single-page HTML application. It does not require a package installation or build process.

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Browse the products and add items to the sale.
5. Adjust the discount and service charge rates if required.
6. Enter the cash received and select **Complete Sale**.

You can also use a local development server if you prefer to run the page through `localhost`.

## Validation Rules

- A product cannot be added when its stock is zero.
- The cart quantity cannot exceed the available stock.
- Discount and service charge rates must each be between 0% and 100%.
- A sale cannot be completed with an empty cart.
- Cash received must be entered as a valid, non-negative number.
- Cash received must be equal to or greater than the final total.
- The application displays an error message when validation fails.
- A successful sale deducts the sold quantities from the available stock.

## Responsive Design

The interface uses CSS Grid and media queries to adjust the product catalogue and checkout panel for different screen widths. On smaller screens, the checkout panel moves below the product catalogue to keep the workflow readable and avoid horizontal scrolling.

## Technology Used

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage (to remember the selected theme)

## Project Structure

```text
project-folder/
└── index.html
```

The HTML, CSS, and JavaScript are contained in the single `index.html` file.

## Current Scope and Limitations

- This is a front-end demonstration application.
- Product details and initial stock quantities are defined in the JavaScript code.
- Sale and stock data are held in the current browser page session; there is no database or server-side storage.
- The application does not include user accounts, staff roles, sales reports, receipt printing, or an online payment gateway.
- The application demonstrates cash validation and change calculation; it does not process real payments.

## Future Improvements

Possible future enhancements include:

- Connect the application to a backend and database.
- Store sales and stock updates persistently.
- Add sales history and reporting.
- Add printable or downloadable receipts.
- Add user authentication and role-based access.
- Support additional payment methods.

## Usage Note

This project is intended as a demonstration of a café checkout workflow. It should be connected to secure backend services and tested further before being used for real business transactions.
