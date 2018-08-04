On every software development computer should be a place to hold all projects. Like **~/Projects** folder in Linux or MacOS. Or **C:\Projects** folder in Windows. The folder name and location can be any, but it should be a place to hold all projects.

# Folder Structure

Account Information project is going to have a few modules. Module **account-information** is the project parent. It will include all other project modules.

First the parent module should be cloned from GitHub into **Projects** folder:

    git clone https://github.com/eshustrov/account-information.git

Then all other project modules can be added as Git submodules into **account-information** folder:

    git submodule add https://github.com/eshustrov/account-information-back-service.git

The file folder tree should look like this:

    + Projects
      + account-information
        + account-information-back-service


# Use of technologies

While working with programming languages and their libraries, the best practise is to use the latest stable version available. For example, use Java 8: 1.8.0_181 and not 7 or 10. 