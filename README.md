# calculator_for_her
Calculator I made for her

## Run
import tkinter as tk
from tkinter import messagebox

# Create the main window
root = tk.Tk()
root.title("💖 Pink Calculator")
root.geometry("400x550")
root.config(bg="#ffc0cb")  # Light pink background
root.resizable(False, False)

# Center the window on screen
window_width = 400
window_height = 550
screen_width = root.winfo_screenwidth()
screen_height = root.winfo_screenheight()
position_top = int(screen_height / 2 - window_height / 2)
position_right = int(screen_width / 2 - window_width / 2)
root.geometry(f"{window_width}x{window_height}+{position_right}+{position_top}")

# Calculator Frame (white box with border)
calc_frame = tk.Frame(root, bg="white", bd=8, relief="ridge")
calc_frame.place(relx=0.5, rely=0.5, anchor="center", width=330, height=450)

# Entry widget for display
entry = tk.Entry(calc_frame, font=("Arial", 20, "bold"), bd=5, relief="sunken", justify="right", bg="#ffe6f0")
entry.pack(pady=15, fill="x")

# Button click handler
def click(event):
    text = event.widget.cget("text")
    if text == "=":
        try:
            result = str(eval(entry.get()))
            entry.delete(0, tk.END)
            entry.insert(tk.END, result)
        except Exception:
            messagebox.showerror("Error", "Invalid Input")
    elif text == "C":
        entry.delete(0, tk.END)
    else:
        entry.insert(tk.END, text)

# Buttons layout
buttons = [
    ["7", "8", "9", "/"],
    ["4", "5", "6", "*"],
    ["1", "2", "3", "-"],
    ["0", ".", "C", "+"],
    ["="]
]

# Create buttons
for row_values in buttons:
    frame = tk.Frame(calc_frame, bg="white")
    frame.pack(expand=True, fill="both")
    for value in row_values:
        btn = tk.Button(
            frame,
            text=value,
            font=("Arial", 18, "bold"),
            relief="raised",
            bd=4,
            bg="#ffb6c1",
            activebackground="#ff69b4",
            fg="black",
            height=2,
            width=6
        )
        btn.pack(side="left", expand=True, fill="both", padx=3, pady=3)
        btn.bind("<Button-1>", click)

# Run the app
root.mainloop()
