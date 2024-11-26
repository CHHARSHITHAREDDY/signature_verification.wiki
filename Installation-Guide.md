# Installation Guide

### **Cloning the Repository**
To get started, first clone the repository to your local machine:
```bash
git clone https://github.com/CHHARSHITHAREDDY/signature_verification.git
cd signature_verification
```

### **Setting Up a Virtual Environment**
It is recommended to set up a virtual environment to manage the project dependencies:
1. **Create a virtual environment**:
   ```bash
   python -m venv env
   ```

2. **Activate the virtual environment**:
   - For **Windows**:
     ```bash
     env\Scripts\activate
     ```
   - For **Linux/MacOS**:
     ```bash
     source env/bin/activate
     ```

### **Installing Dependencies**
Once your virtual environment is activated, install the required dependencies using `pip`:
```bash
pip install -r requirements.txt
```

### **Running the Application**
After setting up the environment and installing dependencies, you can run the Django application:
```bash
python manage.py runserver
```

This will start the Django development server, and you can access the application in your web browser at:
```
http://127.0.0.1:8000
```

### **Testing the Application**
- Open a web browser and go to the URL mentioned above.
- The application should load, allowing you to interact with the Signature Verification System.

---
