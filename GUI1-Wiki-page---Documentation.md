**Documentation Muesli Project GUI1 (Anfängerpraktikum)**

_By Julien Binsch, Dennis Pfleger, Mikail Cayoglu_

**1. Preview for student grades**

This feature is designed to assist lecturers, assistants and tutors with further information. There is a
new functionality to see a graphical preview of the grades that would have been distributed to the
students by a given grading formula. You can change the grading formula to your liking and update
the preview – before it is saving the gradings. Additionally, there is a bullet list with the percentage of
how many students would have the grade 1.0, better than 2.0, 3.0 or 4.0 and how many would have
failed with 5.0. The graphical preview scales the indices accordingly to ensure to fit into the set
window size.

For the implementation, the pyplot module is used in Python. At first the occurrence of grades is
counted and stored in a list as tuple (grade, count). Then the list is sorted by grades. A pyplot figure is
created and the, the X axis is set with the gradings 1.0, 2.0, 3.0, 4.0 and 5.0. The Y axis is created
dynamically to scale properly based on the count of certain grades.

**2. Tooltips for additional help in-place**


This feature is designed to assist lecturers, assistants, tutors and students. Tooltips are spread
around on useful spots on the website to explain a given functionality or information further.
Hovering over the question marks will expose the tooltip. Tooltips are currently only available in
German but could be expanded easily to any language.


For the implementation, HTML and CSS is used for the frontend, Python for the backend. HTML and
CSS are responsible for the location and design of the tooltip and which tooltip to use. In Python, the
content of the tooltips is stored in dictionaries. Based on a given key from the desired tooltip written
in HTML, Python returns the value of the key which is the content of the tooltip. Here it is possible to
add more dictionaries with content of a different language and some if/else logic to introduce
tooltips for further languages besides German.

**3. Improvement of the workflow for adding exams**

This feature is designed to assist lecturers and assistants. Previously, the description of certain
Hyperlinks has been misleading. The issue is solved by adding more appropriate names e.g. “Klausur
hinzufügen”.

For the implementation, a simple text change on the HTML together with one new class context had been enough.
_We have reverted the changes upon request [(Pull Request 77)](https://github.com/muesli-hd/muesli/pull/77)`. The new class context shall be removed._

**4. Export exam results or a list of participants as Excel file**

This feature is designed to assist lecturers, assistants and tutors. A new clickable hyperlink is created
at the top of a given page where certain data like exam results are stored. The said hyperlink allows
you to download an Excel file with the specific data which is present on the page. An Excel export
includes among others the student number, the student’s name and the student’s grade.

For the implementation, we have added an additional sheet to the class Export where we iterate
through the data from the database and format it in the desired way. Then we changed the HTML
code to have a hyperlink for this functionality.
_We have reverted partially the changes upon request [(Pull Request 77)](https://github.com/muesli-hd/muesli/pull/77). The additional sheet with extra data shall be removed because it might not fit to the university grading system._

**5. Selenium Tests for the tooltips and Excel exports**

This feature is designed for the developers only. The Selenium tests have been written to check the
availability and correctness of the tooltips and to verify the functionality of exporting data to a
downloaded Excel file. However, tooltips cannot be tested in headless mode due to the way that
tooltips are functioning.

Selenium can be used to develop further GUI tests on the website. It helps to automatically and
quickly fill in formulas, navigate through pages, check for elements to be there, check the attributes
of elements and more. To find the desired elements, the XML Path Language (XPATH) is used.
_We have removed the Selenium tests upon request. See [Pull Request 77](https://github.com/muesli-hd/muesli/pull/77)_

**Work distribution inside the group:**

1. Feature 1: Preview for student grades - Julien Binsch 100%
1. Feature 2: Tooltips for additional help in-place - Julien Binsch 33%, Dennis Pfleger 33%, Mikail Cayoglu 33%, our peer-programming
1. Feature 3: Improvement of the workflow for adding exams - Julien Binsch 100%
1. Feature 4: Export exam results or a list of participants as Excel file - Dennis Pfleger 100%
1. Feature 5: Selenium Tests for the tooltips and Excel exports - Dennis Pfleger 50%, Mikail Cayoglu 50%
1. Rebase/Merging: Julien Binsch 20%, Dennis Pfleger 20%, Mikail Cayoglu 60%
1. Documentation: Mikail Cayoglu 100%