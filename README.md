# Handwritten-Text---Digital-Text-Converter

## Overview
This project is a machine learning application designed to convert handwritten text into an editable digital format. Leveraging cloud-based services for efficient and scalable processing, the system provides a robust solution for digitizing documents.

## Features
- **Accurate Conversion:** Utilizes machine learning to accurately recognize and convert handwritten text.
- **Cloud-Based Processing:** Deploys Azure Intelligent Document Processing and Azure Blob Storage for powerful, scalable recognition.
- **High Performance:** Hosted on Azure Cloud to ensure fast and reliable performance.
- **Scalability:** The cloud architecture allows the system to easily scale to handle large volumes of documents.
- **Digital Output:** Provides the converted text in a clean, editable digital format.

## Technology Stack
- **Core Language:** Python
- **Machine Learning:** Utilizes a custom or pre-trained machine learning model for text recognition.
- **Cloud Services:**
    - **Microsoft Azure:** For deployment and hosting.
    - **Azure Intelligent Document Processing:** The core service for handwritten text recognition.
    - **Azure Blob Storage:** For storing and managing document inputs.

## How It Works
The system follows a simple, yet powerful, workflow:
1.  A user uploads an image or file of handwritten text to the application.
2.  The application stores the document in **Azure Blob Storage**.
3.  The file is sent to **Azure Intelligent Document Processing**, which analyzes and recognizes the text.
4.  The recognized, digital text is retrieved and presented back to the user in a clean format.
