# WhatsApp AI Customer Messaging Automation

An n8n workflow that uses WhatsApp, OpenAI, PostgreSQL and Google Sheets to answer customer questions, track buying intent and assist with order collection for an online retail business.

> **Template note:** This is a sanitized workflow export. It is not a one-click deployment. Import it into your own n8n instance, connect your own accounts and spreadsheet, update the business prompt, and test before activation.

## 1. What the automation does

1. Receives incoming WhatsApp **text messages**.
2. Sends the message and conversation context to an OpenAI-powered AI Agent.
3. Uses PostgreSQL Chat Memory to keep conversation context per WhatsApp sender.
4. Looks up product, FAQ and existing customer information from Google Sheets.
5. Classifies the customer into one intent:
   - `INQUIRY` — general questions.
   - `INTERESTED` — showing interest in a product.
   - `CHECKOUT` — wants to place an order.
6. Updates the customer record and processes checkout details.
7. Checks whether required order information is present and whether the customer confirmed the order.
8. Saves confirmed orders to the **Order Details** sheet and replies through WhatsApp.

The current workflow routes text messages. Image, audio and other non-text message handling is not included in the exported connections.

## 2. Requirements, credentials and main nodes

### You need

- An n8n instance.
- A Meta WhatsApp Business Cloud API setup and a WhatsApp number.
- An OpenAI API account with access to `gpt-5-mini`.
- A PostgreSQL database reachable by n8n.
- A Google account with access to Google Sheets.

### Credentials to connect in n8n

| Credential | Used by |
|---|---|
| WhatsApp OAuth/API | WhatsApp Trigger and Send message |
| OpenAI API | OpenAI Chat Model |
| PostgreSQL | Postgres Chat Memory |
| Google Sheets OAuth2 | All Google Sheets nodes |

The WhatsApp Trigger and Send message nodes may require separate WhatsApp credential entries, depending on your n8n credential setup.

### Main nodes in this workflow

| Area | Nodes |
|---|---|
| Incoming message | WhatsApp Trigger, If1 |
| AI and memory | AI Agent, OpenAI Chat Model1, Postgres Chat Memory |
| Google Sheets lookups | Get Products Details, Get FAQ, Get Customer Details |
| Processing and routing | Code in JavaScript, Switch |
| Customer/order records | Create New Record1, Create Order, Check Order Details, Confirmed For Shipment, Edit Fields, Ready For Shipment, Edit Fields1 |
| WhatsApp reply | Send message |

**18 nodes total.** The workflow uses 6 Google Sheets nodes: 3 lookup tools and 3 record operations.

## 3. Google Sheets structure

Create one Google Spreadsheet with these four tabs. Keep the tab names and column headers exactly as shown because the workflow refers to them.

### A. `customer details`

Stores the latest customer and conversation/order information.

| Column |
|---|
| `UID` |
| `Customer_Name` |
| `Phone` |
| `Delivery_Address` |
| `Ordered_Items` |
| `last_intent` |
| `interested_products` |
| `last_message` |
| `last_reply` |
| `order_status` |
| `customer_confirmed` |
| `payment_method` |
| `transaction_id` |
| `total_amount` |
| `delivery_fee` |
| `Date_&_Time` |

![Customer details sheet](assets/screenshots/customer-details.png)

### B. `Products`

The product lookup table.

| Product Name | Price | Stock |
|---|---:|---:|
| Blazzer | 150 TK | 10 |
| Trouser | 120 TK | 5 |
| Shirt | 250 TK | 8 |

![Products sheet](assets/screenshots/products.png)

Replace the sample products, prices and stock with your own catalog.

### C. `FAQ`

The FAQ lookup table.

| Questions | Answers |
|---|---|
| Where are your products made? | All our products are proudly made in Bangladesh. |
| What is the delivery charge inside Dhaka? | Delivery inside Dhaka costs ৳80. |
| What is the delivery charge outside Dhaka? | Delivery outside Dhaka costs ৳120 per piece. |
| Can I return a product if I don't like it? | Yes, you can return or send back a product you don't like without any additional cost. |
| Can I get a refund after returning a product? | Yes, you can request a refund if you don't like the product, at no additional cost. |

