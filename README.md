def get_details():
    print("===== RESUME GENERATOR =====")

    name = input("Enter Name: ")
    phone = input("Enter Phone Number: ")
    email = input("Enter Email: ")
    address = input("Enter Address: ")

    education = input("Enter Education Details: ")
    skills = input("Enter Skills (comma separated): ")
    experience = input("Enter Experience: ")

    return name, phone, email, address, education, skills, experience


def create_resume(name, phone, email, address, education, skills, experience):
    print("\n================ RESUME ================\n")

    print("Name:", name)
    print("Phone:", phone)
    print("Email:", email)
    print("Address:", address)

    print("\n--- Education ---")
    print(education)

    print("\n--- Skills ---")
    print(skills)

    print("\n--- Experience ---")
    print(experience)

    print("\n========================================")


def save_resume(name, data):
    filename = name.replace(" ", "_") + "_resume.txt"
    with open(filename, "w") as file:
        file.write(data)

    print(f"\n Resume saved as {filename}")


# Main Program
name, phone, email, address, education, skills, experience = get_details()

resume_text = f"""
Name: {name}
Phone: {phone}
Email: {email}
Address: {address}

Education: {education}
Skills: {skills}
Experience: {experience}
"""

create_resume(name, phone
