# LeftoverChef

Building AI course project

## Summary

LeftoverChef helps households waste less food. It reads grocery receipts, estimates when each item will spoil and suggests recipes that use the items closest to their expiry date first. Building AI course project.

## Background

A large share of the food bought by households is thrown away, often because it was forgotten in the fridge until it went bad. This wastes money and causes avoidable CO₂ emissions from producing, transporting and disposing of food.

Problems this project addresses:
* People lose track of what they bought and when it expires
* Cooking ideas usually start from a craving, not from what needs to be used up
* Planning meals around expiry dates takes time that busy people don't have

My motivation: Almost everyone knows the moment of finding forgotten vegetables or dairy products at the back of the fridge. I want a tool that reminds people what to cook *before* that happens, without having to type in every item by hand. The idea also brings together several methods from the Building AI course in one practical, everyday application.

## How is it used?

1. After shopping, the user takes a photo of the receipt (or imports a digital receipt).
2. The app recognizes the items and estimates a "use by" date for each one.
3. Every day, the app shows a short list: *"Use these soon"*, together with 3 recipe suggestions that use as many of those items as possible.
4. The user marks items as used or thrown away. This feedback improves the shelf-life estimates over time.

Users:
* Households, students and families who want to save money and reduce waste
* Small shared flats, where nobody feels responsible for the fridge

The app should be quick to use (one photo, one glance per day). It should never shame users for throwing food away, but motivate them by showing the money and CO₂ they saved.

## Data sources and AI methods

**Data**
* Grocery receipts photographed by the user
* Open recipe datasets with ingredient lists (for example recipe collections published under an open license)
* Public shelf-life guidelines for common food categories
* The user's own feedback (used / thrown away) for personalization

**AI methods**

| Task | Method |
|---|---|
| Reading the receipt | Optical character recognition (OCR) with a pretrained neural network |
| Mapping receipt lines to food categories | Text classification with bag-of-words / TF-IDF features and Naive Bayes |
| Estimating days until spoilage | Linear regression on food category, storage type and the user's past feedback |
| Suggesting recipes | Nearest-neighbor search: recipes and the fridge contents are represented as TF-IDF vectors of ingredients, and the closest recipes are recommended, weighted by how urgently each item must be used |

A first prototype can run without OCR: the user types or selects items, and the recipe matching works with nearest neighbors on ingredient vectors.

## Challenges

* **Receipt quality:** Abbreviated product names on receipts ("BIO TOM 500G") are hard to map to food types.
* **Real shelf life varies:** It depends on storage, packaging and whether the item was opened. Estimates will sometimes be wrong, so the app must never claim that food is safe to eat. Users should still check smell and look.
* **User effort:** If users don't mark items as used, the predictions drift away from reality.
* **Privacy:** Receipts reveal shopping habits. Data should stay on the device or be stored only with clear consent.
* **Diets and allergies:** Recipe suggestions must respect dietary restrictions, which requires reliable ingredient data.

## What next?

* Build a simple prototype in Python: manual item entry + nearest-neighbor recipe matching
* Test it for a few weeks in my own household and measure how much food is thrown away
* Add receipt scanning and connect to digital receipts offered by supermarkets
* Shared fridge mode for flats and families
* Partnerships with supermarkets or food-sharing initiatives, so that items that won't be used in time can be given away

Skills and help needed: mobile app development, OCR, and access to good open recipe data.

## Acknowledgments

* Inspired by the [Building AI course](https://buildingai.elementsofai.com/) by Reaktor and the University of Helsinki, especially the sections on nearest neighbors, TF-IDF and Naive Bayes
* Inspired by the K-Ruoka webshop case in the course, which recommends groceries and generates shopping lists
## License

© 2026 BubbleBee1277. All rights reserved.

The text, concept description and any code in this repository are protected by copyright. They may be read and discussed, but must not be copied, modified, redistributed or used commercially without prior written permission from the author.
Use by the Building AI course (Reaktor / University of Helsinki) as described in the course terms is permitted.
