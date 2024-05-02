## What if my pull request gets rejected?

Sometimes, new contributors may encounter challenges in the process, especially after committing changes to their local repository and then facing difficulties in creating a pull request. This often occurs due to the inclusion of large files, such as notes taken on a tablet.

In such cases, the Github website restricts the size of uploaded documents (dragged and dropped) to 25 MB. 

## The possible solutions

1. The first solution is to split the notes in different chuncks which occupy less space with [PDFsam](https://pdfsam.org/). When you finish to split them, create a folder on Github and on the website you will link that folder (it will be a blob).

2. The second solution is to read what [Github doc](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) says. And then how to use [Git LFS](https://stackoverflow.com/questions/65820300/pushing-files-over-100mb-to-github).

3. The third solution is to download the folder to your local machine and then proceed to create the pull request using [Github CLI](https://cli.github.com/). Additionally, you will need [Git](https://git-scm.com/) or [Github Desktop](https://desktop.github.com/) to commit your local modifications. After modifying the folder, you must push the changes to the origin, which involves creating a pull request. This can be accomplished via [gh-pr](https://cli.github.com/manual/gh_pr) from the command line.

4. [Send us](https://docs.google.com/forms/d/e/1FAIpQLSfXDekNQoiSoKHrhhTwierImnB-j7miit-LFZIWr0wCGGVYlg/viewform) the files and we will figure out together.
