# Arapai Tutor

**An offline mathematics and science tutor for Uganda's Primary 6 to Senior 4.** It runs on an ordinary Windows laptop. The lessons need no internet once it is installed. It is free.

The project is named after Arapai, a community in Soroti District, Uganda.

## Install

1. Download `ArapaiTutor-Setup.exe` (74 MB) from the [latest release](../../releases/latest).
2. Open it and follow the steps. You do not need an administrator password.
3. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**. It appears because the file is not signed.

Setup looks at the computer and suggests a language model, or none. You can choose something else.

To install on a computer without internet, copy the same file to a USB stick. If you put a model file beside it (see below), Setup copies that too.

You need 64-bit Windows 10 or 11 and about 1 GB of free disk space, plus the size of the model if you want one. It was tested on Windows 11.

## What it does

| Part | What the learner gets |
|---|---|
| **Learn** | 158 lessons with 2,370 practice questions, by class, subject and term. Each lesson has four quick questions, an explanation, worked examples, then practice that gets harder or easier. |
| **Real-life tasks** | 19 stories to solve step by step, then explain in your own words. There are also 80 short written questions. |
| **Ask the tutor** | Ask in your own words. The app finds the lesson that fits and shows it at once. If there is a language model, it can explain the answer in other words. Your own PDF notes can be searched too. |
| **Results** | Progress for each learner by topic and syllabus outcome, a report to print and a table for Excel |
| **Update lessons** | Add a lesson pack from a file when a syllabus changes |
| **Guide** | What the app does, how to use it, and what it contains |

Mathematics covers Primary 6 to Senior 4. Physics, chemistry and biology cover Senior 1 to 4. The topics follow the order of the national syllabuses in our own words. The National Curriculum Development Centre has not reviewed or approved the app. Experiments, field work and other class activities are marked in the app as things to do with your class.

Rules mark every answer in the lessons, and the explanations were written in advance. A language model only puts them in other words when asked.

**No teacher has checked the lessons yet.** They were written with the help of an AI tool, and the number answers were worked out twice by computer. If you find a mistake, please write to arapaigroup@gmail.com.

**Check what the language model writes.** Small models make mistakes. The lesson stays above the answer, so you can compare. The short written questions are marked by matching words, so treat those marks as hints, not grades.

## Language model

A model is optional. All lessons, questions, tasks and results work without one.

| This computer | Suggested |
|---|---|
| 12 GB of memory or more | Gemma 4 E2B (3.1 GB file) |
| 8 GB of memory | Llama 3.2 3B (1.9 GB file) |
| Less memory, or little free disk space | No model: lessons only |

The app gets the model from huggingface.co after Setup, while you learn. If the connection breaks, it continues later. You can change the choice in the menu under **Language model**.

**Without internet:** download the file on another computer, keep the name shown here, and put it on a USB stick beside `ArapaiTutor-Setup.exe`.

- `llama-3.2-3b.gguf`: [get it here](https://huggingface.co/hugging-quants/Llama-3.2-3B-Instruct-Q4_K_M-GGUF/resolve/main/llama-3.2-3b-instruct-q4_k_m.gguf)
- `gemma-4-e2b.gguf`: [get it here](https://huggingface.co/google/gemma-4-E2B-it-qat-q4_0-gguf/resolve/main/gemma-4-E2B_q4_0-it.gguf)

Gemma 4 is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). **Built with Llama:** Llama 3.2 is licensed under the [Llama 3.2 Community License](https://www.llama.com/llama3_2/license/), Copyright © Meta Platforms, Inc. All Rights Reserved.

## Your data

Results, added documents and added models stay on the computer, in `%LOCALAPPDATA%\ArapaiTutor`. They are kept when the tutor is updated or removed.

## For university and other students

[Arapai Studies](https://github.com/JosephWalusimbi-eng/Arapai-Studies-Releases) is a separate free app for Windows and Android. It turns your own lecture notes into lessons, a study plan and quizzes.

[Privacy policy](PRIVACY_POLICY.md) · [Open-source licences](licences.txt) · Contact: arapaigroup@gmail.com
