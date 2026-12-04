.. _add_content:

Manage channel resources
########################

You can open and explore all the channels in Kolibri Studio, but you will have more options when viewing channels that you have permissions to edit.

.. figure:: img/edit-channel-page.png
   :alt: 

   Explore or edit Kolibri channel page.


#. **Topbar**

   .. figure:: img/edit-channel-page-topbar.png
      :alt: 

   a. |menu| **Menu** button, to open the sidebar
   #. Channel title
   #. |info| :ref:`View channel details <view_channel_details>`
   #. |edit| Edit channel details (available **only on your channels**)
   #. :guilabel:`PUBLISH` button (if viewing your channel) or **View-only** label
   #. |optionsHorizontal| **Options** button, with more channel options

#. **Folder tree sidebar**

   .. figure:: img/edit-channel-page-sidebar.png
      :alt: 

   g. |collapseAll| **Collapse all** - close all opened folders
   #. |myLocation| **Expand to current folder location**
   #. |chevronRight| Unfold or |chevronDown| collapse a |topic| folder
   #. |optionsVertical| **Options** menu of a folder
   
#. **Folders and resources panel** (for the currently selected folder)
   
   k. Breadcrumbs menu
   l. |unchecked| **Select all** folders or resources in the folder
   m. |list| Select the :ref:`View <adjust_view>` 
   n. :guilabel:`ADD` folders or resources 
   
   .. figure:: img/edit-channel-page-panel.png
      :alt:       
      
   **Single folder and resource options**

   o. |dragVertical| Drag and drop to preferred location
   p. |unchecked| Select single folder or resource (to :ref:`edit, move, copy...<edit_content_tools>`)
   q. |optionsVertical| **Options** menu of a folder or resource
   
   (bottom right corner)

   r. |clipboard| **Clipboard** button, to open the Studio :ref:`Clipboard <clipboard>`.

.. note:: A folder with many resources shows its content in parts. Click the :guilabel:`SHOW MORE` button at the bottom of the panel to load more folders and resources.



.. tip:: Before you start building channels in Kolibri Studio, you should dedicate some time to plan the channel structure and how should the folders be organized - by subject, source, learner's age, etc. Use the checklist in the :ref:`Appendix <appendix>` to help you plan. 

.. TODO - cross-link with relevant documents from the EdToolkit.


Channel structure
=================

Channel is a collection of resources and `metadata <https://en.wikipedia.org/wiki/Metadata>`_ organized into a folder tree structure. For example, the Khan Academy channel has 4 levels of nested folders:

| **Domain > Subject > Topic > Tutorial**
| *e.g. Math > Arithmetic > Fractions > Comparing fractions*

Channels aligned to a specific state curriculum might instead be structured as:

| **Grade > Subject > Unit**
| *e.g. Fifth Standard > Math > Unit 5*


Channel folder tree
*******************

Inside each channel the individual learning resources (exercises, videos, audio or document files) are organized in groups of related resources in a structure called a **channel folder tree**, similar to how files are organized in folders on a computer.

Folders can contain other subfolders or files (learning resources) directly. A folder in the folder tree can contain both individual resources and subfolders.

.. figure:: img/cc-topic-subtopic-resources.png
   :alt: 

   Folder > Subfolder > Resource structure of the Kolibri channel.


There is no inherent restriction on the depth of folder trees or the number of resources that you can place in a channel. However, you should take into consideration the intended learning pathway and user experience once channel is imported in Kolibri, and try to build your folder tree so that learners do not need to click through long series of subfolders to arrive to the desired learning resource.

.. _adjust_view:

Adjust the view 
***************

Use the |list| **View** button to select between *Default view*, *Comfortable view* or *Compact view* of the folder tree.

.. figure:: img/topic-tree-view.png
   :alt: You can toggle between the views

   Toggle between different views of the folder tree.


Status indicators
*****************

While you import, upload or edit resources in your channels, you will see status indicators next to your folders and resources, in the folders and resources panel and in the folder tree sidebar. Hover over an icon to read its tooltip.

.. figure:: img/status-indicators.png
   :alt: 

* |unpublishedResource| At the end of the row of a resource or folder, and next to a folder in the sidebar: it has been added since the channel was last published. The tooltip reads **Unpublished** (resource), **Unpublished folder**, or **Contains unpublished resources** (a folder that has new content).
* |unpublishedChange| In the same places: it has been changed since the channel was last published. The tooltip reads **Updated since last publish**, **Folder has been updated since last publish**, or **Contains unpublished changes**. A folder with both new content and changes shows **Contains unpublished resources and changes**.
* **Missing title** in red, next to a resource that has no title.
* |error| A red icon next to the title of a resource or folder. The tooltip reads **Incomplete** when the resource or folder is missing required details, or **All N resources are incomplete and cannot be published** when none of the resources in a folder is complete. Provide the missing details before publishing.
* An amber warning icon next to the title of a folder: some of its resources are incomplete. The tooltip reads **N resources are incomplete**.
* |warningIncomplete| An amber number in the top bar of the channel, next to this icon: the total number of incomplete resources in the channel. Hover over it to read **N resources are incomplete**. It is shown only to users who can edit the channel.



