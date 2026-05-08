# UX Usability Testing: Customer Shopping and Checkout Flow

**Date:** 08/05/2026  
**Focus:** Customer browsing, basket management, saved delivery details, saved payment details, and checkout flow  
**Participants:** 2 independent users simulating supermarket customers  
**Device:** Desktop browser

## Test Objective

To validate that the customer side of the system is easy to understand for users completing a typical online supermarket shopping journey. This test focuses on whether customers can browse products, add items to their basket, review their basket, manage account details, select saved delivery/payment information, and complete checkout with minimal confusion.

This directly tests the customer persona pain points around trust, clarity, time-saving, and accurate order completion.

## The Scenario

Users were placed on the customer-facing side of the 2850Mart web app and given the following prompt:

> "You are a customer planning a weekly supermarket shop. Please browse the product catalogue, add several items to your basket, review your basket, sign in or use an existing customer account, check your saved delivery address and payment card, then complete the checkout process using a delivery slot."

## Observations

### User 1 (Participant A)

- **Navigation & Browsing:** The user was able to move through the product catalogue and understood the category filters and search controls without needing guidance.
- **Basket Management:** The user successfully added products to the basket and noticed that the basket count updated. They understood that the basket panel allowed them to review items before checkout.
- **Account/Profile Understanding:** The user found the profile page understandable and recognised that saved delivery addresses and payment cards were stored for future checkout use.
- **Checkout Flow:** The user was able to select a saved delivery address and understood the delivery slot selection.
- **Friction Point:** The user expected saved payment details to appear clearly in checkout and wanted the selected card to be more visually obvious, similar to how saved delivery addresses are presented.

### User 2 (Participant B)

- **Navigation & Browsing:** The user completed product browsing smoothly and understood the distinction between product listing, basket, and checkout pages.
- **Basket Management:** The user successfully changed quantities and reviewed the basket before checkout.
- **Delivery Address Selection:** The saved address dropdown was easy for the user to understand. They commented that switching between saved addresses felt clear and familiar.
- **Payment Selection:** The user understood that payment cards could be saved in the profile, but initially looked for a clearer saved-card selector in checkout.
- **Friction Point:** The user wanted stronger confirmation that their saved payment card had been selected, such as a visible card label or short helper text.

## Actionable Takeaways (Future Work)

*Note: Due to the impending project deadline, UI changes discovered during this late-stage testing have been noted, but may not be implemented before submission.*

1. **Improve Saved Payment Visibility:** The checkout payment section should make the currently selected saved card more visually prominent, so users can immediately confirm which card will be used.

2. **Add Clearer Payment Helper Text:** A short line such as "Using saved card ending 1234" could reassure users that they do not need to re-enter card details.

3. **Strengthen Checkout Confirmation:** After placing an order, the confirmation page could summarise the selected delivery address, delivery slot, and payment card ending digits to improve customer confidence.

4. **Improve Empty/Edge States:** If a customer has no saved payment cards or addresses, the checkout page should clearly explain what details are required and why.

5. **Maintain Consistency Between Profile and Checkout:** Since users can manage saved addresses and cards in the profile, checkout should mirror the same language and ordering so the experience feels connected.
