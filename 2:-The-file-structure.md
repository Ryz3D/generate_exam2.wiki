# The file structure

The main script generate_exam.py is a tool for creating a Python interface in LaTeX, so in almost all cases you should be able to work with this given interface instead of modifying the main script. The interface is structured like this:

![structure](https://i.imgur.com/QC3xAPt.png)

The exam.py and article.py files are called **environments**. They provide the Python or "coding" side of the interface. Typically you just create (or choose) an environment that fits the document you're writing. The .xml files on the first level are **templates**, these are the files you will be editing the most aswell as the ones on the second level: **task** files.