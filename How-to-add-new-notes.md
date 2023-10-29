# Welcome to the wiki contributor!
[[[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/polimi.png|alt=polimi]]](https://www.polimi.it/en)  &emsp;  &emsp; [[[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/electronics.png|alt=electronics]]](https://www.ingindinf.polimi.it/en/1/teaching/educational-offer)

## Introduction to the course notes repository
**This repository is the Hugo-based version of the old valerionew's repository** and it uses the [Bear](https://github.com/janraasch/hugo-bearblog) theme. While the content is the same, there are some differences in how you can contribute to it compared to the old valerionew's repository. The structure of this wiki is the same as the README of the old valerionew's repository, so thanks [valerionew](https://github.com/valerionew).

In this wiki, you'll discover the instructions for contributing to this project. **Are you here to add your notes? If so, please read below and thank you!**

<br>

## Description

For those unfamiliar with Hugo, all the files in the [content](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/content) folder will be translated by Hugo into a unique [index.html](https://github.com/valerionew/triennale-elettronica-polimi/blob/master/public/index.html) file within the [public](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/public) folder, serving as the webpage.

For those familiar with Hugo, **this website appears to be quite basic**. 

_There's a trade-off between harnessing the full power of Hugo and maintaining simplicity for contributors who may not be familiar with Hugo._

<br>

## Structure of the repo
This repository contains files that will be displayed on the [web page](https://valerionew.github.io/triennale-elettronica-polimi/). Contributors should navigate to the folder corresponding to the subject for which they have notes and then add their notes there. Once the changes are approved by the maintainers, the web page will be automatically updated and built.

Inside the **"[static](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/static)"** directory, you will discover a hierarchical structure of folders, one for each year. Within these "year folders", you'll find additional folders dedicated to individual subjects (only those with available notes). If your subject does not exist, you have to create a new folder on Github (see below).
This is where you should place your notes. 

**NOTE**: keep in mind that GitHub won't accept files of unlimited size; the limit is 100 MB per file in a commit. This means you can add multiple files, but each one must be under the 100 MB limit. If, for instance, your file is a PDF generated from handwritten notes, you may find that its size exceeds this limit. If you can't compress it to meet the size requirement, you won't be able to add it to GitHub. In such cases, consider storing the file in a shared cloud folder (Google Drive, OneDrive, Dropbox, etc.) and then provide a link to it on the webpage (as explained below).

<br>

## Type of notes
Within this repository, you'll encounter two categories of resources:
- Files
- External content (links)

&rarr; Files encompass items such as notes, forms, and diagrams. They are usually included as files when the author hasn't already made them accessible on the internet through their personal platform. 

&rarr; Conversely, external content pertains to resources published by the author elsewhere and linked within the HTML page. External content can also be included as "mirror" files in case the original source becomes inaccessible. 
**While prioritizing the original source as the primary link is recommended, it's advisable to keep files as mirrors.**

All files in this collection need to be released under open licenses. The repository's default license is [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), which is applicable unless stated otherwise, except for mirror files.

❗ Do you have **multiple files**? If you can zip all of them in one compressed folder, it's like one file (with `.zip` extension), so continue down below for instructions, otherwise if you want to keep them separate (like multiple `pdf`s), see [these instructions](https://github.com/valerionew/triennale-elettronica-polimi/wiki/How-to-add-multiple-pdf-for-one-subject).

<br>

## General instructions

To contribute to the collection, you have two options:

- If you don't already have one, create a [Github Account](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home) and follow the steps outlined in the [section below](#how-to-make-the-pull-request) to make a pull request. ***This will greatly assist me in validating your contribution.***

- Alternatively, you can reach out to me via [email](https://triennale-elettronica-polimi.netlify.app/contact/#e-mail-us), and together we can determine the most suitable method for exchanging the note's files/links to be added on the website.

<br>

## How to make the pull request

The process involves creating a **fork** of this repository, which results in your own editable personal copy. After you've made your contribution, it's necessary to initiate a **pull request**. This enables me to integrate your modifications into the main repository, which in turn generates the visible online page.

Obviously if you are a pro user, this changes can be made on your local machine too.

1. Create a fork of the project. This action will generate your individual copy of this repository, which you can then make modifications to:

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/fork.png|alt=fork]]

   From now we work on your fork repo.

2. If you have files to include, add them via the **button** (as in the image below) on the GUI or employ the **drag-and-drop** method: navigate to the subfolder related to the course and drag the files into the **"static/FOLDERNAME"** folder. Subsequently, you'll be prompted to make a **commit**, which refers to individual basic changes made to files within Git. Don't forget to provide it with a descriptive name! For additional insights, refer to [the section on files](#adding-your-own-file-to-the-collection).

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/static.png|alt=static]]  

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/add.png|alt=add]]  

   ❗ **WARNING: FILE AND FOLDER NAMES MUST NOT CONTAIN SPACES.** Instead, you can use underscores or connect words (as in the image below) for both your file and folder names. This applies to any folders you need to create, especially in cases where there are no existing notes for that specific subject. [Here](https://github.com/orgs/community/discussions/22534) you can find instruction on how to create a folder on Github.

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/upload-commit.png|alt=commit]]

