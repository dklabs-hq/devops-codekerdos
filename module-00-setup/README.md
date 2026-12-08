# Chapter 00 — Setup (Pre-work)

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 0 · Pre-work | — (self-paced, before L01) | 1 setup guide | — | 0 hours | 45–60 min |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Every learner arrives at Lecture 1 with the same workstation: Ubuntu 24.04 on WSL2 with systemd, a
`~/labs` folder on the Linux disk, the base tools, VS Code connected to WSL, and a working AWS sign-in.
Docker Engine itself is **not** installed here — that is the first thing you do in Lab 01-01.

> Think of it as setting up your kitchen bench before the cooking class starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | When | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [setup-00-workstation-wsl2-aws.md](setup-00-workstation-wsl2-aws.md) | Before L01 | 45–60 min | Check the laptop; install WSL2 and Ubuntu 24.04; turn on systemd; size WSL with `.wslconfig`; keep Docker Desktop out of the way; base tools and `~/labs`; VS Code with the WSL extension; AWS CLI v2, sign-in, access check and budget alert; `setup-check.sh` | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Windows 11, or Windows 10 version 22H2 · 8 GB RAM (16 GB recommended) · 30 GB free on `C:`
- Administrator rights on the laptop (once) · virtualization enabled in BIOS/UEFI
- AWS access details from your trainer (SSO start URL, or a training IAM user)
- Not on Windows? The setup guide has a short path for Linux and macOS laptops

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Run Ubuntu 24.04 on WSL 2 with systemd as PID 1
- Work in `~/labs` from both the terminal and VS Code
- Use the AWS CLI against the training account in `ap-south-1`
- Prove your setup with `setup-check.sh` and submit `setup-result.txt`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/setup-00-workstation.svg](images/setup-00-workstation.svg) | The finished workstation — Windows tools, the WSL2 VM with Ubuntu 24.04, `~/labs` and the AWS CLI, the AWS training account and Docker Hub |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Program:** [Docker Engineer Program](../../README.md) · **Next:** [Chapter 01 — Docker Engine & Containers](../../module-01-docker-foundations/chapter-01-docker-engine-containers/README.md)
