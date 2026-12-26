# Arapai Tutor

**An offline mathematics and science tutor for secondary schools.** It runs on an ordinary Windows laptop and needs no internet once it is installed. It is free.

The project is named after Arapai, a community in Soroti District, Uganda.

## Install

1. Download `ArapaiTutor-Setup.exe` from the [latest release](../../releases/latest).
2. Open it and follow the steps. You do not need an administrator password.
3. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**. It appears because the file is not signed.

To install on a computer without internet, copy the same file to a USB stick.

You need 64-bit Windows 10 or 11 and about 1 GB of free disk space. The download is 743 MB. It was tested on Windows 11.

## What it does

| Part | What the student gets |
|---|---|
| **Lessons** | Linear equations, quadratic equations and electric circuits: 14 topics with 210 practice questions. Each topic has four quick questions, a checked explanation, worked examples, then practice that gets harder or easier. |
| **CBC-Learn** | 80 short scenario questions in eight science and technical topics, answered in the student's own words |
| **Chat** | Ask a question and choose one of four levels of explanation |
| **Your documents** | Add PDF notes and the chat can use their pages. The passage it read is shown under the answer. |

Rules mark every answer in the lessons, and the explanations were written and checked in advance. The light model is not used there, and a stronger one only puts them in its own words when asked.

**Check what the chat tells you.** Small language models make mistakes, and the light model makes many. Scenario answers are marked by matching words, so treat those marks as hints, not grades.

## Models

TinyLlama, the light model, is inside the installer. On a 2017 laptop (Intel i5-8350U, no separate graphics card), a 150-token explanation took 7 seconds with it.

To add a stronger model without internet, copy its `.gguf` file to a USB stick. Then open **This computer and its models** in the sidebar and give the address of the file. Each model has its own licence.

## Your data

Results, added documents and added models stay on the computer, in `%LOCALAPPDATA%\ArapaiTutor`. They are kept when the tutor is updated or removed.

## For university and other students

[Arapai Studies](https://github.com/JosephWalusimbi-eng/Arapai-Studies-Releases) is a separate free app for Windows and Android. It turns your own lecture notes into lessons, a study plan and quizzes.

[Privacy policy](PRIVACY_POLICY.md) · [Open-source licences](licences.txt) · Contact: arapaigroup@gmail.com
