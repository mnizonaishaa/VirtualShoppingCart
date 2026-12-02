# CHASE IT — Online Shopping Application

CHASE IT is a small online-store application built with Streamlit. Customers can browse products, manage a cart and wishlist, place orders, and follow delivery progress. Store administrators can maintain the catalogue, manage orders and discounts, and moderate customer reviews.

The application stores its data in local JSON files, so it can be run and explored without configuring a database or external service.

## What you can do

### Shop as a customer

- Browse the home page and product catalogue; search, filter by category, and sort products.
- Open product details to see descriptions, availability, ratings, and customer reviews.
- Add products to the cart or wishlist. Out-of-stock products can be saved and can have restock alerts requested.
- Check out with delivery contact details, apply an active discount code, and download an order receipt as a PDF.
- Follow an order through **Processing**, **Packed**, **Shipped**, and **Delivered**.
- Review a product after an order containing it has been marked **Delivered**.
- Manage account details, delivery information, profile photo, and password.

### Manage the store as an administrator

- View sales and order summaries, product stock, and restock requests.
- Add and edit products, categories, stock levels, images, and product highlights.
- Update order statuses and review delivery details.
- Create and manage discount codes.
- Read and remove customer reviews.

## Run the application

You need Python installed. From the project directory, create and activate a virtual environment, then install the dependencies.

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Streamlit opens the store in your browser, usually at <http://localhost:8501>. If it does not open automatically, copy that address into your browser.

Dependencies are listed in [`requirements.txt`](./requirements.txt). The app uses Streamlit for the interface, pandas and matplotlib for reports, and ReportLab for PDF receipts.

## Demo accounts

The included demo data provides these accounts:

| Role | Username | Password |
| --- | --- | --- |
| Administrator | `admin` | `admin` |
| Customer | `jdoe` | `123456` |

These are for local demonstration only. Change or remove the demo credentials before exposing the app to other users.

## Data and project files

- `app.py` starts the app and routes users to the appropriate pages.
- `customer.py` and `admin.py` contain the customer and administrator pages.
- `modules/` contains shared features such as checkout, authentication, product handling, reviews, and PDF receipts.
- `data/` contains the JSON records for products, users, orders, discounts, reviews, and notifications.
- `images/` contains the product images used by the catalogue.

The JSON files are the app's local data store. Back them up before making manual edits or replacing the demo data. Product images can be added to `images/` and selected when editing a product in the administrator area.

## Configuration notes

- The flat delivery charge is **PKR 200 per order**. It is defined by `DELIVERY_FEE` in `modules/checkout.py`.
- Order statuses are managed from the administrator's Orders page.
- Product ratings and reviews are shared with the product catalogue; review eligibility requires a delivered order for that product.