3. Next, you'll need to incorporate a link to the resource to ensure others can easily access it. To achieve this, you should insert a link within the 
   **"_index.md"** file located in the **"[content](https://github.com/TIT8/polimi-elettronica/tree/master/content)"** folder. You can either use [github.dev](https://github.dev/valerionew/triennale-elettronica-polimi) or open the file and clicking on the edit icon.

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/content.png|alt=content]]  

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/file-edit.png|alt=edit]]  

   #### Find the section related to the course and add a line with Markdown code like:
   ```
   ### Chemistry (only if does not exist)

   *   Course notes by _Mario Rossi_ - [Download](1/Chemistry/rossi-chemistry.pdf)
   ```
   Or:
   ```
   ### Chemistry (only if does not exist)

   *   Formulary by _Mario Rossi_ - [Direct Link](https://external-link.com/resource) - [Mirror](1/Chemistry/formulary.pdf]) {{< asterisk >}}

   <!-- or -->

   *   Course notes by _Mario Rossi_ - [Folder](https://external-link.com/resource_cloud_folder) {{< asterisk >}}
   ```

   ❗ **WARNING: YOU DON'T HAVE TO WRITE ```[Download](static/1/Chemistry/rossi-chemistry.pdf)```, because Hugo will take care of that, you have to write only the relative path from the "static" folder !**  

   - If you're linking to an external resource, remember to include the asterisk that identifies such resources: &nbsp; **(\*)** &nbsp; (`{{< asterisk >}}` in the markdown file).
   Proceed to make the **commit** exactly as described above, ensuring you use a meaningful name!

   - If the subject you are contributing notes for does not currently exist, please ensure to include its name in the table of contents located at the beginning of the **"_index.md"** file. You can follow the instructions provided [here](https://www.markdownguide.org/extended-syntax/#linking-to-heading-ids) for linking to heading IDs. Alternatively, if you omit this step, the maintainers will take care of adding the information on your behalf. \
(See the image below for an example, **please ensure that the item names are in the correct order.**)

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/example.png|alt=example]]  

4. Once you've completed the process of incorporating changes, it's time to initiate a **pull request**. This action informs me that your additions are ready for review, facilitating their integration into the page. So, on the main page of your forked repository, you will find a section where GitHub asks you to either **contribute** or **sync** your fork. Clicking on 'Contribute' will allow you to open a pull request: 

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/pull-request.png|alt=pull]]  

   Here, you'll select "Compare across forks" and choose your fork as the _head repository_.  

   [[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/compare.png|alt=compare]]  

   At this point, you can review your changes and proceed to open the pull request. The proposed changes will be checked, reviewed, and added to the 
   main repository. After a few minutes, they will be available on the page: https://github.com/valerionew/triennale-elettronica-polimi/

