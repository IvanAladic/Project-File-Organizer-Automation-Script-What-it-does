import os
import shutil

# Folder you want to organize
SOURCE_FOLDER = "your_folder_path_here"

# File type categories
FILE_TYPES = {
    "Images": [".jpg", ".jpeg", ".png", ".gif"],
    "Documents": [".pdf", ".docx", ".txt"],
    "Videos": [".mp4", ".mov", ".avi"],
    "Music": [".mp3", ".wav"],
}

def organize_files():
    for filename in os.listdir(SOURCE_FOLDER):
        file_path = os.path.join(SOURCE_FOLDER, filename)

        # Skip folders
        if os.path.isdir(file_path):
            continue

        moved = False

        for folder, extensions in FILE_TYPES.items():
            if any(filename.lower().endswith(ext) for ext in extensions):
                target_folder = os.path.join(SOURCE_FOLDER, folder)

                if not os.path.exists(target_folder):
                    os.makedirs(target_folder)

                shutil.move(file_path, os.path.join(target_folder, filename))
                moved = True
                break

        if not moved:
            other_folder = os.path.join(SOURCE_FOLDER, "Others")
            if not os.path.exists(other_folder):
                os.makedirs(other_folder)

            shutil.move(file_path, os.path.join(other_folder, filename))


if __name__ == "__main__":
    organize_files()
    print("Files organized successfully!")
