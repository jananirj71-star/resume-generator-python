📄 Resume Generator Using Python

📌 Project Overview
         This project is a simple Resume Generator built using Python. It takes user details like name, contact, education, skills, and experience, and generates a formatted resume automatically. The resume is saved as a text file for future use.

---

Tools Used
- Python 
- File Handling 
- VS Code 
- GitHub 

---

💻 Code
```python
def get_details():
    name = input("Enter Name: ")
    phone = input("Enter Phone: ")
    email = input("Enter Email: ")
    education = input("Enter Education: ")
    skills = input("Enter Skills: ")

    resume = f"""
Name: {name}
Phone: {phone}
Email: {email}
Education: {education}
Skills: {skills}
"""

    file_name = name.replace(" ", "_") + "_resume.txt"
    with open(file_name, "w") as f:
        f.write(resume)

    print("Resume Generated Successfully!")

get_details()

output :
Enter Name: John
Enter Phone: 9876543210
Enter Email: john@gmail.com
Enter Education: B.Sc CS
Enter Skills: Python, HTML

Resume Generated Successfully!
Conclusion
       This project helps beginners understand Python basics like input handling, string formatting, and file handling. It is useful for creating resumes easily.
