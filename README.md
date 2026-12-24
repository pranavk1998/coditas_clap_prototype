# Coditas Clap: Pre-order prototype

Open `index.html` in Chrome or Edge. Nothing to install. It needs no server or internet (only the font loads online).

## What to try

There are 24 fake employees with points, plus 30 days of order history.

1. **As Pranav (10,000 points):** add 2 Tiffins (pre-order) and a Cap (in stock) to the bucket. The Tiffin button greys out once your points run short.
2. Go to **My Bucket**, then **Place order**. Points are deducted and a confirmation email shows under the bell icon.
3. Open **My Orders**. Cancel the pre-order within 48 hours to get the points back.
4. Click **+48 hours** in the dark bar at the top. Pre-orders older than 48 hours become **Confirmed** and send an "Order confirmed" email.
5. Click **Admin view** at the top right (or pick HR Admin in "Logged in as"):
   - **Stock insights:** how many units are requested and by how many people, a restock plan showing what to order and how many (download as CSV), requests per item, new pre-orders per day, and stock status for every item. Restock an item here (confirmed orders are served first come, first served) or close a queue and refund everyone.
   - **Pickups:** send "Collect your order" emails and mark items collected.
   - **Queues:** see who is waiting, in order.
   - **Email log:** see every email sent.
   - **Users & points:** give or remove points, or log in as any fake user.

Data is saved in your browser. Use **Reset demo data** to start over.

## Files

- `index.html`: the prototype (one file, product photos built in)
- `Coditas Clap Pre-order Pitch.docx`: the pitch document

## Deploy on Coditas Lab

`lab.yml` and `server.js` serve the prototype on [Coditas Lab](https://lab.coditas.net/#/help). Run it locally the same way with `npm start`, then open http://localhost:3000.

The deployed address is public and the prototype has no sign-in. Data stays in each visitor's browser, so people do not see each other's orders.