.. _add_topics:


Add folders
===========

To create one or more new folders in a channel, follow these steps.

#. Click the :guilabel:`ADD` button.
#. Select **New folder**.
#. Complete the folder information (title, description, language, thumbnail image) and metadata (licensing information, tags). 

   .. note:: Setting the folder language is optional: if you don't set it, it will default to the language of the parent folder; if it is the root folder, it will default to the language set for the whole channel.

#. Click :guilabel:`ADD NEW FOLDER` button in the sidebar to add several folders at once.

   .. tip:: Use the checkboxes on the left to select folders, edit and change details or metadata, or |close| **Remove** buttons to remove folders in this same window. 

#. Click the :guilabel:`FINISH` button to return to the main folder tree view.


.. _upload:


Upload files
============

.. tip:: When you create learning resources and materials to upload on Studio and use in Kolibri, make sure to take in consideration diverse learner needs and abilities.

   Read the :ref:`Best practices for creation of inclusive learning content <a11y_content>` section for guidelines and resources on how to make accessible learning resources.


..  raw:: html

    <iframe width="670" height="380" src="https://www.youtube-nocookie.com/embed/28Kk7D9Y3tY?rel=0&modestbranding=1&cc_load_policy=1&iv_load_policy=3" frameborder="0" allow="accelerometer; gyroscope" allowfullscreen></iframe>

Captions for the video are available in English, French and Arabic.


Studio currently supports the upload of the following file formats for individual learning resources:

-  :ref:`MP4 - video files <video>`
-  WEBM - video files
-  MP3 - audio files
-  :ref:`PDF - document files <pdf>`
-  ePUB - ebook files
-  :ref:`ZIP - packaged HTML5 <html5>`
-  :ref:`H5P - interactive H5P content <h5p>`
-  BloomPub (BLOOMPUB, BLOOMD) - Bloom books
-  KPUB - HTML article (supported in Kolibri 0.20 and later)


.. warning:: There is an initial storage limit of **500MB** for the files that you upload to Kolibri Studio. You can :ref:`keep track of the used storage <settings>`, and request more if necessary, from the **Storage** tab of the **Settings** page.


To upload individual learning resources into your channel, follow these steps.

#. Click  :guilabel:`ADD` button.
#. Select **Upload files** option.
#. Click :guilabel:`SELECT FILES` button or drag and drop the files inside the window.

   .. figure:: img/add-more-files.png
         :alt: Add individual learning resources to channel.

         Add individual learning resources to channel.

   .. note:: There is no general ideal size for each individual upload, and upload times and ideal number of resources per upload will largely depend on the available Internet connection.

   The **Upload files** window shows *Upload to* followed by the name of the folder in quotes, and lists the **Supported file types**. Studio checks each file before uploading it:

   * Files that are larger than **200MB** are not uploaded. Studio shows the **Max file size exceeded** message.
   * Files in an unsupported format, files that cannot be read (for example, a damaged video, audio or image file), and ZIP files that do not contain any HTML file, are not uploaded. Studio shows the **Unsupported files** message with the list of the supported file types.
   * If the total size of the files is larger than your remaining storage space, none of the files are uploaded. Studio shows the **Not enough space** message with the size of the upload and the **Remaining storage**. You can request more space from the **Storage** tab of the **Settings** page.

#. While uploading files, the system extracts some file information like filenames and thumbnails for videos. Once the upload is finished, you can adjust the title of the resource and :ref:`add captions to videos and audio files <captions>`.

   .. figure:: img/edit-upload.png
         :alt: Change or add file details.

         Change or add file details.

#. Fill in the **Description** field and add the resource metadata. You can select the appropriate **Level**, **Category** and **Requirements**, and add tags manually to further describe the resource for the learners. All the metadata you add will be visible to learners on the resource cards in the Kolibri Library on their devices.

   Refer to :ref:`Kolibri Library metadata <metadata>` section for the full list of levels and categories.

   .. figure:: img/resource-metadata.png
         :alt: 

         Add level and category metadata.


   .. tip:: Adding the **appropriate metadata** to each resource, and following the **consistent style for filenames and tags** will impact the search functionality, and you should keep it in mind in order to ensure the findability of the learning resources included in your channels. 

#. Select the **Completion** criteria for the resource. The available options depend on the type of the resource, and Studio sets a default for each type. Read more about the :ref:`completion criteria <completion_criteria>`. 

   * Use the **Allow learners to mark as complete** checkbox to give freedom to learners to decide when they feel they completed interacting with the resource.
   * Adjust the default completion criteria if necessary.
  

   .. figure:: img/completion.png
         :alt: 

         Adjust the default completion criteria.

#. You can also remove extracted thumbnails, generate them from resources with the |generateThumbnail| **Generate from file** button, or upload your own with the |image| **Upload image** button. 

   .. figure:: img/generate-thumbnails.png
         :alt: Generate thumbnails from resources.

         Generate thumbnails from resources.

