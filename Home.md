Welcome to the InvisioVault wiki!

A Flask-based web application that allows users to hide any type of file (PDFs, videos, documents, etc.) inside an image by compressing the file before embedding it. The hidden file can later be extracted and downloaded in its original format. 

This app supports:
- Hiding large files into images by compressing the data.
- Extracting and decompressing hidden files from images.

## Features
- **File Compression**: Compresses the hidden file for optimal storage.
- **File Support**: Handles any file type, including `.pdf`, `.mp4`, `.txt`, `.apk`, and more.
- **User-Friendly Interface**: Simple and intuitive upload/download interface.
- **Security**: Uses Content Security Policy (CSP) headers for added safety.

---

## Installation and Setup

Follow the steps below to run the project locally.

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Clone the Repository

    git clone https://github.com/Mrtracker-new/InvisioVault.git
    cd InvisioVault 

### Install Dependencies
Use the following command to install required Python packages:

    pip install -r requirements.txt
Run the Application

    python app.py
The app will run on http://127.0.0.1:5000. Open this URL in your browser to use the application.

## Usage
Hide a File in an Image:

- Upload an image (e.g., .png, .jpg) and the file you want to hide.
The app will embed the file into the image and provide a downloadable output image.

- Extract a File from an Image:
Upload the image containing the hidden file.
The app will extract and decompress the file, offering it for download in its original format.

## Folder Structure

    <project-root>
    ├── uploads/          # Temporary folder for storing uploaded files
    ├── templates/        # HTML files for the web interface
    ├── app.py            # Main Flask application
    ├── requirements.txt  # List of dependencies
    ├── README.md         # Project description
    └── app.log           # Application log file


## Deployment
This project can be deployed on platforms like:

- [Render](https://render.com/)
- [Heroku](https://www.heroku.com/)
- [Replit](https://replit.com/)
- [PythonAnywhere](https://www.pythonanywhere.com/)
Refer to the respective platform's documentation for detailed steps.

## Technologies Used
- Backend: Flask (Python)
- Frontend: HTML, CSS
- Compression: zlib library
- Image Processing: PIL (Python Imaging Library)
- Contributing
Feel free to fork this repository and submit pull requests. Contributions are welcome!

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Contact
For queries or support, please contact:

- Email: [rolanlobo901@gmail.com]
- GitHub: [Mrtracker-new](https://github.com/Mrtracker-new)