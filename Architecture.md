# Architecture

### **System Workflow**
1. **User Interaction:**
   - The user uploads a signature image via the web interface.
   - The user specifies the source of the signature (e.g., **Bank Document**, **Government Document**, etc.).

2. **Preprocessing:**
   - The uploaded signature image is preprocessed for normalization:
     - **Resizing** to a fixed size.
     - **Grayscale conversion** for uniformity.
     - **Noise reduction** for better accuracy.
   
3. **Model Processing:**
   - The preprocessed image is passed to two deep learning models:
     - **Bidirectional RNN (BiRNN):** Analyzes the temporal features and sequences in the signature (e.g., speed, direction).
     - **Convolutional Neural Network (CNN):** Detects spatial features in the signature (e.g., stroke patterns, curves).

4. **Prediction:**
   - The outputs from both models are combined to predict:
     - The **accuracy** percentage for each model's prediction.
     - The **label** of the signature as either **Real** or **Forged**.

5. **Result Display:**
   - The prediction results (accuracy percentage and label) are displayed in the form of a table.
   - A **detailed report** is generated for the user, displaying model outputs and other relevant information.


### **Deep Learning Models**
- **Bidirectional RNN (BiRNN):**
  - The BiRNN is designed to process sequential information, such as the order in which the signature strokes are made.
  - It takes into account both past and future context, making it effective for recognizing complex temporal patterns in signatures.

- **Convolutional Neural Network (CNN):**
  - The CNN focuses on extracting spatial features, such as the shape, size, and direction of the strokes in the signature.
  - This helps identify important structural details that contribute to distinguishing between real and forged signatures.

### **Web Interface**
- Built using **Django**, the web interface allows users to interact with the system, upload signature images, and view the prediction results.
- The interface is designed to be user-friendly and efficient, ensuring smooth interaction for non-technical users.

---
