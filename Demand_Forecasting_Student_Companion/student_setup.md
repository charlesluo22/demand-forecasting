# Setting up

*Student companion to AI in Demand Forecasting for Supply Chain Management: A Hands-on Guide, First Edition, Corrected.*

**Before you start**
1. You need a web browser and an internet connection. You do not install Python.
2. Sign in to Google Colab (colab.research.google.com) with a Google account.
3. Get the files. This sheet, the chapter pages and the folder `notebooks` are in one folder on GitHub. Click a file's name, then the button "Download raw file" (an arrow pointing down, above the file's content). Save the files in one folder on your computer. To get everything at once, open github.com/charlesluo22/demand-forecasting, choose Code, then Download ZIP, and unpack the file.
4. Open `ch1_setup_student.ipynb` in Colab (on GitHub, click "Open in Colab" beside its name on the folder page; or in Colab choose File, then Upload notebook) and run its one code cell: click in it and press Shift + Enter. It ends with "Setup OK".

**Working through a chapter**
1. Open the chapter's page (`Chapter 0N - Student companion.html`) from your folder, in your browser. Read "Read first", and read that part of the book.
2. Open the chapter's notebook in Colab. It holds the same hints as the page. Chapter 7 has no notebook.
3. Run the notebook from top to bottom, one cell at a time (Shift + Enter runs a cell and moves to the next). Read each plot and printed result before you move on.
4. The notebooks that train a neural network or try many settings take the longest. If a cell shows no progress for 15 minutes, stop it, check your connection, and run it again.
5. A message that contains the word "Warning" is not an error: the code goes on. The Chapter 2 notebook can print several long ones with the name `SettingWithCopyWarning`; they do not affect the results. An error stops the notebook, and its last line names the problem.
6. You do not need a GPU or TPU. Leave the runtime type on CPU.
7. If Colab says "Failed to assign a backend", this comes from Google, not from the notebook. Colab has no free machine for your account at the moment, usually after many notebooks in a short time. Wait a few hours, or use another Google account. To avoid it, run one notebook at a time, and choose Runtime, then Disconnect and delete runtime, before you open the next.

**Honesty**
- You may use AI assistants for code, unless an instructor says otherwise. Say where you used them, and check every number they give you against what the notebook prints.

© 2026 Charles C. Luo. All rights reserved.
