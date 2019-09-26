This document describes how an extension author can get his extension setup at Crowdin. In future it will be automated but for the beginning, follow this steps.

**Important to know**

- Your extension must be on GitHub, BitBucket or GitLab
- Currently TYPO3 can only handle one branch/version for languages, more to that later.

## 1) Setup

Get in contact with Georg Ringer, best via TYPO3 slack with the following information:

1. Extension name
2. Info if the extension is already on the current translation server or not
3. Your email address for an invitation to Crowdin, so you will get the correct role for your project.

## 2) Integration

You need to handle the integration yourself as you got the permissions on GitHub.

Go to the url of your project at Crowdin (_e.g. `https://crowdin.com/project/typo3-extension-ttaddress`_) and switch to **Settings** & then switch to the tab **Integrations**. Click on the button **Setup integration**.

A modal will open and will allow to to select the proper repository.

### Select branches

Select the branches you want to be translated. Important to know: TYPO3 can currently handle one branch, so currently it is enough to just select the master branch.

### Push translations

Click on the *Show advanced settings* link below to decide now how you want your translations to behave:

- _If set_, the translations will be forwared to your version control project as seperate branch and you can actually use the translations already in your extension.
- _If unchecked_, the translations will be shipped by the new translation server (once it is up)

**Recommended setting: uncheck it!**

## Branch configuration

Now click on the edit button next to the branch name to setup your branch configuration. This will open a new modal and will ask for the _Configuration file name_. We propose the file name `.crowdin.yml`  

Adopt the file name and press **Continue**.

Now you need to define where the language files are located. Typically the following setup will workout file:

- _Source file path_: `/Resources/Private/Language/`
- _Translated file path_: `/%original_path%/%two_letters_code%.%original_file_name%`

Please check in the right area of the model if all xlf files have been identified. 

**Important to know:** If you have decided to push the translations back to your extension, you will need some further  configuration for the source files, e.g. `/Resources/Private/Language/l.*` to distinguish between source and target files.

Now press the green save button in upper left corner and then the save button in lower right corner.

Now press the last save button and you are done!
