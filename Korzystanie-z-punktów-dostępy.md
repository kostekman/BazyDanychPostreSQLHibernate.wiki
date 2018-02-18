Lista wszystkich punktów dostępu:
- /orders/createOrders  metoda PUT
- /orders/readOrders metoda POST
- /orders/updateOrders metoda POST
- /orders/deleteOrders metoda DELETE
- /products/readProducts metoda POST

Szablon zapytań do punktów dostępu: 
Create Orders 
`{`
  "orderInfo":{`
  `"orderDate": "1996-07-04",`
  `"requiredDate": "1996-08-01",`
  `"shippedDate": "1996-07-16",`
  `"freight": 32,`
  `"shipName": "Vins et alcools Chevalier",`
  `"shipAddress": "59 rue de l'Abbaye",`
  `"shipCity": "Reims",`
  `"shipRegion": null,`
  `"shipPostalCode": "51100",`
  `"shipCountry": "France"`
`},`
  `"orderDetails": [`
  `{`
    `"productId":1,`
    `"quantity":1,`
`"unitPrice":20,`
    `"discount":0`
  `},  //opcjonalne`
  `{`
    `"productId":2,`
    `"quantity":3,`
`"unitPrice":30,`
    `"discount":0`
  `}] //opcjonalne `
`}`

Read Orders 
{
  "orderId":2  //opcjonalne
  "freight": 32,  //opcjonalne
  "shipName": "Vins et alcools Chevalier",  //opcjonalne
  "shipAddress": "59 rue de l'Abbaye",  //opcjonalne
  "shipCity": "Reims",  //opcjonalne
  "shipRegion": null,  //opcjonalne
  "shipPostalCode": "51100",  //opcjonalne
  "shipCountry": "France"  //opcjonalne
}

Delete Orders
{
  "orderId":2
}

Update Order 
{
  "orderId":2
  "freight": 32, //opcjonalne
  "shipName": "Vins et alcools Chevalier", //opcjonalne
  "shipAddress": "59 rue de l'Abbaye", //opcjonalne
  "shipCity": "Reims", //opcjonalne
  "shipRegion": null, //opcjonalne
  "shipPostalCode": "51100", //opcjonalne
  "shipCountry": "France" //opcjonalne
}

Read Product
{
  "productId" : 2,
  "productName" : "Chai",
  "quantityPerUnit" : "kg",
  "unitPrice" : 2,
  "unitsInStock" : 20
}