

📁 File Organizer — Automatic Folder Cleanup Tool

The File Organizer is a Python-based automation tool designed to instantly declutter your directories by sorting files into clean and well-structured categories. Whether you're frequently downloading files, managing large project assets, or simply trying to keep your system organized, this script provides a fast, reliable, and user-friendly way to maintain order with minimal effort.




🌟 Why This Tool?

Manually organizing files can be time-consuming, especially when your downloads or working folders fill up quickly. This tool eliminates that hassle by:

Detecting file extensions

Sorting files into meaningful categories

Creating required folders automatically

Logging every action for transparency


It’s ideal for students, developers, designers, and anyone who wants consistent folder organization.


🚀 Key Features

✔ Automatic File Categorization

Recognizes common file types and moves them into subfolders like:

Documents — .pdf, .docx, .txt, .pptx, .xlsx

Images — .jpg, .jpeg, .png, .gif, .bmp

Videos — .mp4, .mov, .avi, .mkv

Music — .mp3, .wav, .aac

Archives — .zip, .rar, .tar, .gz

Others — For uncategorized files


✔ Clean UI for Selecting Folders

Uses a Tkinter file dialog so you never need to manually type paths.

✔ Safe File Movement

Files are only moved into subfolders within the same directory, ensuring no accidental data loss.

✔ Logging Support

A file_organizer.log file records:

Every file moved

Its destination folder

Any errors encountered


✔ Beginner Friendly

Designed to be simple enough for non-programmers to use, yet powerful enough for daily workflow automation.


🛠️ Requirements

Python 3.x

Tkinter (comes pre-installed in most Python installations)


No external libraries required.


📥 Installation

Clone the repository:

git clone https://github.com/yourusername/FileOrganizer.git
cd FileOrganizer


▶️ Usage

Run the script:

python file_organizer.py

A folder selection window will appear. Choose any folder, and the script will organize its contents instantly.


📂 Example Output Folder Structure

After running the script, your folder may look like:

YourFolder/
├── Documents/
│   ├── resume.pdf
│   └── notes.docx
├── Images/
│   ├── photo.png
│   └── banner.jpg
├── Videos/
│   └── clip.mp4
├── Music/
│   └── song.mp3
├── Archives/
│   └── backup.zip
└── Others/
    └── unknownfile.xyz



📦 Project Structure

FileOrganizer/
├── file_organizer.py   # Main script
├── README.md           # Project documentation
├── LICENSE             # MIT License
└── .gitignore          # Git ignored files


🧩 How It Works (Simplified)

1. Scan selected folder


2. Loop through all files


3. Check file extension


4. Match with category


5. Create folders if needed


6. Move files accordingly


7. Log all activity


 Future Enhancements

Here are some planned improvements:

Customizable categories via config file

Optional GUI app version

Drag-and-drop folder support

Duplicate file detection

Real-time folder monitoring

Contributing

Contributions are welcome!
Feel free to fork the project, open issues, or submit pull requests.
