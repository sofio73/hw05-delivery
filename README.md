# hw05-delivery

პროგრამა (`delivery.js`) ითვლის შეკვეთის მიტანის საფასურსა და უფასო მიტანის სტატუსს.
**წესები:** წევრებისთვის ან 50 ლარის და მეტი შეკვეთისთვის მიტანა უფასოა; სხვა შემთხვევაში — `3 + 0.5` ლარი თითო კილომეტრზე.

## კოდი (`delivery.js`)

```javascript
// delivery.js - ითვლის შეკვეთის მიტანის საფასურსა და უფასო მიტანის სტატუსს.
// წესები: წევრებისთვის და 50 ლარის და მეტი შეკვეთისთვის მიტანა არის უფასო; სხვა შემთხვევაში 3 + 0.5 ლარი თითო კილომეტრზე.

// მონაცემები
const orderTotal = 42;
const distanceKm = 6;
const isMember = false;

// გამოთვლა
const baseFee = 3;
const perKmFee = 0.5;
const deliveryFee = baseFee + distanceKm * perKmFee;

// გადაწყვეტილება
let isFreeDelivery = false;
let finalDeliveryFee = deliveryFee;
let decisionText = "ფასიანი მიტანა";

if (isMember || orderTotal >= 50) {
  isFreeDelivery = true;
  finalDeliveryFee = 0;
  decisionText = "უფასო მიტანა";
} else {
  isFreeDelivery = false;
  finalDeliveryFee = deliveryFee;
  decisionText = "ფასიანი მიტანა";
}

// შედეგი
console.log(
  `შეკვეთა: ${orderTotal} ლარი, მანძილი ${distanceKm} კმ, წევრი: ${
    isMember ? "კი" : "არა"
  } -> ${decisionText} (საფასური: ${finalDeliveryFee} ლარი, სულ გადასახდელი: ${
    orderTotal + finalDeliveryFee
  } ლარი).`
);
