## Prerequisites

You need to read the [basis on adding new notes](https://github.com/valerionew/triennale-elettronica-polimi/wiki/How-to-add-new-notes)

<br>

## Instructions (within your fork of this repo)

1. Begin by creating a folder within the subject area to which you wish to contribute. You have locate this folder in the **"/static folder"**.

2. Once inside the designated folder, you have several options to add your notes:
   - Utilize drag-and-drop functionality.
   - Utilize the "_Add file_" button within the Github GUI.
   - Employ the clone-add-push workflow on your local machine.
   - Look [Here](https://github.com/orgs/community/discussions/22534) to know how to create folder where to add other files from Github.

3. Navigate to the file named **"_index.md"** within the folder. Proceed to make modifications following the guidance provided from step 3 onwards in the [main wiki page](https://github.com/valerionew/triennale-elettronica-polimi/wiki/How-to-add-new-notes#how-to-make-the-pull-request).

4. In the section of the **"_index.md"** file where you intend to include a link to the newly created folder, use Markdown code resembling the example below:

    ```markdown
    ### Subject_name
    
    * Notes by _Mario Rossi_ - [Folder](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/static/YEAR/SUBJECT/YOUR_FOLDER/)
    ```
   
    Replace YEAR, SUBJECT, and YOUR_FOLDER with the appropriate values pertaining to your contribution.

    ❗ **NOTE: If the subject folder does not exist already, please create it as well as the `### Subject_name` in the Markdown code** before proceeding (not all subjects have associated notes, unfortunately).  

    ❗ **WARNING: If the notes are on the Github repo of this website, you don't have to treat the link ".../tree/master/static/..." as an external link, so do not put `{{< asterisk >}}` or anything like that (`**(\*)**`)**.

5. After making the necessary changes, commit and push them to your fork's branch. Subsequently, initiate a pull request to merge these changes into the main repository. If desired, you can also [test your modifications](https://github.com/valerionew/triennale-elettronica-polimi/wiki/Testing-changes).

<br>

Please see the [Common issues](https://github.com/valerionew/triennale-elettronica-polimi/wiki/Common-issues) section if you encounter problems.

<br>

### Example

Illustrative example of Markdown code of [this set of notes](https://github.com/valerionew/triennale-elettronica-polimi/tree/master/static/1/Informatica/TemiDEsameRisolti):

[[https://github.com/valerionew/triennale-elettronica-polimi/blob/master/wiki-media/multiple_notes.png|alt=multiple_notes]]

<br>

## Handling ZIP Folders

If your contribution involves a folder in ZIP format, please note that it is treated as a single file. As outlined in the [main wiki page](https://github.com/valerionew/triennale-elettronica-polimi/wiki/How-to-add-new-notes#how-to-make-the-pull-request), follow the instructions provided but append the `.zip` extension to the file name in the **_index.md** file instead of using `.pdf`, as is appropriate.

<br>