#. Scroll down to the **Source** section to edit the resource licensing metadata. If you uploaded more than one file, select each file in the sidebar on the right to edit the respective metadata. 



   .. figure:: img/edit-metadata.png
         :alt: 

         Add metadata to files.

   .. warning:: Remember to select the `appropriate license <https://learningequality.org/r/kolibri-licenses>`_ in case you are adding files to a channel that you plan to release publicly. 
      
      You can select a **Special Permissions** license and customize the description, in cases where the available licenses do not match the resources permissions.

      .. figure:: img/add-special-permissions.png
            :alt: 

            Add Special Permissions license.

#. Click the :guilabel:`FINISH` button to return to the main folder tree view.

.. _manage_files:


Replace or download the resource file
*************************************

After the upload, the resource file is displayed in the **Files** section at the top of the **Details** tab of the :ref:`Edit details <edit_content>` window. The section is shown when you edit a single resource that is not an exercise. It lists the file with its name and size, and shows a preview of the file on the right. Click the *View fullscreen* link under the preview for a larger view.

To replace or download the file, follow these steps.

#. Click the |optionsHorizontal| **Options** button next to the file.
#. Select **Replace file** to upload a new file instead of the current one, or **Download** to save the file to your device.

To add captions to a video or an audio file, see :ref:`Add captions and subtitles <captions>`.

.. TODO(screenshot): Files section in the Edit details window.


.. _video:


Video files
***********

.. tip:: **Recommendations for upload of video files**

         There is no limit to video resolution or file size set by Kolibri Studio platform itself. However, keep in mind that the total channel size will impact the experience of the Kolibri administrator who will have to import and update it on the local Kolibri installation, and the size of the individual videos will impact the experience of the learners viewing it using Kolibri. Therefore, **prefer smaller and low resolution video files**.  

.. _captions:

Additionally, you can add captions and subtitles to videos and audio files, set the language, and preview them prior to publishing. To add them, follow these steps.

#. Open the **Edit details** window of the video or audio resource. Select a single resource.
#. In the **Details** tab, scroll down to the **Captions and subtitles** section. Hover over the help icon next to the title to see the supported formats.
#. Click the *Add captions* link and select the language of the captions in the drop-down list.
#. Click the *Select file* link and choose the captions file.

   .. figure:: img/captions.png
      :alt: 

      Add captions to videos.

.. _pdf:


PDF files
*********

It is recommendable that documents in PDF format are also uploaded in small digestible chunks, for examples up to 20 pages at a time. 

If you are including bitmap images into the PDF documents, try to optimize them and reduce their size prior to exporting the final PDF file.

.. _html5:


HTML5 applications
******************

Kolibri Studio supports a special **HTML5 App** format, which allows for rich, dynamic content such as games, interactive documents, and simulations. The format consists of a **ZIP** file containing HTML5 resources such as HTML, CSS, and JS files. These resources will be rendered within an *inline frame* in the Kolibri application.

.. tip:: **Guidelines for structure of the HTML5 apps**

   * There must be an **index.html** file at the top level within the ZIP file. If all the files are inside a single folder in the ZIP file, Studio removes the extra folder when you upload the file. A ZIP file that does not contain any HTML file is not uploaded.
   * All resources referenced from HTML pages must be relative, pointing to files within the ZIP file — not online sources.
   * JavaScript is allowed, but some features (e.g. popup windows, alerts) are disabled.
   * Video files (mp4) should be progressive download and no more than 480p resolution.
   * Audio files (mp3) should not exceed 128kb bit rate.

.. _h5p:


H5P files
*********

Kolibri Studio supports resources in the `H5P <https://h5p.org/>`__ format. H5P is an open format for interactive content, and its files have the ``.h5p`` extension. Upload them as any other individual file, following the :ref:`upload steps <upload>` above. Studio identifies them as **H5P App** resources.

The default :ref:`completion criteria <completion_criteria>` of an H5P resource is **Determined by the resource**, which relies on the completion rules of the H5P content itself.


.. _completion_criteria:


Completion criteria
===================

The **Completion** criteria set when Kolibri marks a resource as completed for a learner. You can find them in the **Details** tab when you :ref:`edit the details <edit_content>` of a resource. The available options depend on the type of the resource, and Studio selects a default option for each type.

.. TODO(screenshot): Completion options in the Details tab of a video resource.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Resource type
     - Completion options (the default is listed first)
   * - Video and audio
     - **When time spent is equal to duration**, **Reference material**
   * - Documents (PDF, ePUB, BloomPub, KPUB)
     - **Viewed in its entirety**, **When time spent is equal to duration**, **Reference material**
   * - HTML5 apps
     - **When time spent is equal to duration**, **Determined by the resource**, **Reference material**
   * - H5P
     - **Determined by the resource**, **When time spent is equal to duration**, **Reference material**
   * - Exercises
     - **When goal is met**, **Practice quiz**, **Survey**

