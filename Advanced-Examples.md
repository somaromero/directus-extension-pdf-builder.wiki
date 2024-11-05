# Dynamic Table
This example demonstrates how to create a dynamic table in `pdfMake`, where rows are auto-generated from a data set without manually defining each one. By specifying only the column format and structure, data is organized dynamically, enabling efficient management of tables of any size.

## Flow Structure
For this example we will need the `Trigger`, `Script Operation` and `PDF Builder Operation` nodes.
* The `Trigger` node is executed when the button added in the `demo` collection is pressed.
* The `Script Operation` node is responsible for setting up the table structure and efficiently generating each row through a for loop, dynamically populating the table with data.
* The `PDF Builder Operation` node generates the PDF based on the structure defined in the template field and its additional configurations.

![Flow](https://github.com/user-attachments/assets/c5692440-0256-42f1-b46f-f6e0c54f9813)

## Use the Operations
In Directus Data Studio, go to the Flows section under Settings. Create a new flow with a manual trigger and select the collection(s) where you want to include this button. Next, add a Script operation and insert the Order Script code. Finally, add the PDF Builder Operation and, in the Template field, enter the JSON template found in the Complete Code section.

## Expected Result
![PDF Generated](https://github.com/user-attachments/assets/4dd64f17-b1e9-4fe9-a56d-fa56e247a83e)

## Complete Code
`Order Script`
```javascript
module.exports = async function(data) {
    const orderItems = [
        { concept: 'Apple', unit_price: 4, qty: 2 },
        { concept: 'Kiwi', unit_price: 8, qty: 5 },
        { concept: 'Orange', unit_price: 3, qty: 10 },
    ];
    
    const products = orderItems.map((product) => [product.concept, product.qty, product.unit_price, product.qty * product.unit_price]);
    
    const productList = {
      table: {
        headerRows: 1,
        widths: ['*', 'auto', 'auto', 'auto'],
        body: [
          [
          	{ 'text':'Concept', 'style': 'tableHeader' },
          	{ 'text':'Qty', 'style': 'tableHeader' },
           	{ 'text':'Unit Price', 'style': 'tableHeader' },
           	{ 'text':'Total', 'style': 'tableHeader' }
          ],
          ...products
        ],
      },
    }
    
	return {
    	productList: productList
    };
}
```

`JSON Template`
```json
{
    "content": [
        {
            "text": "Products",
            "style": "header"
        },
        "{{$last.productList}}"
    ],
    "styles": {
        "header": {
            "fontSize": 18,
            "bold": true,
            "margin": [
                0,
                0,
                0,
                20
            ]
        },
        "tableHeader": {
            "bold": true,
            "fontSize": 13,
            "fillColor": "black",
            "color": "white"
        }
    }
}
```