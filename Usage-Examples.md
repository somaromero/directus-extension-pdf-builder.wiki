The PDF Builder for Directus offers flexible ways to generate customized PDFs using dynamic data from your Directus collections. Whether you need to generate reports, certificates, or any other PDF-based document, this extension seamlessly integrates into your workflow. Below, we’ll walk through some practical examples that demonstrate how to configure the operation to suit your needs.

By following these examples, you'll quickly understand how to unlock the full potential of the PDF Builder in your Directus flows.

# Simple Text
This example demonstrates how to generate a basic PDF containing simple text. It includes adding a title and body text with no formatting or layout customization. This is the most fundamental use case of pdfMake, perfect for understanding the basics of PDF creation.

## Flow Structure
For this example we will only need the `Trigger` and `PDF Builder Operation` nodes. The `Trigger` node is executed when the button added in the `demo` collection is pressed.

![image](https://github.com/user-attachments/assets/13e9986f-7bad-4c20-b71e-015c257cb23a)

## Use the Operations
In the Directus Data Studio, open the Flows section in Settings. Create a new flow with a manual trigger. Select the collection(s) to include this button on. Add a new step (operation) by clicking the tick/plus on the card, then choose `PDF Builder Operation` from the list. In the Template field, you can enter the **JSON Template** that you can find in the **Complete Code** section.
![image](https://github.com/user-attachments/assets/8438e698-65fb-47fa-8b7c-fdaa57648222)

## Expected Result
![image](https://github.com/user-attachments/assets/62d2cd24-e0be-406a-a695-8e0a86f2c8bc)

## Summary
## Complete Code
`JSON Template`
```json
{
    "content": [
        "Hello world!",
        "This is a simple example"
    ]
}
```

# Text Styling
This example focuses on applying various text styles such as bold, italics, underline, and changing font sizes. You can use these features to emphasize specific parts of your text or adjust the readability of your document.

# Multicolumn Layout
Learn how to create a multi-column layout where text is arranged in multiple side-by-side columns. This is useful for creating newsletters, reports, or documents where content needs to be displayed in sections.

# Tables
Tables are essential for structuring data in rows and columns. This example demonstrates how to create tables, customize their borders, and format headers and cells for a clean presentation of data like pricing tables or user lists.

# Headers and Footers
Add headers and footers to your PDF, which can include page numbers, document titles, or logos that appear on every page. This example covers how to configure headers and footers for consistency across multi-page PDFs.

# Lists (Ordered and Unordered)
This example demonstrates how to format items in a clear, hierarchical manner, perfect for creating to-do lists, outlines, or agenda documents.

# Interactive Elements (Links)
This example shows how to add clickable links within the PDF, either to external websites or to specific sections within the document itself. This is useful for creating interactive PDFs with references or navigational links.

# Watermarks
Add a watermark to your PDF, either as an image or text that appears behind the main content. This is commonly used for branding purposes or to indicate document status (e.g., "DRAFT" or "CONFIDENTIAL").

# QR code
This example shows how to generate and embed a QR code into your PDF. QR codes are useful for providing a scannable link to a website, document, or other resources directly from the PDF.

# Styles
This example focuses on applying different styles across the PDF, using styles allows you to ensure consistency across various sections of the document, making it easier to manage complex layouts and multiple text elements. You can define global styles for headings, body text, or custom sections for a more professional appearance.

## Custom Fonts
## Images
## Background
## Dynamic Content