**When time spent is equal to duration**
   The resource is completed when learners spend the set time on it. Select the type of duration in the **Duration** menu:

   * **Time to complete**: the exact time learners need to spend on the resource. For video and audio files, the default is the length of the file, so learners need to watch or listen to the whole resource.
   * **Short activity** or **Long activity**: an approximate time, for resources that take less than 30 minutes or more than 30 minutes.

   Enter the time in the **Minutes** field. This is the time required for the resource to be marked as completed, and it is not displayed to learners.

**Viewed in its entirety**
   The resource is completed when learners view all of it, for example all the pages of a document.

**Determined by the resource**
   For HTML5 apps and H5P resources that include their own completion rules, for example reaching a score in an educational game.

**Reference material**
   Kolibri does not track progress on the resource, unless learners mark it as complete.

**When goal is met**, **Practice quiz** and **Survey**
   These options are available for exercises. Read more about the :ref:`mastery criteria <mastery_criteria>`.

Select the **Allow learners to mark as complete** checkbox at the top of the **Completion** section to let learners decide when they have finished the resource. Kolibri then displays the **Mark resource as complete** option for it.


.. _exercises:


Create exercises
================

Captions for the video are available in English, French and Arabic.

..  raw:: html

    <iframe width="670" height="380" src="https://www.youtube-nocookie.com/embed/59j8la43Ow4?rel=0&modestbranding=1&cc_load_policy=1&iv_load_policy=3" frameborder="0" allow="accelerometer; gyroscope" allowfullscreen></iframe><br /><br />


In Kolibri you can create exercises that contain a set of interactive questions (numeric, multiple choice, check all that apply, or true or false) that learners can engage with. With exercises, learners will receive instant feedback on whether they answer each question correctly or incorrectly. For each exercise you can set the mastery criteria, and Kolibri will cycle through the available questions in an exercise until learners achieve mastery. It is also possible to set the question/answer/hint order, indicate whether to randomize the order of questions/answers, and add images and formulas to questions, answers, and hints.

.. _mastery_criteria:


Mastery criteria
****************

Kolibri marks an exercise as completed when learners meet the mastery criteria. To set them, select **When goal is met** in the **Completion** menu of the exercise, and then choose the goal in the **Goal** menu. Here are the different types of mastery criteria for an exercise:

* **Goal: 2 in a row**
   Learner must answer two questions in a row correctly
* **Goal: 3 in a row**
   Learner must answer three questions in a row correctly
* **Goal: 5 in a row**
   Learner must answer five questions in a row correctly
* **Goal: 10 in a row**
   Learner must answer ten questions in a row correctly
* **Goal: 100% correct**
   Learner must answer all questions in the exercise correctly (not recommended for long exercises)
* **M of N...**
   Learner must answer M questions correctly from the last N questions answered (e.g. 3 out of 5 means learners need to answer 3 questions correctly out of the 5 most recently answered questions). Enter the numbers in the **Correct answers needed** and **Recent answers** fields.

Select **Practice quiz** in the **Completion** menu to mark the exercise as a quiz, or **Survey** to mark it as a survey. The **Goal** menu is not displayed for practice quizzes and surveys. For practice quizzes, the goal is set to 100% correct.

To create an exercise, follow these steps.

#. Click the :guilabel:`ADD` button.
#. Select **New exercise** option.
#. Edit the exercise in the **Details** tab to:
      
   a. Set the exercise title, description and tags
   b. Select the mastery criteria 
   c. Choose if the questions are randomized
   d. Add/Change the thumbnail 
   e. Select language and visibility
   f. Fill in the copyright information

#. Use the **Questions** tab to:

   * Add the question text and images in the question editor field
   * Select the answer type (single/multiple, true/false or numeric input). In a survey, the **Free response** type is also available, and it has no answers to define.
   * Provide answers for each question 
   * Provide hints for each question
   * Randomize answer order

   .. figure:: img/edit-content-questions.png
         :alt: Exercise Questions tab options.

         Exercise Questions tab options.

#. Click the :guilabel:`NEW QUESTION` button to add a new question to the exercise. Type the question in the text editor field. The toolbar above the field lets you format the text and insert images and math formulas (see :ref:`question_editor`).

#. Click the :guilabel:`NEW ANSWER` button to add answer(s) to the question. Answer editor field offers the same formatting options as the question editor. 

   Keep clicking the :guilabel:`NEW ANSWER` button to add as many answers as you want for the single and multiple selection types of questions.

   .. warning:: Remember to activate the radio button for the correct answer. You can easily distinguish the correct answer by the green highlight and green left border, from the incorrect answers that have only the red border. 

#. Click the :guilabel:`NEW HINT` to add hints for the question. Hint editor field offers the same formatting options as the question and answer editors.

   Keep clicking the :guilabel:`NEW HINT` button to add as many hints as you want for the question.

   .. tip:: You can delete and reorder answers and hints with the |chevronUp| **Move up**, |chevronDown| **Move down** and |close| **Delete** buttons in the upper right corner.

   .. figure:: img/reorder-answers.png
         :alt: Reorder questions, answers and hints.

         Reorder questions, answers and hints.

