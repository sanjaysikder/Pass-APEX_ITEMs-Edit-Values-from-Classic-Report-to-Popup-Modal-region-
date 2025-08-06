# Oracle APEX: Pass APEX_ITEMs Values from Classic Report to popup / Modal region
This guide demonstrates how to pass values from a classic report to another page using APEX items and JavaScript.
## Prerequisites
- Oracle APEX 19.1 or higher
- Classic report region with editable fields
- Target page with items to receive the values
## IMPLEMENTATION STEPS
### Step 1: Configure Classic Report Query and give it a static ID
Modify your classic report query to include APEX items and buttons:
```sql
SELECT
a.PID,
a.PID_TRANSACTION,
a.PID_PRODUCT,
APEX_ITEM.DISPLAY_AND_SAVE(1, A.PID_TRANSACTION) TRANSACTION_ID,
APEX_ITEM.TEXT(2, a.UNIT_PRICE, 2) AS UNIT_PRICE,
APEX_ITEM.DISPLAY_AND_SAVE(3, b.OBJECT_NAME) PRODUCT_NAME,
'<button class="btn-pass" type="button">Set Value Modal Region</button>' AS button,
a.QUANTITY,
a.DISCOUNT_PCT,
a.VAT_PCT,
a.AMOUNT_TOBE_PAY,
a.TOTAL_DISCOUNT,
a.LINE_TOTAL,
a.TOTAL_VAT
FROM
TRD_TRANSACTION_DETAIL a
JOIN
TRD_PRODUCT_INFO b ON a.PID_PRODUCT = b.PID
WHERE
a.PID_TRANSACTION = NVL(:P5_TRANSACTION_ID, a.PID_TRANSACTION)

```


## Step 2: JavaScript Code
### Add this JavaScript to the page's Function and Global Variable Declaration section:

//apex_iten Edited Value set aModal region


```JavaScript

document.querySelector('#my_report').addEventListener('click', function(e) {
  if (e.target && e.target.classList.contains('btn-pass')) {
    var row = e.target.closest('tr');

    var transID = row.querySelector('input[name="f01"]');
    var unitPrice = row.querySelector('input[name="f02"]');
    var prodctName = row.querySelector('input[name="f03"]');

    var tranID = transID ? transID.value : '';
    var uPrice = unitPrice ? unitPrice.value : '';
    var itemName = prodctName ? prodctName.value : '';

    // Set the value to a page item
    // Replace with your actual page 
     $s("P2_PID_TRANSACTION", tranID);
     $s("P2_UNIT_PRICE", uPrice);
     $s("P2_PRODUCT", itemName);

    // Show the Inline Dialog
    apex.theme.openRegion("MYMODAL");
      //  $('#MYMODAL').dialog({ width: 1800, height: 1600 });
        $('#MYMODAL').dialog({width: 'auto',height: 'auto',modal: true,resizable: false});
  }
});

```
## Step 3: Modal Region Static ID
 ### Assign the static ID (#MYMODAL) to the Popup Region 
  //(#MYMODAL) 

### Key Components:

- Assign the static ID (#my_report) to the Classic Report.
- Configure the APEX_ITEM
- Identifies clicked button by class (btn-pass)
- Extracts values from APEX items (f01, f02, f03)
- Assign the static ID (#MYMODAL) to the Modal Region.
- Open Popup Region with the values

## Thank You
## Sanjay Sikder
