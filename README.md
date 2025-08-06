# Simple To-Do List with PDF Export
https://sarankumar-dot.github.io/Todo-list/
  
A clean, minimalist, and functional web application for managing your daily tasks. This app allows you to add, complete, and delete tasks, and even generate a printable PDF of your to-do list with interactive checkboxes.

## Features

* **Add Tasks**: Quickly add new tasks to your list.
* **Mark as Complete**: Toggle tasks as completed by clicking on them.
* **Delete Tasks**: Remove tasks you no longer need.
* **PDF Export**: Generate and download a professional-looking PDF of your to-do list. The PDF includes interactive checkboxes that you can check or uncheck.
* **Responsive Design**: The application works seamlessly on both desktop and mobile devices.
* **Sleek UI**: A dark-themed, modern interface built with Tailwind CSS.

## Technologies Used

* **HTML**: For the structure of the web page.
* **Tailwind CSS**: For styling and a responsive layout.
* **JavaScript**: For all interactive functionality, including adding, deleting, and marking tasks as complete.
* **jsPDF**: A client-side library for generating and manipulating PDF documents.
* **jsPDF-AutoTable**: A plugin for jsPDF to easily create tables in the generated PDF.

## How to Use

1.  Open the application [here](https://sarankumar-dot.github.io/Todo-list/).
2.  Type a new task into the input field and press **Enter** or click the **Add Task** button.
3.  Click on a task's text to mark it as completed. The task will be visually crossed out.
4.  Click the trash can icon next to a task to delete it.
5.  Once you have tasks, a **Print to PDF** button will appear. Click it to download a PDF of your current to-do list.

## Project Structure

The project is a single-page application contained within one `index.html` file.

* **`index.html`**: Contains all the HTML, CSS (including Tailwind CSS via CDN), and JavaScript for the application's logic.
* **CDN Libraries**: The project uses external libraries loaded via a Content Delivery Network (CDN) for `Tailwind CSS`, `jsPDF`, and `jsPDF-AutoTable`.

## Getting Started Locally

To run this project on your local machine:

1.  Clone this repository:
    ```sh
    git clone [https://github.com/sarankumar-dot/Todo-list.git](https://github.com/sarankumar-dot/Todo-list.git)
    ```
2.  Navigate to the project directory:
    ```sh
    cd Todo-list
    ```
3.  Open the `index.html` file in your web browser.
