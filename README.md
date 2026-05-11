First install jupyter in your system
and open or create new file 
and just copy and paste the  given  code
import tkinter as tk
from tkinter import ttk
from tkinter import filedialog

def select_file():
    file = filedialog.askopenfilename()
    if file:
        listbox.insert(tk.END, file)

def select_folder():
    folder = filedialog.askdirectory()
    if folder:
        listbox.insert(tk.END, folder)

def encrypt_files():
    
    pass

def decrypt_files():
    # placeholder
    pass

# --- GUI ---
root = tk.Tk()
root.title("Advanced Ransomware Simulator")
root.geometry("650x500")
root.configure(bg="#1e1e2f")   # Dark background

# ttk Style
style = ttk.Style()
style.theme_use('default')

# Header
header = tk.Label(root, text="Ransomware Simulator", 
                  bg="#1e1e2f", fg="white",
                  font=("Helvetica", 18, "bold"))
header.pack(pady=10)

sub = tk.Label(root, text="?? Your files are encrypted!", 
               bg="#1e1e2f", fg="#ff4d4d",
               font=("Helvetica", 12))
sub.pack(pady=5)

# Frame (Card style)
frame = tk.Frame(root, bg="#2b2b3c", bd=2, relief="ridge")
frame.pack(pady=15, padx=20, fill="both", expand=True)

# File list
listbox = tk.Listbox(frame, width=70, height=8, bg="#121212", fg="white")
listbox.pack(pady=10)

# Buttons frame
btn_frame = tk.Frame(frame, bg="#2b2b3c")
btn_frame.pack(pady=5)

tk.Button(btn_frame, text="Select File", command=select_file,
          bg="#4CAF50", fg="white", width=15).grid(row=0, column=0, padx=10)

tk.Button(btn_frame, text="Select Folder", command=select_folder,
          bg="#2196F3", fg="white", width=15).grid(row=0, column=1, padx=10)

# Password
tk.Label(frame, text="Enter Password:", bg="#2b2b3c", fg="white").pack(pady=5)
password_entry = tk.Entry(frame, show="*", width=30, bg="#121212", fg="white", insertbackground="white")
password_entry.pack(pady=5)

# Progress bar
progress = ttk.Progressbar(frame, orient="horizontal", length=400, mode="determinate")
progress.pack(pady=10)

# Action buttons
action_frame = tk.Frame(frame, bg="#2b2b3c")
action_frame.pack(pady=10)

tk.Button(action_frame, text="Encrypt", command=encrypt_files,
          bg="#ff9800", fg="white", width=15).grid(row=0, column=0, padx=10)

tk.Button(action_frame, text="Decrypt", command=decrypt_files,
          bg="#9c27b0", fg="white", width=15).grid(row=0, column=1, padx=10)

# Footer
footer = tk.Label(root, text="Developed By Sardar Amritpal Singh /n assistant sumit and sahibjeet", 
                  bg="#1e1e2f", fg="gray",
                  font=("Arial", 9))
footer.pack(pady=5)

# Start main loop
root.mainloop()


after that press shift+enter

then you can see a new gui is open 
In this select the file and for encryption or decryption 
