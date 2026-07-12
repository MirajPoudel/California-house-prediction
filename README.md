# commit
What is Docker?

Docker is a tool used to package an application with all its dependencies and run it anywhere consistently.

Simple definition:

Docker creates containers that contain your code, libraries, dependencies, and environment so your application works the same on every machine.

Why do we need Docker?

Imagine you build a FastAPI + ML project.

On your laptop:

Python 3.12
FastAPI 0.115
Scikit-learn 1.5
Pandas 2.2
CUDA drivers

It works.

But when you send it to a server:

Python 3.10
Different package versions
Missing libraries

Your project breaks.

This is called:

"It works on my machine problem"

Docker solves this.

Without Docker
Developer Laptop

Python
 |
Packages
 |
Code
 |
OS


Server

Different Python
 |
Different packages
 |
Code fails
With Docker
Docker Container

+----------------+
| Your App       |
| Python         |
| Libraries      |
| Dependencies   |
+----------------+

Runs anywhere
Important Docker Terms
1. Image

An image is a blueprint/template for creating containers.

Example:

FastAPI Image

Contains:
- Python
- FastAPI
- Uvicorn
- Your code

Think:

Image = Class
2. Container

A container is a running instance of an image.

Think:

Image → Container
Class → Object

Example:

Image:

python-fastapi-
