+++
title = 'How to use Git'
date = '2026-12-23T14:06:57+03:00'
draft = false
author = 'Sulaiman Mohammed'
description = 'First-time Git setup, creating a repository, and saving your first commit.'
summary = 'First-time Git setup, creating a repository, and saving your first commit.'
tags = ['Git', 'Tools']
+++

## Basic first time git setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

## Create repository

Open Git Bash in the relevant folder, or navigate to the folder using `cd`, then run:

```bash
git init
```

The repository is created successfully. Check its status with:

```bash
git status
```

## Track the files in the folder

Add every file in the folder to the next commit:

```bash
git add .
```

Run `git status` again to check the list. Make sure it has no passwords, keys or other secrets, because they stay in the history once committed. Then save the commit:

```bash
git commit -m "First commit"
```
