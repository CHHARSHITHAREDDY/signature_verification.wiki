# Usage Instructions

### **Step-by-Step Guide to Using the Signature Verification System**

1. **Access the Web Interface**
   - Open your web browser and navigate to the following URL:
     ```
     http://127.0.0.1:8000
     ```
   - This will load the homepage of the Signature Verification System.

2. **User Registration (Optional)**
   - If the application requires user registration, click on the **Sign Up** button to create an account.
   - Fill in the necessary details, including your username, email, and password.
   - After registration, log in using your credentials.

3. **Login to the System**
   - Click the **Login** button if you already have an account.
   - Enter your registered username and password to log in.

4. **Upload Signature**
   - On the main page, click on the **Upload Signature** button to upload a signature image.
   - Select the file from your local system (supported formats: JPG, PNG).
   - **Specify the source** of the signature (e.g., Bank Document, Government Document, etc.) in the provided text box.

5. **Submit the Image**
   - Once the image is uploaded and the source is specified, click the **Submit** button.
   - The system will process the image and pass it through the deep learning models (BiRNN and CNN).

6. **View Prediction Results**
   - After processing, the results will be displayed on the same page.
   - The prediction will show whether the signature is **Real** or **Forged** based on the analysis from both models.
   - The **accuracy percentage** of each model’s prediction will also be displayed in the result table.
   - A sample results table will look like this:

   | Signature Image        | Prediction (Real/Forge) | BiRNN Accuracy (%) | CNN Accuracy (%) |
   |------------------------|-------------------------|--------------------|------------------|
   | ![Signature Image](img.jpg) | Real                    | 95%                | 92%              |

7. **Interpret the Results**
   - **Real** means the signature has been verified as genuine by the system.
   - **Forge** means the signature has been detected as a forgery.
   - The accuracy percentage indicates how confident the system is in its prediction for both models.


8. **Repeat the Process**
   - To verify more signatures, repeat the process by uploading new signature images and following the same steps.

---

### **Troubleshooting**
- **If the system is not loading:**
  - Ensure that the Django server is running (`python manage.py runserver`).
  - Check the console for any error messages and resolve them.
  
- **If you face issues with uploading images:**
  - Ensure that the file format is supported (JPG, PNG).
  - Check the file size—large images might need to be resized before uploading.

---

### **Advanced Options**
- **Multiple Signatures:** If the system allows batch processing, you can upload multiple signatures at once for verification.
- **Model Performance:** You can also view detailed information on model performance, including accuracy, loss, and more if you enable model evaluation in the backend.

---