#. Use the **Related** tab to :ref:`recommend previous and next steps <related_resources>` for the learner:

   .. figure:: img/edit-content-prerequisites.png
         :alt: Add Related for the current exercise.

         Add Related for the current exercise.

   .. note:: Related resources in Kolibri display as recommendations alongside the resource that a learner is currently engaging with.

      .. figure:: img/add-related.png
         :alt: 

         Related resources display as recommendations for the current exercise.

#. Click the :guilabel:`FINISH` button to return to the main folder tree view.

.. _question_editor:

Use the text editor for questions, answers and hints
****************************************************

The question, answer and hint fields use the same text editor. Click in a field to see its toolbar. If the window is narrow, the tools that do not fit are in the **More** menu at the end of the toolbar.

.. TODO(screenshot): Questions tab with the text editor toolbar.

The toolbar offers, among others:

* **Undo** and **Redo**
* the **Format** menu (**Normal**, **Small**, **Header 1**, **Header 2**, **Header 3**) and the **Strong**, **Italic**, **Underline** and **Strikethrough** styles
* **Bullet list** and **Numbered list**
* **Subscript** and **Superscript**
* **Clear formatting**, to remove the formatting from the selected text
* **Copy** and **Paste**. You can paste text copied from other applications, for example Microsoft Word. Use the **Paste without formatting** option of the paste menu to paste only the text.

Insert an image
^^^^^^^^^^^^^^^

#. Click the **Insert image** button in the toolbar.
#. In the **Upload image** window, drag and drop an image or click the **Select file** button. The window lists the supported file types.
#. Optionally, describe the image in the **Alt text (Optional)** field. The alt text lets learners who cannot see the image answer the question, and it is displayed if the image cannot be loaded.
#. Click the :guilabel:`INSERT` button.

Studio shows an error if the file type is not supported, the file is too large, or there is not enough storage space left for it.

To change an image, select it and click its edit button. In the **Edit image** window you can replace the file, change the alt text and click :guilabel:`SAVE`, or click :guilabel:`REMOVE` to delete the image. You can also resize an image by selecting it and dragging its resize handle.

Insert a math formula
^^^^^^^^^^^^^^^^^^^^^

#. Click the **Math formula** button in the toolbar. The **Special Characters** window opens with a math editor field.
#. Type the formula in the field, or click the symbols below it. The symbols are grouped, for example Basic, Advanced, Logic, Geometry and Sets.
#. Click the :guilabel:`INSERT` button.

.. _import_content:


Import resources from other channels
====================================

To import folders or resources from other channels, either those that you published previously or those that are publicly available, follow these steps.

#. Click the :guilabel:`ADD` button.
#. Select **Import from channels** option. 

#. The **Import from other channels** window shows the channels that you can import resources from, on cards. Use the **Channels** dropdown to switch between the **Kolibri Library**, **My Channels**, **Starred** and **View-Only** channels, and the language dropdown to show only channels in a specific language. Use the page numbers at the bottom to move between pages of channels.

#. Click a channel card to open the channel, and browse its folders. Select the whole folders or individual resources to import. The number of the resources you are importing is displayed in the summary at the bottom of the window.

#. Or use the search field at the top of the window to look for a specific folder or resource among the available channels, and select the checkbox of the resources you want to import (see :ref:`search_import`).

   .. figure:: img/import-search.png
      :alt: Import resources from Channels with Search option.

      Import resources from channels by searching.

#. Click the :guilabel:`REVIEW` button at the bottom to review the selected resources.

#. Click :guilabel:`IMPORT` when you are done. You will see the progress bar while the selected resources and folders are being copied into your channel. 

   .. warning:: The server’s capacity per import is currently approximately 100 resources. When importing over 100 resources, you will need to import in multiple chunks. The number highlighted in blue next to each checked section indicates the number of resources in that section.

   .. tip:: Remember to :ref:`publish the channel <publish_channel>` each time you make changes or updates to channel resources.
      

.. _search_import:

Search and filter when importing
********************************

Type a word or phrase in the **Search for resources…** field and click the :guilabel:`SEARCH` button. The window shows the number of results for your search, and you can choose the number of **Results per page**. Select the checkboxes of the folders and resources you want to import. Click the *Back to browse* link to return to the list of channels.

Use the **Filter options** panel to narrow the results:

* **Channels**: select the **Channel type** (for example **Kolibri Library** or **My Channels**), and then one or more channels in **Channel/source**.
* **Hide folders** to show only resources, and **Show assessments only**.
* **Show resources for coaches**.
* **Format**, **Languages** and **License** to select one or more values.
* **Added after** to show only resources added after the date you select.

The filters you use appear as chips above the results. Click the *Clear all* link to remove all of them.

.. _saved_searches:

Save a search
^^^^^^^^^^^^^

If you often look for the same resources, you can save the search together with its filters.

#. Click the *Save search* link next to the number of results. Studio shows the message **Search saved**.
#. To use the search later, click the *View saved searches* link above the search field. The **Saved searches** window lists your searches with the time they were saved and the number of filters of each of them. Click the name of a search to run it again. Click :guilabel:`CLOSE` to close the window.
#. To remove a search, click the |close| **Delete** button next to it, and click :guilabel:`DELETE` in the **Delete saved search** window to confirm.