![FAQ sheet](assets/screenshots/faq.png)

Add or edit questions and answers for your own business.

### D. `Order Details`

Stores orders after the workflow's customer-confirmation branch is satisfied.

| Column |
|---|
| `UID` |
| `Order_ID` |
| `Customer_Name` |
| `Phone` |
| `Delivery_Address` |
| `Ordered_Items` |
| `order_status` |
| `customer_confirmed` |
| `payment_method` |
| `transaction_id` |
| `total_amount` |
| `delivery_fee` |
| `Date_&_Time` |

![Order details sheet](assets/screenshots/order-details.png)

## 4. Architecture flow

```mermaid
flowchart TD
    A[WhatsApp Trigger] --> B{Text message exists?}
    B -->|Yes| C[AI Agent]
    C --> D[OpenAI Chat Model]
    C <--> E[PostgreSQL Chat Memory]
    C --> F[Google Sheets tools<br/>Products, FAQ, Customer]
    C --> G[JavaScript: parse JSON]
    G --> H{Intent Switch}
    H -->|INQUIRY| I[Update customer record]
    H -->|INTERESTED| I
    H -->|CHECKOUT| J{Missing order fields?}
    J -->|Yes| L[Prepare reply]
    J -->|No| M[Save/update customer order]
    M --> N{Customer confirmed?}
    N -->|Yes| O[Append to Order Details]
    N -->|No| L
    I --> L
    O --> L
    L --> P[Send WhatsApp reply]
```

## 5. How to install

### Step 1 — Prepare Google Sheets

Create one spreadsheet with these four tabs:

- `customer details`
- `Products`
- `FAQ`
- `Order Details`

Add the exact headers from section 3. Add your own products and FAQ records.

### Step 2 — Import the workflow

Download [`whatsapp-ai-customer-messaging.json`](workflows/whatsapp-ai-customer-messaging.json).

In n8n:

1. Create a new workflow or open the workflow editor.
2. Open the editor's **⋯** menu.
3. Select **Import from File**.
4. Choose the downloaded JSON file.

You can also use **Import from URL** after this repository is public. Copy the file's **Raw** URL from GitHub and paste it into n8n.

### Step 3 — Connect credentials

Open the relevant nodes and assign your own:

- WhatsApp credentials to **WhatsApp Trigger** and **Send message**.
- OpenAI credential to **OpenAI Chat Model1**.
- PostgreSQL credential to **Postgres Chat Memory**.
- Google Sheets credential to all six Google Sheets nodes.

### Step 4 — Select your spreadsheet

In each of the six Google Sheets nodes, select your own spreadsheet and the correct tab:

- `Get Products Details` → `Products`
- `Get FAQ` → `FAQ`
- `Get Customer Details` → `customer details`
- `Create New Record1` → `customer details`
- `Create Order` → `customer details`
- `Ready For Shipment` → `Order Details`

Check each node's column mapping after selecting your sheet.

### Step 5 — Configure WhatsApp

- Set your own **Phone Number ID** in the `Send message` node.
- Configure the WhatsApp Business Cloud API webhook in Meta.
- Make sure the `messages` webhook event is subscribed and the callback is connected to your n8n WhatsApp Trigger.
- Complete any verification and activation steps required by your Meta/n8n setup.

### Step 6 — Update the AI Agent prompt

Open **AI Agent** and customize the system message for your business. Review at least:

- Business name, country and currency.
- Product catalog source.
- Delivery fees and coverage.
- Return/refund policy.
- Payment methods and payment instructions.
- Customer/order fields and business rules.

The supplied prompt contains Bangladesh retail examples and defaults. Do not use those unchanged unless they match your business.

### Step 7 — Test before activation

Test at least:

- A general product question (`INQUIRY`).
- A specific product-interest question (`INTERESTED`).
- A checkout request with missing information.
- A complete order awaiting confirmation.
- An explicit confirmation after an order summary.

Confirm that the customer sheet, order sheet and WhatsApp replies are correct. Keep the workflow inactive until the tests pass.

---

**Important:** Never commit API tokens, credentials, private webhook values, customer phone numbers or real order data to a public repository. This workflow has account-specific credential references and spreadsheet identifiers removed; you must configure your own resources after import.
