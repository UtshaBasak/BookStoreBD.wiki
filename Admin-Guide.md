# Admin Guide

The admin panel is at `/admin`. An account becomes an administrator when its
e-mail is in the server's `ADMIN_EMAILS` setting; the role is applied the next
time it signs in.

Every list in the panel has search, filters, sorting, paging and a **Refresh**
button. The logo at the top left goes back to the shop.

## Sections

| Section | What it is for | Filters and sorting |
| --- | --- | --- |
| **User Management** | Every account. Delete one if needed. | Everyone / sellers / buyers only; newest, oldest, name |
| **Transaction History** | Every order, with its books and totals | Status, date from/to; newest, oldest, total |
| **Book List** | Every listing, with its seller | New/old, in stock / running low / sold out, discounted or not; newest, oldest, title, price, least stock |
| **Return Management** | Return requests, with the buyer's photos and refund bKash number | Pending / approved / rejected; newest, oldest |
| **Seller Payouts** | What sellers are owed and have been paid | To pay / in return window / paid; oldest, newest, amount |
| **Reviews** | Every review in the shop | Stars, seller replied or not, reported or not; newest, oldest, rating, most reported |
| **Reported Reviews** | Reviews someone objected to | Stars; most reported, newest, oldest, rating |

## Orders

**Track The Order** on any order opens its admin page. From there you can:

- move it to **any** stage. Sellers can only go as far as *Shipped*, so
  **Out for Delivery** and **Delivered** are always set here;
- **cancel** it at any point before delivery, with a reason. Every book still
  in it is cancelled, the stock goes back on sale, and the buyer and sellers
  are told why.

Cancelled books stay in the order struck through, and are left out of every total.

## Returns

Open the photos with **View**, then **Approve** or **Reject**. The buyer and
the seller are both notified.

On approval the buyer is e-mailed where to send the book. Refund the book's
price to the bKash number shown, within 15 working days of it arriving. An
approved return is never paid out to the seller.

## Seller payouts

| Tab | Means |
| --- | --- |
| **To pay** | Delivered, the 7-day return window has closed, and no return is open |
| **In return window** | Delivered, but the buyer can still ask for a return. Shows the date each becomes payable. |
| **Paid** | Paid, with the date and bKash transaction ID |

To pay a seller, send the amount shown (the books' price minus 5%) to their bKash
merchant number. Then enter the bKash **TrxID** and choose **Mark paid**. The
seller is notified. A seller with no merchant number cannot be marked paid
until they add one.

## Reviews

Reporting hides nothing: a reported review stays up and keeps counting
towards the book's score until you decide.

- **Remove the review** if it breaks the rules. It stops counting towards the score.
- **It is fine — clear the reports** (in Reported Reviews) to leave it up and empty its reports.

## Notifications

Administrators are notified of new orders, cancellations, return requests and
reported reviews. The admin panel itself has no bell; use the one in the shop's
header, or `/notifications`.
