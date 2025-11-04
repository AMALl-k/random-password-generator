# random-password-generator
#RANDOM PASSWORD GENERATOR

# collect user preferences
# - length
# - should contain uppercase
# - should contain special 
# - should contain digits

# get all available character
# randomly pick character up to the length
# ensure we have at least one of each character type
# ensure length is valid

import random
import string

def generate_password():
    length = int(input("Enter the desired password length: ").strip())
    include_uppercase = input("Include uppercase letters? (yes/no): ").strip().lower()
    include_special = input("Include special characters? (yes/no): ").strip().lower()
    include_digits = input("Include digits? (yes/no) ").strip().lower()
    
    if length < 4:
        print("Password length must be at least 4 characters.")
        return
    
    lower = string.ascii_lowercase
    uppercase = string.ascii_uppercase if include_uppercase == "yes" else ""
    special = string.punctuation if include_special == "yes" else ""
    digits = string.digits if include_digits == "yes" else ""
    all_characters = lower + uppercase + special + digits

    required_characters = []
    if include_uppercase == "yes":
        required_characters.append(random.choice(uppercase))
    if include_special == "yes":
        required_characters.append(random.choice(special))
    if include_digits == "yes":
        required_characters.append(random.choice(digits))

    remaining_length = length - len(required_characters)
    password = required_characters        
    
    for _ in range(remaining_length):
        character = random.choice(all_characters)
        password.append(character)

    random.shuffle(password)  

    str_password = "".join(password)
    return str_password  
     
     
password = generate_password()
print(password)



# 🔐 Random Password Generator

A simple and interactive **Python-based Random Password Generator** that creates strong passwords based on user preferences.  
The program allows you to choose the password length and whether to include uppercase letters, digits, and special characters.

---

## 🚀 Features
- User-defined password length  
- Option to include:
  - ✅ Uppercase letters  
  - ✅ Digits  
  - ✅ Special characters  
- Ensures at least one character from each selected type  
- Randomized and secure password output  

---

## 🛠️ Requirements
- Python **3.x**
- Uses only built-in libraries (`random` and `string`)

---

## 📚 Libraries Used

| Library | Type | Purpose |
|----------|------|----------|
| `random` | Built-in | Used to select and shuffle random characters for password generation |
| `string` | Built-in | Provides predefined character sets (`ascii_lowercase`, `ascii_uppercase`, `digits`, `punctuation`) |

---

## 🧩 Functions Used

### **`generate_password()`**
This is the main function that:
1. Takes user inputs for:
   - Password length  
   - Whether to include uppercase letters, digits, and special characters  
2. Builds a character pool based on these preferences  
3. Ensures at least one character of each selected type  
4. Randomly selects the remaining characters to meet the desired length  
5. Shuffles the password for added randomness  
6. Returns the final password string  

---

## 🧠 Key Steps in Code

| Step | Description |
|------|--------------|
| `length = int(input(...))` | Collects password length |
| `string.ascii_lowercase`, `string.ascii_uppercase`, `string.digits`, `string.punctuation` | Character sets used |
| `random.choice()` | Randomly picks characters |
| `random.shuffle()` | Shuffles final password characters for randomness |
| `"".join(password)` | Converts the list of characters into a single string |

---

## ▶️ How to Run

1. **Save the file** as `password_generator.py`
2. **Open a terminal** in the project folder
3. Run the program:
   ```bash
   python password_generator.py