5. **However, if my notes for a single subject are contained within multiple PDF files, how can I upload and display all of them on the website? In this scenario, please refer to this [section of the wiki](https://github.com/valerionew/triennale-elettronica-polimi/wiki/How-to-add-multiple-pdf-for-one-subject)**.

<br>

## Adding Your Own File to the Collection

- If possible, **please ensure that the license is included within the file**, preferably placed on the first page. If you're uncertain about which license to apply, you can opt for [the default license](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en), and include the statement "This work is licensed under Creative Commons CC-BY-NC-SA-4.0" along with a hyperlink to the license: https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en. 

   If incorporating the license directly into the file isn't feasible, kindly state the chosen license explicitly within the **pull request** description (place an "x" in the selected checkbox, which is automatically displayed while 'pull-requesting').

[[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/copyright.png|alt=copyright]] 

- When naming the file, consider using a format like `courseAuthor.pdf` or `courseFormularyAuthor.pdf` (mainly to have different names for the added files). 

- In the case of contributing multiple files, we suggest establishing a **subfolder within the course's directory** to organize the content effectively. Then be consistent with the link in the markdown index (as said at [point 3](#find-the-section-related-to-the-course-and-add-a-line-with-markdown-code-like)).

   ***Please remember not to include spaces in the names; Markdown may not function as intended when creating links.***

<br>

## How to see if my changes are correct and do not break the website

On your Github pull request page, the **Netlify bot provides a preview link to the webpage** shortly after you've submitted the pull request, usually within a few minutes. Click on this link to test the website. If you encounter any errors, you can make the necessary adjustments to your pull request.

For those more experienced, another option is to clone the repository. Using the latest version of Hugo, you can then test the website on your localhost to evaluate your changes even before creating a pull request.

See [here](https://github.com/valerionew/triennale-elettronica-polimi/pull/34) for example and the [testing section](https://github.com/valerionew/triennale-elettronica-polimi/wiki/Testing-changes) of the wiki.

<br>

## How this website work (only for curious)

Once the maintainer of the repository pushes the commit, the push will automatically trigger the Hugo workflows located in the [.github](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/.github/workflows) folder. Presently, there is a configuration file named [_hugo.yaml_](https://github.com/valerionew/triennale-elettronica-polimi/blob/master/.github/workflows/hugo.yaml), which instructs Github Actions on how to deploy the repository as a [GitHub Page](https://pages.github.com/) (it will take 15/20 minutes). You can find a more detailed description of the correct procedure [here](https://gohugo.io/hosting-and-deployment/hosting-on-github/). 

The website is also hosted on [Netlify](https://www.netlify.com/) because, as its size continues to increase, hosting it on Github Pages will become impossible due to the [limitations](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages) imposed.

In this way we have a static website freely hosted on Github, available at this [link](https://valerionew.github.io/triennale-elettronica-polimi/) (and mirrored [here](https://triennale-elettronica-polimi.netlify.app/) on Netlify).

If you're unfamiliar with Hugo, you can start your journey [here](https://gohugo.io/getting-started/). If you're already acquainted with it, you understand why **it's crucial for contributors not to modify any files in the repository other than those within the "content" and "static" directories**, unless it's for addressing specific issues related to Hugo's behavior.

Finally, the **"[public](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/public)"** repository is intended solely for those who wish to view the HTML-generated code produced by Hugo. Modifying its contents will not alter the appearance of the GitHub Page. You won't find a copy of the static folder in the public folder, which is automatically generated by Hugo after the build process, in order to save space. A [.gitignore](https://github.com/valerionew/triennale-elettronica-polimi/blob/master/.gitignore) file is included for this purpose.

<br>