To scan barcodes and bring them into the database, click Scan from the User Panel. This brings up a page asking some information about where you're scanning.

At the Campus Store, we have product organized into fixtures, shelves, and boxes. A box contains product, a shelf contains boxes, and a fixture contains shelves.

![Screen Shot 2022-05-11 at 2 19 32 PM](https://user-images.githubusercontent.com/12901306/167940639-5a6539d7-ded1-4cdf-b0bc-12daa46eaa9e.png)

Each fixture, shelf, and box is assigned a number. The first part of the scanning page asks for this information, as well as your store number and department.

![Screen Shot 2022-05-11 at 2 20 42 PM](https://user-images.githubusercontent.com/12901306/167940813-0d12dcf4-3978-455a-a438-c46bb5678389.png)

Fill in and submit this information to move to the main scanning page:

![Screen Shot 2022-05-11 at 2 21 54 PM](https://user-images.githubusercontent.com/12901306/167940996-124a4e12-f021-4157-ad7f-54753dc44e3e.png)

Note that the current fixture, box, and shelf is displayed at the top. **If this doesn't match the actual one you're scanning now, you've got a problem.** See [Removing scanned data] to remove anything you've accidentally added to the wrong unit.

The text field should be automatically selected, and this is where you can enter a barcode. As long as this selected and the scanner is set up properly, you can fill this in by scanning an item's tag.

After scanning an item, a green box will come up with that item's details. This box will then fade to grey.

![Screen Shot 2022-05-11 at 2 38 05 PM](https://user-images.githubusercontent.com/12901306/167943491-1fc5c9fa-64a4-41c5-b9b4-3364906d0ca2.png)

Once you're done scanning, click Done Scanning to confirm, or Mark Fixture Complete (see the Buttons section below).

After that, you have the option to [export results](https://github.com/accellarando/mbsbooks-inventory/wiki/Printing) or continue scanning again. You can also click the button at the bottom to return to the User Panel or log out.

![Screen Shot 2022-05-11 at 2 41 43 PM](https://user-images.githubusercontent.com/12901306/167944079-01f668b8-968e-4a26-bd81-893d4bbbd5ab.png)



## Buttons

### Clear
This button appears when text has been entered in the main scanning text field. This field occasionally disables, to prevent double scans while data is processing. If this happens and it doesn't re-enable, click the Clear button to reset it manually.

### New Fixture/Shelf/Box
These buttons update the fixture, shelf, or box that you're currently scanning. Note that it only changes one of the values, not the entire identifier. (So if you change the Fixture, it will not prompt you to change the shelf or box.)

Note that previous items from that scanning session will still show up, even if they're in different units than the one you're currently scanning. These are still associated with their respective fixtures, it just doesn't show up on this screen. The Quantity in the dialog box that appears after a scan contains the number in this unit, while the total is shown below.

### Done scanning
This gives you the chance to review your scanned data before permanently submitting it to the database.

![Screen Shot 2022-05-11 at 2 32 12 PM](https://user-images.githubusercontent.com/12901306/167942566-9bfca9f4-70ce-4cf1-8a60-a7a8e24bb059.png)

### Mark Fixture Complete
Once you've done everything in a fixture, you can mark it complete and add some comments. If someone tries scanning items in this fixture again, it will let them know that it's been completed, and show them your comments. They can then choose to append new items to the fixture, or clear the fixture and start fresh.

![Screen Shot 2022-05-11 at 2 40 11 PM](https://user-images.githubusercontent.com/12901306/167943862-b5cd7e66-c633-4d3b-9707-3ccc9a0e086f.png) 
![Screen Shot 2022-05-11 at 2 42 09 PM](https://user-images.githubusercontent.com/12901306/167944141-0bfc9a45-a887-4193-a002-80ecebae2f0d.png)


### Remove
This lets you remove one of the items, ie decrement the quantity.

### Update quantity
This allows you to manually enter how much of a product is in the unit, rather than scanning each individual item. To remove all of an item, hit Update Quantity and set it to 0.

### Report incorrect data
This pulls up a form allowing you to email your manager about wrong information in our ARC database (for example, a mismatched description or wrong price). 

![Screen Shot 2022-05-11 at 2 35 48 PM](https://user-images.githubusercontent.com/12901306/167943108-08c8da6a-7df0-4a10-9d8b-e812b53a830b.png)

### Reset fixture/shelf/box
Remove all product from the selected fixture/shelf/box. Use with caution, but it will ask you to confirm:

![Screen Shot 2022-05-11 at 2 37 04 PM](https://user-images.githubusercontent.com/12901306/167943331-8a59590a-b11c-4572-aadf-3057b103f5fe.png)


## Errors
A few errors can happen while you're scanning tags; most of these errors happen due to an invalid scan, and can be easily fixed by just scanning the tag again.

### Invalid barcode length
![Screen Shot 2022-05-11 at 2 26 12 PM](https://user-images.githubusercontent.com/12901306/167941680-8347e77d-9a4d-4889-b842-7ae7142b3893.png)

If you see this error, the scan was probably bad. Just try again in the provided text box, or type it in and press Enter.

### SKU not found in database
![Screen Shot 2022-05-11 at 2 44 40 PM](https://user-images.githubusercontent.com/12901306/167944532-9a15e346-4496-4e54-ae4b-52062785ee54.png)

This means that either there was a bad scan (try again), or the SKU is not in our database. Validation files are imported daily from ARC, so this probably means the product needs to be added to ARC. Click Report Invalid SKU to send a manager an email about it.
