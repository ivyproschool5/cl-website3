# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple static personal landing page with a beige background, a "Hello World" header, and a "Contact Me" hover button. No build tools, frameworks, or package managers — open `index.html` directly in a browser.

## Architecture

Currently a single `index.html` file with inline CSS. Per Rule 2 below, any future additions of CSS or JavaScript must be placed in separate files (e.g., `style.css`, `main.js`) and linked from `index.html`.

## Rules

Rule 1: Always explain changes in plain English.
Rule 2: When writing web code, always split HTML, CSS, and JavaScript into separate files.
Rule 3: Never delete the user's comments.
