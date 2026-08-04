# 🔐 PassPulse – Password Strength Analyzer

PassPulse is a modern, interactive password strength analyzer built using **HTML, CSS, and JavaScript**. It provides real-time feedback on password security by evaluating password complexity, entropy, common attack patterns, and password reuse simulation.

The application uses a lock-pin visualization, strength meter, and smart password suggestions to help users create stronger passwords while demonstrating secure password practices.

---

## 📸 Preview

> Add a screenshot here after uploading your project.

Example:

![PassPulse Screenshot](images/preview.png)

---

# ✨ Features

### 🔒 Real-Time Password Analysis

- Instant password strength evaluation
- Dynamic strength meter
- Estimated entropy (bits)
- Strength categories
  - Weak
  - Fair
  - Strong
  - Very Strong

---

### 🧩 Password Criteria Detection

PassPulse checks whether the password contains:

- ✅ Minimum 12 characters
- ✅ Lowercase letters
- ✅ Uppercase letters
- ✅ Numbers
- ✅ Symbols
- ✅ Unique password patterns

---

### 🚨 Weak Password Detection

Detects several common password weaknesses including:

- Common leaked passwords
- Sequential characters
  - abc
  - 123
- Keyboard walk patterns
  - qwerty
  - asdf
- Repeated characters
  - aaa
  - 111

---

### 📊 Entropy Estimation

Provides an estimated password entropy based on:

- Character pool size
- Password length
- Character diversity

This gives users a rough indication of password resistance against brute-force attacks.

---

### 🔑 Strong Password Suggestions

Generates secure alternatives by:

- Adding uppercase letters
- Adding numbers
- Adding special characters
- Increasing password length

Also creates random passphrase-based passwords for improved memorability.

Example:

```
harbor-quartz@72
ember-cobalt#45
```

---

### 🔄 Password Reuse Simulation

Simulates a password history system.

Features include:

- Mark current password as used
- Detect password reuse
- Session-based password history

> In real-world applications this would be implemented using hashed passwords stored securely on the server.

---

### 🎨 Modern User Interface

- Dark theme
- Responsive layout
- IBM Plex Fonts
- Animated lock pin visualization
- Interactive checklist
- Smooth transitions

---

# 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript

No external frameworks were used.

---

# 📁 Project Structure

```
PassPulse/
│
├── index.html
├── README.md
└── images/
    └── preview.png
```

---

# 🚀 Getting Started

## Clone the repository

```bash
git clone https://github.com/your-username/PassPulse.git
```

---

## Navigate into the project

```bash
cd PassPulse
```

---

## Run

Simply open:

```
index.html
```

in your preferred browser.

No installation or dependencies are required.

---

# 🧠 How It Works

The analyzer evaluates passwords using several security checks:

- Password length
- Character variety
- Entropy estimation
- Common password database
- Sequential character detection
- Keyboard pattern detection
- Character repetition detection

Based on these checks, it calculates a score and assigns an overall strength rating.

---

# 📷 UI Components

- Password input field
- Show / Hide password
- Lock pin visualization
- Strength meter
- Entropy indicator
- Security checklist
- Password improvement suggestions
- Password reuse history

---

# 📌 Future Improvements

- Password breach API integration (Have I Been Pwned)
- SHA-256 password hashing
- Password generator customization
- Copy-to-clipboard button
- Light mode
- Export password report
- Local storage support
- Password dictionary attack simulation

---

# 🎯 Learning Outcomes

This project helped explore concepts including:

- Password security principles
- Entropy calculation
- DOM manipulation
- JavaScript event handling
- Responsive UI design
- Dynamic visualization
- Secure password best practices

---

# 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# ⭐ Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.

---

# 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

---

> Build secure passwords. Stay protected. 🔐
