# QA Testing Portfolio — Ashitha M Sureshan

Welcome to my Quality Assurance (QA) Testing Portfolio! This repository showcases my hands-on experience in **Manual Testing** and **API Testing** using industry-standard tools and documentation practices.

## 📌 Projects Overview

### 1. Manual Testing — Sauce Demo (E-Commerce)
* **File:** `Testcases.xlsx`
* **Scope:** End-to-end manual test cases covering core e-commerce workflows (Login, Product Sorting, Product Details, Cart, Checkout, and Logout).
* **Documentation:** Includes structured Test Cases (`Testcases` sheet) and linked Defect/Bug Reports (`Bug_Reports` sheet).

### 2. API Testing — ShopperStack
* **Files:** `API_SHOPPERSTACK.json` (Collection) & `New Environment.json` (Environment)
* **Scope:** Full CRUD operation testing and validation using Postman.
* **Endpoints Covered:**
  * `POST` — User Registration (`201 Created`)
  * `POST` — User Login & JWT Token Generation (`200 OK`)
  * `GET` — Fetch Shopper Details (`200 OK`)
  * `PATCH` — Update Shopper Details (`200 OK`)
  * `POST` — Add Address (`201 Created`)
  * `PUT` — Update Address (`200 OK`)
  * `DELETE` — Delete Address (`204 No Content`)
* **Assertions:** Automated status code validation scripts added for each request.

## 🛠️ Tools & Technologies
* **API Testing:** Postman (Collections, Environments, Bearer Token Auth, Test Scripts)
* **Manual Testing:** Microsoft Excel (Test Case Design, Bug Tracking)
* **Version Control:** GitHub

## 🚀 How to Run the Postman Collection
1. Download `API_SHOPPERSTACK.json` and `New Environment.json`.
2. Open **Postman** and click **Import** to upload both files.
3. Select **New Environment** from the top-right environment dropdown.
4. Run `UserReg` (with a fresh email/phone) and `UserLogin` to generate a new JWT token, update the environment variable, and execute the remaining requests.
