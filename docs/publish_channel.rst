.. _publish_channel:

Publish channels
################

You must publish the channel each time you add new learning resources, update metadata, or change the folder tree structure.

To publish a channel, follow these steps.

#. Click the :guilabel:`PUBLISH` button in the upper right corner of the channel page. The button is disabled when the channel has no changes to publish, is empty, or has no language set.

   The **Publish channel** side panel opens on the right.

   .. TODO(screenshot): Publish channel side panel, live mode.

#. Check the version number below **You're publishing**.
#. In the **Version description** field, describe what is included in this channel version (up to 250 characters). The description is required.
#. If the **Language** field is shown, select the main language of the channel. Studio asks for it when you publish a channel for the first time, or when the channel language is not among the languages of its resources.
#. Click the :guilabel:`PUBLISH` button at the bottom of the panel.

Resources that are incomplete are not published and are not available for download in Kolibri. The panel warns you when this applies, so complete or remove them before you publish.

You will receive an email confirmation when the channel is published, and you can share the published channel with administrators at your facilities or the whole world: just copy the channel token and send it to them by email.

   .. figure:: img/channel-pubblished-email.png
      :alt: Confirmation email you will receive once channel is published.

      Confirmation email you will receive once channel is published.

.. warning:: Remember to re-publish the channel each time you make changes or update resources. **The channel ID/token remains the same but administrators will need to import it again into Kolibri**, in order to make the changes and see the new content available on the devices in their facilities.

If the channel was previously submitted to the :ref:`Community Library <community_library>`, Studio asks after publishing whether you want to resubmit the new version for review.


.. HOLD: draft channels and channel versions are visible to administrators only for now.
.. Un-comment these two sections (and the sentence about draft tokens, if any) once the feature is released to all users.
..
   .. _draft_channel:

   Publish a draft channel
   ***********************

   A **draft channel** lets you review a new version of the channel in Kolibri, and run quality checks, before it replaces the version that learners already use. Publishing a draft does not change the current published version, and the draft has its own token.

   #. Click the :guilabel:`PUBLISH` button in the upper right corner of the channel page.
   #. In the **Publish channel** side panel, select **Publish draft channel**.
   #. Enter the **Version description** and click the :guilabel:`SAVE DRAFT` button.
   #. When the draft is ready, click the |optionsVertical| (options) button and select **Copy token for draft channel**.
   #. In the **Preview your draft channel in Kolibri** window, copy the **Draft token** and import it into Kolibri to preview the draft.

   .. note:: The token of the final published channel is different from the draft token. Import the channel again with the final token after you publish the version.


   .. _channel_versions:

   Channel versions
   ****************

   Each time you publish, Studio increases the version number of the channel. To see the earlier versions and their descriptions, open the **Publish channel** side panel and click :guilabel:`SEE ALL VERSIONS`. Click :guilabel:`SHOW MORE` to load older versions, and :guilabel:`HIDE VERSIONS` to collapse the list.