The *View saved searches* link is not available until you have saved a search.

.. _search_recommendations:

Use recommendations to find resources
*************************************

When you import resources into a folder of your channel, the **Import from other channels** window can suggest resources from the Kolibri Library that might be relevant for that folder. The recommendations are based on the titles and descriptions of the folder you are importing into and the folders above it in your channel.

The recommended resources are shown in a panel titled "These resources might be relevant to" followed by the name of the folder. On a wide screen the panel is next to the list of channels and search results, on a narrow screen it is shown below them.

.. TODO(screenshot): Import from channels window with the recommendations panel.

Each recommended resource is shown on a card with the learning activity icon, the title, the name of the channel it belongs to and, if available, a thumbnail. On the card you can:

* click the card to preview the resource
* select the checkbox to add the resource to the resources you are importing, in the same way as any other resource (see :ref:`import_content`)
* click the |openNewTab| **Go to location** button to open the resource in its channel, in a new browser tab
* click the |thumbDown| **Mark as not relevant** button if the recommendation is not useful

Click the *About recommendations* link above the cards to read how the recommendations work. 

At the end of the list you may see further links:

* *View more* shows more recommended resources.
* *Show other recommendations* or *Show other resources anyway* load resources that are less likely to be relevant. Studio shows these links with a message, for example when there are no direct matches.
* *Try again* appears with the message "There was a problem showing these resources", if the recommendations could not be loaded.

.. _recommendations_feedback:

Give feedback about a recommendation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Your feedback helps Learning Equality to improve the recommendations.

#. Click the |thumbDown| **Mark as not relevant** button on the card. Studio shows the message "Thank you! Your feedback will help us improve our recommendations."
#. To say why the resource is not relevant, click the **Give feedback** button in the message.
#. In the **Give feedback** window, check all the reasons that apply. For example, the resource is not suitable for the curriculum you are using, is too advanced or too basic for the learners, or you already used it in your channel. If you check **Other**, type your reason in the **Enter your feedback** field.
#. Click the :guilabel:`SUBMIT` button. Click :guilabel:`CANCEL` to close the window without sending the reasons.

.. _clipboard:


Use the clipboard to import resources
*************************************

Another option for copying resources between channels is to use the **Clipboard**.

.. figure:: img/clipboard-icon.png
   :alt: 

   Open the clipboard sidebar.


* Click the |clipboard| **Clipboard** button at the right bottom corner of the page to open the clipboard sidebar.
* Select a resource and use the |edit| **Edit**, |move| **Move** and |remove| **Delete** buttons to edit, move and delete resources in the clipboard.
* Or click the |optionsHorizontal| **Options** button to access the menu and manage each resource without selecting it.

.. figure:: img/clipboard-options.png
   :alt: 

   Tools to manage resources in the clipboard.

.. _copy_content:

To import resources into clipboard, follow these steps
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Open the channel that contains folders or resources you wish to import.
2. Select the folders or resources to copy.
3. Use the |clipboard| **Copy to clipboard** button from the :ref:`Edit folders and resources tools <edit_content_tools>`
   
   OR
   
   Click the |optionsVertical| **Options** button and select **Copy to clipboard**. 

   .. figure:: img/copy-to-clipboard.gif
      :alt:  

      You can copy resources from other channels into your clipboard.


To import resources from clipboard, follow these steps
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Open the destination channel.
2. Open the clipboard.
3. Drag and drop any folder or individual resources into the appropriate folder or subfolder of the destination channel.

   OR

   Select a resource and use the |move| **Move** button in the clipboard toolbar.
      
   OR

   Click the |optionsVertical| **Options** button and select **Make a copy**. 

   .. warning:: This action will **move** the resources from the clipboard to the destination channel. If you want to maintain the resources in the clipboard available for import in your other channels, you will need to make a copy first. 

   .. figure:: img/clipboard.gif
      :alt:  

      You can copy resources from the clipboard into your channels.

.. _sync:


Sync imported resources
***********************

Resources imported from other channels can change over time. Use the **Sync** option to update any imported resources with their original source resources. You can choose which features to update: files, resource details, titles and descriptions, and assessment details. To sync imported resources follow these steps.

1. Click the |optionsHorizontal| **Options** button in the topbar and select **Sync resources**.
2. In the **Sync resources** window, select what you want to update, and click the :guilabel:`CONTINUE` button. The button is active only after you select at least one option.

   * **Files**: update all files, including thumbnails, subtitles, and captions
   * **Resource details**: update the learning activity, level, requirements, category, tags, audience, and source
   * **Titles and descriptions**: update the resource titles and descriptions
   * **Assessment details**: update the questions, answers, and hints in exercises and quizzes
3. The **Confirm sync** window lists the options you selected. Click the :guilabel:`SYNC` button to proceed, or :guilabel:`BACK` to return to the previous window without syncing.

   .. warning:: Syncing overwrites any changes you made to the copied or imported resources.

   .. figure:: img/sync-content.png
      :alt: Sync imported resources to keep them up-to-date.

      Sync imported resources to keep them up-to-date.


