from tkinter import *
import tkinter.messagebox as tmsg

# ---------------------------
# Title: Messagebox Demo
# Author: Jiya Agrawal
# Description: A simple Tkinter GUI demonstrating menu options
#              and interactive message boxes for feedback & ratings.
# ---------------------------

# Create main application window
root = Tk()
root.title("Messagebox by Jiya")

# ---------------------------
# Functions
# ---------------------------

def chat():
    """Ask casual questions and get user feedback."""
    print("Chat function executed")

    # First casual question
    chat1 = tmsg.askquestion("Casual", "Are you fine?")

    # Feedback question
    chat2 = tmsg.askquestion("Feedback", "Did you enjoy using Notepad?")

    # Decide message based on feedback
    if chat2 == "yes":
        msg1 = "Thanks for your Feedback!"
    else:
        msg1 = "We will improve."

    # Show final feedback message
    tmsg.showinfo("Opinion", msg1)


def rate():
    """Ask for rating and respond accordingly."""
    print("Rate function executed")

    # Ask user experience question
    r1 = tmsg.askquestion("Rate", "Was your experience awesome?")

    if r1 == "yes":
        msg = "Thank you for your rating!"
    else:
        msg = "We will reach out to you."

    # Show message
    tmsg.showinfo("Experience", msg)

# ---------------------------
# Menu Bar Setup
# ---------------------------

menubar = Menu(root)

# File Menu
m1 = Menu(menubar, tearoff=0)
m1.add_command(label="New File")
m1.add_command(label="Open File")
m1.add_separator()
m1.add_command(label="Save")
m1.add_command(label="Save As")
menubar.add_cascade(label="File", menu=m1)

# Edit Menu
m2 = Menu(menubar, tearoff=0)
m2.add_command(label="Paste")
m2.add_command(label="Add Image")
m2.add_separator()
m2.add_command(label="Print")
m2.add_command(label="Copy")
menubar.add_cascade(label="Edit", menu=m2)

# View Menu
m3 = Menu(menubar, tearoff=0)
m3.add_command(label="Chat", command=chat)
m3.add_separator()
m3.add_command(label="Rate", command=rate)
menubar.add_cascade(label="View", menu=m3)

# Add menubar to window
root.config(menu=menubar)

# ---------------------------
# Start the GUI loop
# ---------------------------
root.mainloop()

