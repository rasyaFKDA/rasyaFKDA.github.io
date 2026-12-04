# rasyaFKDA.github.io
# Password Checker
### A Mathematical Approach to Password Strength Analysis

**Password Checker** is a browser-based password security analysis tool developed as an exploration of Discrete Mathematics, Combinatorics, Information Theory, and basic cybersecurity principles.

The project aims to demonstrate how mathematical concepts can be applied to evaluate password strength, estimate resistance against brute-force attacks, and understand the relationship between password complexity and computational security.

Rather than simply categorizing passwords based on their length or the presence of special characters, this application provides a more mathematical perspective by examining character diversity, search space size, entropy, and estimated cracking time.

The application also includes an interactive brute-force simulation, allowing users to observe how password search spaces work and how quickly different combinations can become computationally impractical to enumerate.

All calculations are performed locally within the user's browser, ensuring that passwords entered into the application are not transmitted to an external server.

---

## Overview

Password security is fundamentally connected to the number of possible combinations an attacker must explore to discover a password.

A password containing only lowercase letters has a significantly smaller search space than one containing lowercase letters, uppercase letters, numbers, and symbols.

This project illustrates that relationship through mathematical models and interactive visualizations.

By combining theoretical calculations with practical demonstrations, Password Checker provides an educational environment for understanding:

- Password complexity and character diversity.
- Combinatorial search spaces.
- Shannon-style information entropy.
- Brute-force attack resistance.
- Mathematical estimation of password cracking time.
- The limitations of traditional substitution ciphers.
- The relationship between theoretical security and practical computational performance.

The primary objective is not to function as a professional password auditing service, but to provide an interactive demonstration of the mathematical principles behind password security.

---

## Key Features

### 1. Password Strength Analysis

The application evaluates a password based on several mathematical and structural characteristics.

The analysis includes:

- **Password Length:** Measures the total number of characters.
- **Character Composition:** Identifies which character categories are present, including lowercase letters, uppercase letters, numerical digits, and special symbols.
- **Character Pool Size:** Determines the effective character set available for generating possible combinations.
- **Search Space:** Calculates the total number of possible password combinations.
- **Entropy:** Estimates the theoretical uncertainty associated with the password.
- **Security Score:** Converts the effective entropy estimate into a normalized score ranging from 0 to 100.

The application supports password inputs containing up to 16 characters.

### 2. Mathematical Entropy Calculation

Password entropy represents the uncertainty involved in guessing a password.

A larger search space generally indicates a greater number of possible combinations and, consequently, a higher theoretical resistance to exhaustive guessing.

The application calculates theoretical entropy using:

H = log₂(|K|)

Where:

- H represents password entropy in bits.
- |K| represents the total number of possible combinations.

For a password of length L and an available character pool of size R, the theoretical search space is:

|K| = Rᴸ

Therefore:

H = L × log₂(R)

This model demonstrates how increasing password length and character diversity can substantially increase the number of possible combinations.

### 3. Brute-Force Attack Estimation

The application provides an estimated time required to discover a password through an exhaustive brute-force approach.

The estimation uses the following formula:

T = 2^(H−1) / v

Where:

- T represents the estimated average cracking time.
- H represents password entropy in bits.
- v represents the assumed number of guesses per second.

The calculation assumes that the password is equally likely to appear at any position within the search space.

The estimated cracking time is therefore a theoretical approximation rather than a prediction of actual attack performance.

### 4. Random Password Generator

The application includes a built-in random password generator.

Each generation produces a new password containing a combination of:

- Lowercase letters.
- Uppercase letters.
- Numerical digits.
- Special characters.

Generated passwords have a configurable length within the application's supported range of 4–16 characters.

Users can generate multiple passwords, copy the generated result, and immediately evaluate their security characteristics.

### 5. Real Brute-Force Simulation

One of the main interactive features is the brute-force simulation.

Unlike a purely theoretical demonstration, this feature performs an actual sequential enumeration of candidate strings for a limited period of approximately two seconds.

If the password is not discovered during the simulation, the application calculates its exact position in the theoretical search space using a base-R representation.

The application then estimates the time required to reach that position based on the measured computational performance of the user's device.

This feature demonstrates the difference between performing a limited practical simulation and estimating the computational effort required to exhaust a much larger search space.

### 6. Cryptographic Search Space Comparison

The application also provides a comparison between password search spaces and classical substitution ciphers.

The comparison includes:

- **Shift Cipher:** A simple substitution cipher with 26 possible keys.
- **Affine Cipher:** A substitution cipher with 312 valid key combinations under the assumptions used in this project.

These examples demonstrate how relatively small key spaces can be exhaustively explored, highlighting why modern cryptographic systems require substantially larger security spaces.

### 7. Password Testing History

The application includes a temporary testing history that records recently analyzed passwords within the current browser session.