.. _edit_content_tools:


Edit folders and resources tools
================================

When you select a folder or a resource, you will see a toolbar that contains the following options:

a. |edit| :ref:`Edit details <edit_content>`
b. |move| :ref:`Move <move_content>`
c. |clipboard| :ref:`Copy to clipboard <copy_content>`
d. |copy| :ref:`Make a copy <copy>`
e. |sort| :ref:`Sort alphabetically <sort_content>`
f. |remove| :ref:`Remove <delete_content>`
g. |language| :ref:`Edit language <quick_edit>`
h. |categories| :ref:`Edit categories <quick_edit>`
i. |levels| :ref:`Edit levels <quick_edit>`
j. |activities| :ref:`Edit learning activities <quick_edit>`
k. |attribution| :ref:`Edit source <quick_edit>`
l. |audience| :ref:`Edit audience <quick_edit>`
m. |lesson| :ref:`Edit requirements <quick_edit>`

Hover over a button to see its name. The buttons that do not fit in the toolbar are available in the |optionsVertical| **Options** menu.

.. _edit_content:


Edit details
************

To edit details for each folder/subfolder or individual resource, follow these steps.

#. Click the |optionsVertical| **Options** button and select **Edit details**. 

   **OR** 
   
   Right-click the resource or folder itself and select **Edit details**. |br|


#. Make the necessary changes in the **Edit details** window:

   a. Edit the general data (title, description, license, metadata, etc.) for the resource in the **Details** tab.

   b. If your resource is an :ref:`exercise <exercises>`, you can review and preview the included questions, and add additional ones in the **Questions** tab.
   
   c. Use the **Related** tab to :ref:`recommend previous and next steps <related_resources>` for the learner.


#. Click the :guilabel:`FINISH` button return to the main folder tree view.
  

.. _bulk_edit:


Edit details of several folders and resources
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You can change the details of several folders and resources at once in the **Edit details** window.

#. Use the checkboxes to select the folders and resources, click the |edit| **Edit details** button, or right-click one of the selected folders or resources and select **Edit details**.
#. The window opens with all the selected folders and resources listed on the left, and all of them checked. The banner at the top of the form shows how many folders and resources you are editing, for example **Editing details for 0 folders, 3 resources**.
#. Clear the checkbox of the folders and resources you do not want to change, or use the **Select all** checkbox to check all of them again. You can edit a single folder or resource, a pair of them, or any other group: only the checked ones are changed when you edit a field.
#. Make the changes in the form, for example **Tags**, the **Completion** options, the **Language** and **Visible to** fields under **Audience**, or the **Author**, **Provider**, **Aggregator**, **License** and **Copyright holder** fields under **Source**. The **Language** field shows the hint **Leave blank to use the folder language**.

   .. note:: The source and license fields are not editable for resources from public channels.

#. Click the :guilabel:`FINISH` button to return to the main folder tree view.

.. TODO(screenshot): Edit details window with several folders and resources selected.


.. _related_resources:


Add related resources
^^^^^^^^^^^^^^^^^^^^^

Related resources are displayed in Kolibri as recommendations when learners engage with the current resource. In the **Related** tab you can add resources that learners should view or complete before the current one (**Previous steps**), and resources that build on it (**Next steps**).

.. TODO(screenshot): Related tab with the Previous steps and Next steps lists.

#. Open the **Related** tab.
#. Click the **Show me** link to see how related resources are displayed to learners. Click :guilabel:`CLOSE` to return to the tab.
#. Click :guilabel:`ADD PREVIOUS STEP` to add recommended resources that introduce skills or concepts needed in order to use the current resource.
#. Click :guilabel:`ADD NEXT STEP` to add recommended resources that build on skills or concepts learned in the current resource.
#. In the window that opens, browse the channel, click :guilabel:`PREVIEW` to preview a resource, and click :guilabel:`ADD` to add it. Resources that are already selected as a previous or next step, and the current resource itself, cannot be added again.
#. To remove a resource from the list, use its **Remove previous step** or **Remove next step** button.

.. tip:: Limit the number of previous and next steps, to create a more guided learning experience. Studio displays a reminder when a list has more than four steps.


.. _set_role_visibility:


Set visibility by role
^^^^^^^^^^^^^^^^^^^^^^

Content visibility determines the type of Kolibri users that can see whole folders, subfolders or single resources. You have the option to leave the default option of visibility for *Anyone*, or set it so it's visible only to *Coaches* (teachers, facilitators, administrators).

To make a folder, subfolder or a single resource visible only to coaches, follow these steps.

#. Scroll down the **Details** tab to find the **Audience** heading.

#. Select *Coaches* from the **Visible to** drop-down menu: 

   .. figure:: img/coach-resource.png
            :alt: Set the visibility of the resource so only coaches can see it.

            Set the visibility of the resource so only coaches can see it.

#. Click the :guilabel:`FINISH` button return to the main folder tree view. 

Folders or resources that are set to be visible only to coaches will be marked with the |coachContent| **Resource for coaches** icon inside the channel on Studio, and in the **Learn** page in Kolibri.

