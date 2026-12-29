# Chikankari Margin Guard

A pricing and listing helper for Lucknow chikankari sellers.

## What it does
- Suggests a selling price from fabric, embroidery, washing and courier costs.
- Accounts for marketplace fees and returns
- Writes a ready-to-copy product listing (from a template, no AI yet)

## The formula
price = (costs + return loss) / (1 - fee - profit), rounded up to the next ₹10

Return loss counts only the courier charge entered. GST, packing and discounts are not included.

## Run it
Open `index.html` in any browser.

## Ideas for later
- AI-written listings in Hindi and English
- Save designs and track profit per order
- Monthly paid plan