Users can review previous analyses and clear the history whenever necessary.

The history is maintained in page memory and is not persisted after the page is reloaded.

---

## Mathematical Foundations

This project applies several concepts from Discrete Mathematics and Combinatorics.

The mathematical models used throughout the application include:

**1. Addition Principle**

The character pool is determined by adding the sizes of the character categories present in the password.

R = Σ |Cᵢ|

Where each Cᵢ represents a distinct character category.

Because the character categories are treated as mutually exclusive, their sizes can be added directly without requiring the inclusion-exclusion principle.

**2. Multiplication Principle**

Each character position can independently contain one of R possible characters.

For a password containing L characters:

|K| = Rᴸ

**3. Information Entropy**

The logarithm base two is used to express the search space in bits.

H = log₂(|K|)

**4. Average Brute-Force Search Time**

Assuming an exhaustive search and uniformly distributed password positions:

T = 2^(H−1) / v

**5. Password Position Calculation**

The application uses a positional representation to determine the exact location of a password within a sequential search space.

N = 1 + Σ dᵢ × R^(L−i)

Where dᵢ represents the index of the character at position i within the selected character ordering.

These mathematical foundations provide the basis for the application's calculations and interactive demonstrations.

---

## Security Classification

The application converts its effective entropy estimate into a security score ranging from 0 to 100.

The classification system uses the following thresholds:

| Classification | Entropy |
|---|---:|
| Very Weak | Below 28 bits |
| Weak | Below 36 bits |
| Moderate | Below 60 bits |
| Strong | Below 80 bits |
| Very Strong | 80 bits or higher |

The normalized score is calculated using:

Score = min(100, H_effective / 80 × 100)

The effective entropy model also considers estimated penalties associated with common password patterns, including:

- Dictionary words.
- Keyboard patterns.
- Consecutive years.
- Repeated characters.
- Commonly used passwords.

These adjustments are intended to demonstrate why a password's apparent character complexity does not necessarily represent its actual resistance to guessing.

---

## Privacy and Data Handling

Privacy is an important consideration in the design of this application.

All password analysis and mathematical calculations are performed locally within the browser.

The application does not require users to create an account, sign in, or submit passwords to an external analysis server.

Important privacy characteristics include:

- Password inputs are processed locally.
- Passwords are not intentionally transmitted to an external server for analysis.
- Testing history is stored temporarily in page memory.
- Testing history is cleared when the page is reloaded.
- Random password generation is performed within the application.

**Important:** Users should always test with sample passwords rather than entering passwords currently used for personal accounts, banking services, or other sensitive platforms.

---

## Limitations and Assumptions

Although this application provides mathematical estimates and interactive demonstrations, its results should not be interpreted as definitive security assessments.

Several assumptions and limitations apply:

1. **Character Distribution:** The theoretical search space assumes that characters are selected from the available character pool.

2. **Password Predictability:** Effective entropy adjustments are simplified estimates. They cannot fully identify every predictable human password pattern.

3. **Attacker Performance:** Brute-force time estimates depend on an assumed or measured guessing rate. Actual performance varies considerably depending on hardware, software, hashing algorithms, and attack conditions.

4. **Hashing Algorithms:** The application does not simulate the computational cost of specific password hashing algorithms such as Argon2id, scrypt, bcrypt, or PBKDF2.

5. **Real-World Attacks:** Dictionary attacks, credential stuffing, leaked password databases, phishing, and other attack techniques are outside the scope of the current mathematical model.

6. **Simulation Constraints:** The practical brute-force demonstration is intentionally limited in duration and does not attempt to exhaust the entire theoretical search space.

7. **Educational Classification:** The security score is an educational approximation and should not be treated as an industry-standard password security rating.

These limitations are important because theoretical entropy alone cannot fully determine the security of a password in real-world environments.

---

## Project Purpose

Password Checker was developed as an academic project exploring the practical applications of Discrete Mathematics, particularly in the context of cybersecurity.

The project demonstrates how abstract mathematical principles can be transformed into an interactive application that communicates complex concepts through calculations, comparisons, and simulations.

It also serves as an opportunity to explore the relationship between mathematics, computational logic, information security, and user-oriented software development.

The project emphasizes the importance of understanding not only how password security is measured, but also the assumptions and limitations behind those measurements.

---

## Live Application

**Try the application here:**

[Password Checker — Live Website](https://rasyafkda.github.io/)

---

## Disclaimer

This project is intended for educational and demonstration purposes only.

It is not a professional password auditing platform, a penetration testing tool, or a guarantee of password security.

The mathematical estimates provided by the application are simplified models designed to illustrate password complexity, entropy, and brute-force search behavior.

Always use strong, unique passwords and a reputable password manager for actual account security.

---

*Developed as an exploration of Discrete Mathematics, Combinatorics, and Cybersecurity.*
