This document describes how an extension author can get his extension setup at Crowdin. In future it will be automated but for the beginning, follow this steps.

  * [1) Setup](#1--setup)
  * [2) Integration](#2--integration)
    + [Select branches](#select-branches)
    + [Push translations](#push-translations)
  * [Branch configuration](#branch-configuration)
- [Import translations from pootle](#import-translations-from-pootle)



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

![](https://user-images.githubusercontent.com/1905663/65652461-29648f00-e012-11e9-99a4-375e7b9b46f8.png)

A modal will open and will allow to to select the proper repository.

### Select branches

Select the branches you want to be translated. Important to know: TYPO3 can currently handle one branch, so currently it is enough to just select the master branch.

![](https://user-images.githubusercontent.com/1905663/65652497-4600c700-e012-11e9-8e4b-e4a4dac39d33.png)

### Push translations

Click on the *Show advanced settings* link below to decide now how you want your translations to behave:

![](https://user-images.githubusercontent.com/1905663/65652524-59ac2d80-e012-11e9-825f-6f3ba9da7f73.png)

- _If set_, the translations will be forwared to your version control project as seperate branch and you can actually use the translations already in your extension.
- _If unchecked_, the translations will be shipped by the new translation server (once it is up)

**Recommended setting: uncheck it!**

## Branch configuration

Now click on the edit button next to the branch name to setup your branch configuration. 

![](https://user-images.githubusercontent.com/1905663/65652550-73e60b80-e012-11e9-94cd-4b7276943328.png)

This will open a new modal and will ask for the _Configuration file name_. We propose the file name `.crowdin.yaml`  

![](https://user-images.githubusercontent.com/1905663/65652574-819b9100-e012-11e9-8972-b3bda226dec7.png)

Adopt the file name and press **Continue**.

Now you need to define where the language files are located. 

![](https://user-images.githubusercontent.com/1905663/65652613-a132b980-e012-11e9-995b-6740d70fe7f3.png)

Typically the following setup will workout file:

- _Source file path_: `/Resources/Private/Language/`
- _Translated file path_: `/%original_path%/%two_letters_code%.%original_file_name%`

Please check in the right area of the model if all xlf files have been identified. 

**Important to know:** If you have decided to push the translations back to your extension, you will need some further  configuration for the source files, e.g. `/Resources/Private/Language/l.*` to distinguish between source and target files.

Now press the green save button in upper left corner and then the save button in lower right corner.

Now press the last save button and you are done! 

After a short time you should see something like that

![](https://user-images.githubusercontent.com/1905663/65652411-f7ebc380-e011-11e9-9b56-7c920c76040a.png)

Happy translating!

# Import translations from pootle

If your extension has been translated on the translation server already, I will import those translations.