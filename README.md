# Shellcase – iPhone Back Covers Website

Premium aur Girls iPhone covers ki static website (HTML + CSS + JavaScript). Koi server ya build ki zarurat nahi.

## Files
- `index.html`: website ka page
- `style.css`: theme / design
- `app.js`: products, cart, GST, filters
- `products.json`: saare covers ka data (naam, price, photos ki sankhya)
- `images/<model-slug>/<cover-id>/<n>.jpg`: cover ki photos
- `images/common/magsafe-features/1.jpg`: ye photo har cover ki gallery me last me aati hai

## GitHub Pages par live kaise kare
1. github.com par naya repository banao (jaise `shellcase`), Public rakho.
2. **Add file > Upload files** par jao. Pehle `index.html`, `style.css`, `app.js`, `products.json`, `README.md`, `.nojekyll` upload karo, phir **Commit changes**.
3. Phir `images` folder upload karo. GitHub ek baar me sirf 100 files leta hai, isliye `images` ke andar ke folders 2 ya 3 baar me upload karo.
4. **Settings > Pages** me **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)** chuno aur Save karo.
5. 1 se 2 minute baad site is link par khulegi: `https://<tumhara-username>.github.io/<repo-name>/`

Git command se karna ho to:
```
git init
git add .
git commit -m "Shellcase website"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## Naya cover ya photo kaise jode
1. Photos `images/<model-slug>/<cover-id>/1.jpg, 2.jpg, ...` me rakho (jaise `images/iphone-17/cover-07/1.jpg`).
2. `products.json` me ek naya product block jodo. `price` 129 (regular) ya 199 (premium), `tier` `regular` ya `premium`, `category` `girls` ya `general`, `imageCount` = photos ki sankhya.
3. List me jo cover upar rakhna hai use pehle likho.

## Prices aur GST
- Regular cover ₹129, premium cover ₹199 (GST se pehle).
- 18% GST cart me subtotal ke upar add hota hai. Rate `products.json` me `gstRate` se badalta hai.
- 2 ya zyada covers par delivery free hai (`freeDeliveryAt`). Isse kam par delivery fee ₹49 (`deliveryFee`).

Note: ye frontend demo hai. Cart aur orders sirf browser me save hote hain. Asli payment ke liye payment gateway aur backend alag se jodna padega.