.. figure:: img/coach-resource2.png
         :alt: Resource visible only to coaches in Kolibri Learn page.

         Resource visible only to coaches in Kolibri Learn page.           


.. _move_content:


Move
****

To move folders or resources from one location to another, follow these steps.

#. Use the checkbox to select the folder or individual resource and click the |move| **Move** button.

   **OR**

   Click the |optionsVertical| **Options** button and select **Move**. 

   **OR** 
   
   Right-click the resource or folder itself and select **Move**. 

   **OR**

   Directly drag and drop the resource to the destination folder or subfolder. |br|

#. Select the desired location in the window titled **Move N folders, N resources into:**, where N is the number of folders and resources you selected.
#. Click the button :guilabel:`MOVE HERE` or :guilabel:`CANCEL` to exit without moving.

.. _copy:


Make a copy
***********

Use the checkbox to select the folder or individual resource and click the |copy| **Make a copy** button.

**OR**

Click the |optionsVertical| **Options** button and select **Make a copy**. 

**OR** 

Right-click the resource or folder itself and select **Make a copy**. 


.. _sort_content:


Sort alphabetically
*******************

Use this option to sort folders and resources by title, in alphabetical order. It is available only in channels that you can edit.

#. Open the folder that contains the folders and resources you want to sort.
#. Use the checkboxes to select the folders and resources you want to sort, or select the **Select all** checkbox to sort the whole content of the folder.
#. Click the |sort| **Sort alphabetically** button in the toolbar.

   **OR**

   Click the |optionsVertical| **Options** button in the toolbar and select **Sort alphabetically**.

.. TODO(screenshot): Toolbar with selected resources and the Sort alphabetically button.


.. _quick_edit:


Edit several folders and resources at once
******************************************

Use the quick edit buttons to change one detail of several folders and resources in a single step, without opening the **Edit details** window.

#. Use the checkboxes to select the folders and resources you want to change.
#. Click the quick edit button in the toolbar for the detail you want to change:

   * |language| **Edit language** - search and select the language, then click :guilabel:`SAVE`. If the selected folders and resources are in different languages, Studio warns you that the language you choose will be applied to all of them.
   * |categories| **Edit categories**, |levels| **Edit levels** and |lesson| **Edit requirements** - select the options you want to set, then click :guilabel:`SAVE`. See the :ref:`full list of levels, categories and requirements <metadata>`.
   * |activities| **Edit learning activities** - select the learning activities, then click :guilabel:`SAVE`.
   * |attribution| **Edit source** - change the **Author**, **Provider**, **Aggregator** and **Copyright holder**. The field shows **Mixed** when the selected resources have different values. The source cannot be edited for resources from public channels, and the changes are applied only to the resources that belong to your channel.
   * |audience| **Edit audience** - select the **For beginners** checkbox, and choose who can see the resources: **Resources are visible to anyone** or **Resources are visible only to coaches (teachers, facilitators, administrators)**.

   .. note:: **Edit learning activities**, **Edit source** and **Edit audience** are available when the selection contains resources, and are disabled if a folder is also selected.

#. If you selected folders, the window for language, categories, levels and requirements shows a checkbox to apply the change to all the resources, folders and subfolders contained within the selected folders. It is selected by default: clear it to change only the selected folders.

.. TODO(screenshot): Toolbar with selected resources and the quick edit buttons.


.. _inherit_metadata:


Apply details from a folder
***************************

When you add folders or resources to a folder, Studio can give them the details already set for that folder or for the folders above it. This happens when you create a new folder, upload files, copy or move folders or resources to the folder, or import resources from other channels, and the folder has categories, levels, requirements or a language set.

Studio opens the window titled **Apply details from the folder** followed by the folder name, which lists the details found.

#. Under **Select details to add**, keep selected the details you want to add to the new folders and resources. The window lists the **Categories**, **Levels** and **Requirements**, and the **Language** under **Update language**.
#. Optionally, select **Don't ask me about this folder again**. All future additions to this folder will have the selected details by default, and the window will not open again for it.
#. Click the :guilabel:`CONTINUE` button to add the details, or :guilabel:`CANCEL` to add them without these details.

.. TODO(screenshot): Apply details from the folder window.


.. _delete_content:


Remove and restore
******************

* To **remove** folder, subfolder or a resource from the channel, follow these steps.

  * Use the checkbox to select the folder or individual resource and click the |remove| **Remove** button.

    **OR**

  * Click the |optionsVertical| **Options** button and select **Remove**. 

    **OR** 

  * Right-click the resource or folder itself and select **Remove**. |br|

* To **restore** deleted folder, subfolder or a resource, follow these steps.

  1. Click the |optionsHorizontal| **Options** button in the topbar and select **Open trash**.
  #. Select the checkbox of the folders, subfolder or a resource you want to restore from the **Trash** window.

  #. Click the :guilabel:`RESTORE` button to restore them to their original position, or :guilabel:`DELETE` to permanently delete them.
  #. Click the |close| **Close** button to return to the folder tree view and remember to publish the changes to the channel.