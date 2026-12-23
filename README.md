# 🔐 Password Leak Checker

![MIT License](https://img.shields.io/badge/License-MIT-green.svg)
![Made in India](https://img.shields.io/badge/Made%20in-India-orange.svg)
![Blue Team](https://img.shields.io/badge/Blue%20Team-SOC-blue.svg)

Check if your password has appeared in known data breaches — **without ever sending your password anywhere.**

A privacy-first, blue-team security tool that helps anyone find out whether their password has been exposed in a breach, understand how strong it is, and generate a safer replacement.

## 🚀 Live Tool

👉 **Try it here:** https://muse.ai/s/password-leak-checker-xyxn6xmdxibxnxdrw/SaEFTdlWs_9Q5QlJyPIXqahbDZ3oGRpvWNCMG6FnhvY

## 🔍 How It Works

This tool uses the **k-anonymity** model of the [Have I Been Pwned](https://haveibeenpwned.com/Passwords) Pwned Passwords database:

1. Your password is hashed (SHA-1) **locally, on your own device**.
2. Only the **first 5 characters** of that hash are sent to the database — never the password itself, and never the full hash.
3. The database returns every breached hash that starts with those 5 characters.
4. The final match happens **in your browser**, so nobody — not even the database — learns which password you checked.

Your real password never leaves your device.

## ✨ Features

- **Breach check** against billions of passwords exposed in known data breaches
- **Privacy by design** — k-anonymity hashing means your password is never transmitted
- **Password strength meter** with an estimated crack time
- **Strong password & passphrase generator** for creating safer credentials
- **Clear, simple-English guidance** on what to do if your password has leaked
- **No sign-up, no tracking of checked passwords** — just open it and check

## 💡 Why I Built This

Password reuse is one of the most common reasons ordinary people get hacked. A password leaked from one small website is tried against email, banking, and social media accounts — a technique called credential stuffing.

Most people have no easy, trustworthy way to check whether their password is already in a breach database, and many are rightly afraid to type their password into a random website. I built this tool to solve both problems: a checker that is simple enough for anyone to use, and private by design, so checking your password never puts it at risk.

This project is part of my blue-team / SOC journey — building practical, defensive tools that help people protect themselves before an attacker strikes.

## 🛠️ Tech Used

- **HTML, CSS & JavaScript** — fast, lightweight, runs entirely in the browser
- **SHA-1 hashing (client-side)** — your password is hashed on your device
- **Have I Been Pwned Pwned Passwords API** — breach database, queried using k-anonymity
- **Responsive design** — works on mobile and desktop

## 👤 Author

**Ayush Kumar Verma** — Bhilai, India 🇮🇳

Cybersecurity practitioner since 2022, focused on blue-team defence and SOC operations. Creator of **RakshaSOC**.

- 🔗 LinkedIn: https://www.linkedin.com/in/ayush-verma-a598a629b

## 📄 License

This project is released under the **MIT License** — free to use, share, and build upon.

---

⭐ If this tool helped you secure an account, consider starring the repository!
