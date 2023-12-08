# Documentation Tool:

Sphinx is one of the tools we utilize in our project among others. Now I am giving the usage of this tools:

# Usage:

The Python community uses Sphinx as one of its tools for creating documentation. This is mostly used to provide an organized and legible manner to describe code, APIs, and project details for software projects. It is applicable to project documentation in more programming languages than only Python. Users may access and use documentation in a variety of formats because to Sphinx's ability to generate it in HTML, PDF, and other formats. Furthermore, beneficial for extensive and intricate documentation projects where structure and organization are essential.

Let’s see the installation process of Sphinx:
First of all, we have to ensure that python is installed in our system. Then we have to open the command prompt and give the following commands:

# To install Sphinx: 

pip install sphinx

# To verify installation:

sphinx-build –version

This command will display the installed Sphinx version.

# To create a sphinx project:

sphinx-quickstart

This command will guide us through the process of setting up a new Sphinx project. It will ask us for information such as project name, version, author, and whether to use the "autodoc" extension or not.

# To build documentation:

make html

This command will generate HTML documentation in the _build directory.

Sphinx supports the inclusion of docstrings from your modules with an extension (an extension is a Python module that provides additional features for Sphinx projects) called autodoc.
In order to use autodoc, you need to activate it in conf.py by putting the string 'sphinx.ext.autodoc' into the list assigned to the extensions config value:
                                      extensions = ['sphinx.ext.autodoc']
# To view documentation:

Open the generated HTML documentation in your web browser. The main entry point is usually located at _build/html/index.html

For better understanding go to:-
          https://www.sphinx-doc.org/en/master/usage/quickstart.html#enumerate

