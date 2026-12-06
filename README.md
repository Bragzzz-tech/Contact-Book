# Contact-Book

import json
from pathlib import Path

DATA_FILE = Path(__file__).with_name("contacts.json")


# Load contacts from JSON file
def load_contacts():
    if not DATA_FILE.exists():
        return []

    try:
        with open(DATA_FILE, "r", encoding="utf-8") as file:
            contacts = json.load(file)

        if isinstance(contacts, list):
            return [
                contact for contact in contacts
                if isinstance(contact, dict)
                and all(key in contact for key in ("name", "phone", "email"))
            ]

        return []

    except (json.JSONDecodeError, OSError):
        print("File missing or corrupted. Starting with an empty contact book.")
        return []


# Save contacts to JSON file
def save_contacts(contacts):
    with open(DATA_FILE, "w", encoding="utf-8") as file:
        json.dump(contacts, file, indent=4)


# Add a new contact
def add_contact(contacts):
    print("\n--- Add Contact ---")

    name = input("Enter name: ").strip()
    phone = input("Enter phone number: ").strip()
    email = input("Enter email: ").strip()

    if not name or not phone or not email:
        print("All fields are required!")
        return

    contact = {
        "name": name,
        "phone": phone,
        "email": email
    }

    contacts.append(contact)
    save_contacts(contacts)

    print("Contact added successfully!")


# List all contacts
def list_contacts(contacts):
    print("\n--- Contact List ---")

    if not contacts:
        print("No contacts found.")
        return

    for i, contact in enumerate(contacts, start=1):
        print(f"\n{i}. Name: {contact['name']}")
        print(f"   Phone: {contact['phone']}")
        print(f"   Email: {contact['email']}")


# Search contacts by partial name
def search_contact(contacts):
    print("\n--- Search Contact ---")

    name = input("Enter name to search: ").strip().lower()

    if not name:
        print("Please enter a name.")
        return

    found = False

    for contact in contacts:
        if name in contact["name"].lower():
            print("\nContact Found!")
            print("Name:", contact["name"])
            print("Phone:", contact["phone"])
            print("Email:", contact["email"])
            found = True

    if not found:
        print("Contact not found.")


# Edit an existing contact
def edit_contact(contacts):
    print("\n--- Edit Contact ---")

    name = input("Enter name to edit: ").strip().lower()

    for contact in contacts:
        if name in contact["name"].lower():
            print("Leave blank to keep the current value.")

            new_name = input("New name: ").strip()
            new_phone = input("New phone: ").strip()
            new_email = input("New email: ").strip()

            if new_name:
                contact["name"] = new_name

            if new_phone:
                contact["phone"] = new_phone

            if new_email:
                contact["email"] = new_email

            save_contacts(contacts)
            print("Contact updated successfully!")
            return

    print("Contact not found.")


# Delete a contact
def delete_contact(contacts):
    print("\n--- Delete Contact ---")

    name = input("Enter name to delete: ").strip().lower()

    for contact in contacts:
        if name in contact["name"].lower():
            print("Contact:", contact["name"])

            confirm = input("Are you sure? (yes/no): ").strip().lower()

            if confirm == "yes":
                contacts.remove(contact)
                save_contacts(contacts)
                print("Contact deleted successfully!")
            else:
                print("Deletion cancelled.")

            return

    print("Contact not found.")


# Main menu
def main():
    contacts = load_contacts()

    while True:
        print("\n===== CONTACT BOOK =====")
        print("1. Add Contact")
        print("2. List Contacts")
        print("3. Search Contact")
        print("4. Edit Contact")
        print("5. Delete Contact")
        print("6. Exit")

        choice = input("Enter your choice: ").strip()

        if choice == "1":
            add_contact(contacts)

        elif choice == "2":
            list_contacts(contacts)

        elif choice == "3":
            search_contact(contacts)

        elif choice == "4":
            edit_contact(contacts)

        elif choice == "5":
            delete_contact(contacts)

        elif choice == "6":
            save_contacts(contacts)
            print("Contacts saved. Thank you!")
            break

        else:
            print("Invalid choice! Try again.")


if __name__ == "__main__":
    main()
