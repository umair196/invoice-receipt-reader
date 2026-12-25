# Invoice and Receipt Reader

Reads pictures of invoices, puts the details in an Excel file and lists the invoices a person should check.

![Sample invoices](sample_invoices.png)

## The problem

Many offices type invoice details into Excel by hand. This is slow, and wrong totals are easy to miss.

## What it does

1. Reads the text from each picture with Tesseract OCR
2. Finds the company, invoice number, date, subtotal, tax and total
3. Understands three invoice styles with different words and date formats
4. Checks that nothing is missing and that subtotal + tax = total
5. Sends any invoice that fails a check to a person, instead of guessing
6. Saves the approved invoices, the ones to check and the test score in Excel

## Result

Tested on 30 made-up invoices. Some were turned or blurred, and two had a wrong printed total on purpose.

| Check | Result |
|---|---|
| Passed the checks | 25 |
| Sent to a person | 5 (3 too blurred, 2 with a wrong total) |
| Approved invoices that were completely correct | 25 of 25 |
| Wrong supplier totals found | 2 of 2 |

## How to run it

1. Open [Google Colab](https://colab.research.google.com)
2. Choose **File > Upload notebook** and select `Invoice_Receipt_Reader.ipynb`
3. Choose **Runtime > Run all**

No API key is needed. The notebook makes its own sample invoices.

## Tools

Python, Tesseract OCR, Pillow, pandas and regular expressions

## Limits

- The invoices are made up and clearly printed. Real photos are harder, so the score will be lower with them.
- It knows only three invoice styles and one kind of invoice number.
- The maths check finds wrong amounts, but not a wrongly read company name or invoice number.
- It doesn't read handwriting.
