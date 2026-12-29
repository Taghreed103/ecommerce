# 🛒 FreshCart E-commerce

**A full online store, from browsing to checkout.**

🌐 [Live demo](https://ecommerce-8hf1.vercel.app)

## 📸 Screenshots

![FreshCart home page](docs/screenshots/home.jpg)

| Products | Categories | Product page |
| :---: | :---: | :---: |
| ![Products with price filter and sorting](docs/screenshots/products.jpg) | ![Shop by category](docs/screenshots/categories.jpg) | ![Product details with add to cart](docs/screenshots/product.jpg) |

## 🎯 The problem

Shoppers need to find a product quickly, keep the ones they like and pay without getting lost between pages.

## 💡 The solution

- 🔎 Browse by product, category, subcategory and brand
- ❤️ Wishlist and 🛍️ cart
- 💳 Checkout, saved addresses and order history
- 🔐 Register, log in and reset a forgotten password (NextAuth)
- ✅ Form validation with clear error messages

## 🧰 Tech stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS 4 · NextAuth · React Query · React Hook Form · Zod · Jest

Data comes from the [Route E-commerce API](https://ecommerce.routemisr.com).

## 🚀 Run locally

```bash
git clone https://github.com/Taghreed103/ecommerce.git
cd ecommerce
npm install
npm run dev
```

Create a `.env.local` file first. It is ignored by Git, so never commit it.

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=   # generate with: openssl rand -base64 32
GITHUB_ID=
GITHUB_SECRET=
```


## 👩‍💻 Author

**Taghreed Said**, Product Designer · [Portfolio](https://taghreed-said.vercel.app) · [LinkedIn](https://www.linkedin.com/in/taghreed-said) · [Behance](https://www.behance.net/taghreedSaid)
